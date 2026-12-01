以下是在空的 `~/.config/nvim` 目录下，结合 **`vim.pack` + `nvim-oxi`（v0.6） + `aya`（v0.16 纯 Rust eBPF）** 的最简完整实现。

整套方案无需 Clang/LLVM C 工具链，自动追踪当前 `nvim` 及其派生的全部子孙进程（LSP、Git、`curl`、AI 守护进程等），在内核态统计上下行字节并嗅探明文域名（TLS ClientHello SNI、HTTP Host、DNS 查询），按 3 秒窗口聚合并追加写入固定日志文件 **`~/.local/state/nvim/netmon.jsonl`**，同时内置 `:NetMon` 浮动看板直接读取并汇总当天的网络记录。

---

## 一、 完整目录结构

```text
~/.config/nvim/
├── init.lua                        # vim.pack 极简入口 + 自动编译检测 + 加载 nvim_core
├── build.sh                        # 一键构建 eBPF、守护进程与 nvim_core.so，并配置 setcap
├── Cargo.toml                      # 宿主端 Rust Workspace 配置
├── ebpf/                           # 内核态 eBPF 探针（独立 target: bpfel-unknown-none）
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── crates/
│   ├── netmon_common/              # 内核态与用户态共享的定长事件结构 (#![no_std])
│   │   ├── Cargo.toml
│   │   └── src/
│   │       └── lib.rs
│   ├── netmon_daemon/              # 后台守护进程：加载 eBPF、解析域名、聚合写入固定 JSONL
│   │   ├── Cargo.toml
│   │   └── src/
│   │       └── main.rs
│   └── nvim_core/                  # nvim-oxi 动态库插件：自动拉起守护进程、注册 PID、:NetMon 看板
│       ├── Cargo.toml
│       └── src/
│           └── lib.rs
├── bin/                            # 构建产物：nvim-netmon-daemon
└── lua/                            # 构建产物：nvim_core.so

```

固定日志文件路径为 **`~/.local/state/nvim/netmon.jsonl`**，每行格式如下（自带 `date` 字段，便于看板按天检索）：

```json
{"date":"2026-12-02","time":"03:26:15","nvim_pid":18420,"pid":18509,"comm":"curl","host":"github.com","dst":"140.82.121.4:443","proto":"TCP","tx":517,"rx":482910,"cmd":"curl -fsSL https://github.com/..."}

```

---

## 二、 全部源码实现

### 1. Neovim 入口 `~/.config/nvim/init.lua`

保留干净的 `vim.pack` 插件管理结构，并在启动时挂载编译好的 `nvim_core.so`：

```lua
vim.g.mapleader = " "
vim.g.maplocalleader = "\\"

-- vim.pack 插件列表（当前为空配置起点，后续按需添加第三方插件 URL）
vim.pack.add({})

local config_dir = vim.fn.stdpath("config")
local core_so = config_dir .. "/lua/nvim_core.so"

if not vim.uv.fs_stat(core_so) then
  vim.notify(
    "尚未构建 nvim_core.so，请在终端执行: " .. config_dir .. "/build.sh",
    vim.log.levels.WARN
  )
  return
end

-- 启动 Rust 核心插件（自动连接/拉起 eBPF 监控守护进程，并注册 :NetMon 命令）
require("nvim_core").setup()
vim.keymap.set("n", "<leader>nm", "<Cmd>NetMon<CR>", { desc = "查看今日 Neovim 网络看板" })

```

---

### 2. 宿主端根配置 `~/.config/nvim/Cargo.toml`

将内核态 `ebpf` 目录排除在宿主默认构建之外，确保日常在编辑器中使用 `rust-analyzer` 时不会发生跨架构目标冲突：

```toml
[workspace]
resolver = "2"
members = [
    "crates/netmon_common",
    "crates/netmon_daemon",
    "crates/nvim_core",
]
exclude = ["ebpf"]

[profile.release]
lto = "thin"
codegen-units = 1
strip = "symbols"
panic = "abort"

```

---

### 3. 共享事件定义 `crates/netmon_common`

**`~/.config/nvim/crates/netmon_common/Cargo.toml`**

```toml
[package]
name = "netmon_common"
version = "0.1.0"
edition = "2021"

```

**`~/.config/nvim/crates/netmon_common/src/lib.rs`**

```rust
#![no_std]

pub const SNIFF_LEN: usize = 192;
pub const DIR_TX: u8 = 1;
pub const DIR_RX: u8 = 2;
pub const PROTO_TCP: u8 = 6;
pub const PROTO_UDP: u8 = 17;

/// 严格 8 字节对齐（总长 248 字节），零隐式填充，直接通过 RingBuf 传递
#[repr(C)]
#[derive(Clone, Copy)]
pub struct KernelNetEvent {
    pub root_pid: u32,
    pub pid: u32,
    pub bytes: u64,
    pub dport: u16,
    pub family: u16,
    pub addr: [u8; 16],
    pub comm: [u8; 16],
    pub dir: u8,
    pub proto: u8,
    pub sniff_len: u16,
    pub sniff: [u8; SNIFF_LEN],
}

```

---

### 4. 内核态 eBPF 探针 `ebpf`

负责三件事：通过 `sched_process_fork` / `sched_process_exit` 自动染色追踪整个 `nvim` 子进程树；在 `sys_enter_write` / `sys_enter_sendto` 抓取握手首包（TLS SNI、HTTP Host、UDP 53 DNS 查询）；在 `tcp_sendmsg` / `tcp_cleanup_rbuf` 精确采集上下行字节与远端地址。

**`~/.config/nvim/ebpf/Cargo.toml`**

```toml
[package]
name = "netmon-ebpf"
version = "0.1.0"
edition = "2021"

[[bin]]
name = "netmon-ebpf"
path = "src/main.rs"

[dependencies]
aya-ebpf = "0.3"
netmon_common = { path = "../crates/netmon_common" }

[profile.release]
opt-level = 3
lto = true
codegen-units = 1
panic = "abort"

```

**`~/.config/nvim/ebpf/src/main.rs`**

```rust
#![no_std]
#![no_main]

use aya_ebpf::{
    helpers::{bpf_get_current_pid_tgid, bpf_probe_read_kernel, bpf_probe_read_user_buf},
    macros::{kprobe, map, tracepoint},
    maps::{HashMap, LruHashMap, PerCpuArray, RingBuf},
    programs::{ProbeContext, TracePointContext},
    EbpfContext,
};
use netmon_common::{KernelNetEvent, DIR_RX, DIR_TX, PROTO_TCP, PROTO_UDP, SNIFF_LEN};

const AF_INET: u16 = 2;
const AF_INET6: u16 = 10;

#[repr(C)]
#[derive(Clone, Copy)]
pub struct SniffScratch {
    pub len: u16,
    pub data: [u8; SNIFF_LEN],
}

/// key: 被追踪的进程 PID(TGID), value: 所属顶层 nvim 实例 PID
#[map]
static TRACKED_PIDS: HashMap<u32, u32> = HashMap::with_max_entries(4096, 0);

/// 暂存当前线程(TID)刚写入的 TLS/HTTP 握手头，供紧随其后的 tcp_sendmsg 精确关联目标 IP
#[map]
static PENDING_SNIFF: LruHashMap<u32, SniffScratch> = LruHashMap::with_max_entries(512, 0);

/// Per-CPU 临时缓冲区，避免占用 eBPF 512 字节栈空间
#[map]
static SCRATCH: PerCpuArray<SniffScratch> = PerCpuArray::with_max_entries(1, 0);

/// 推向用户态守护进程的事件环形缓冲区
#[map]
static EVENTS: RingBuf = RingBuf::with_byte_size(256 * 1024, 0);

#[inline(always)]
fn current_root_pid() -> Option<(u32, u32, u32)> {
    let pid_tgid = bpf_get_current_pid_tgid();
    let tgid = (pid_tgid >> 32) as u32;
    let tid = pid_tgid as u32;
    let root = unsafe { TRACKED_PIDS.get(&tgid) }.copied()?;
    Some((root, tgid, tid))
}

#[tracepoint]
pub fn sched_process_fork(ctx: TracePointContext) -> u32 {
    let _ = try_fork(&ctx);
    0
}

fn try_fork(ctx: &TracePointContext) -> Result<(), i64> {
    let caller_tgid = (bpf_get_current_pid_tgid() >> 32) as u32;
    let parent_pid = unsafe { ctx.read_at::<i32>(24)? } as u32;
    let child_pid = unsafe { ctx.read_at::<i32>(44)? } as u32;

    let root = unsafe {
        TRACKED_PIDS
            .get(&caller_tgid)
            .or_else(|| TRACKED_PIDS.get(&parent_pid))
            .copied()
    };
    if let Some(root_pid) = root {
        let _ = TRACKED_PIDS.insert(&child_pid, &root_pid, 0);
    }
    Ok(())
}

#[tracepoint]
pub fn sched_process_exit(_ctx: TracePointContext) -> u32 {
    let pid_tgid = bpf_get_current_pid_tgid();
    let tgid = (pid_tgid >> 32) as u32;
    let tid = pid_tgid as u32;
    // 仅在主线程退出时移除进程记录，防止子线程结束误删主进程
    if tid == tgid {
        let _ = TRACKED_PIDS.remove(&tgid);
    }
    0
}

#[tracepoint]
pub fn sys_enter_write(ctx: TracePointContext) -> u32 {
    let _ = try_capture_handshake(&ctx, false);
    0
}

#[tracepoint]
pub fn sys_enter_sendto(ctx: TracePointContext) -> u32 {
    let _ = try_capture_handshake(&ctx, true);
    0
}

fn try_capture_handshake(ctx: &TracePointContext, is_sendto: bool) -> Result<(), i64> {
    let (root_pid, tgid, tid) = current_root_pid().ok_or(0i64)?;
    let ubuf = unsafe { ctx.read_at::<u64>(24)? } as *const u8;
    let ulen = unsafe { ctx.read_at::<u64>(32)? } as usize;
    if ubuf.is_null() || ulen < 16 {
        return Ok(());
    }

    // 若为 UDP 53 端口 DNS 查询，直接采集目标 DNS 服务器与查询报文
    if is_sendto {
        let saddr = unsafe { ctx.read_at::<u64>(48)? } as *const u8;
        if !saddr.is_null() {
            let mut raw_sa = [0u8; 8];
            if unsafe { bpf_probe_read_user_buf(saddr, &mut raw_sa) }.is_ok() {
                let fam = u16::from_ne_bytes([raw_sa[0], raw_sa[1]]);
                let port = u16::from_be_bytes([raw_sa[2], raw_sa[3]]);
                if fam == AF_INET && port == 53 {
                    if let Some(mut entry) = EVENTS.reserve::<KernelNetEvent>(0) {
                        let ev = unsafe { &mut *entry.as_mut_ptr() };
                        ev.root_pid = root_pid;
                        ev.pid = tgid;
                        ev.bytes = ulen as u64;
                        ev.dport = 53;
                        ev.family = AF_INET;
                        ev.addr = [0u8; 16];
                        ev.addr[..4].copy_from_slice(&raw_sa[4..8]);
                        ev.comm = ctx.command().unwrap_or([0u8; 16]);
                        ev.dir = DIR_TX;
                        ev.proto = PROTO_UDP;
                        ev.sniff = [0u8; SNIFF_LEN];
                        ev.sniff_len = copy_user_prefix(ubuf, ulen, &mut ev.sniff);
                        entry.submit(0);
                    }
                    return Ok(());
                }
            }
        }
    }

    // 探测 TLS ClientHello (0x16, Handshake 0x01) 或明文 HTTP 请求头
    let mut head = [0u8; 8];
    unsafe { bpf_probe_read_user_buf(ubuf, &mut head)? };
    let is_tls = head[0] == 0x16 && head[5] == 0x01;
    let is_http = &head[..4] == b"GET "
        || &head[..4] == b"POST"
        || &head[..4] == b"HEAD"
        || &head[..4] == b"PUT ";
    if !is_tls && !is_http {
        return Ok(());
    }

    let ptr = SCRATCH.get_ptr_mut(0).ok_or(0i64)?;
    let scratch = unsafe { &mut *ptr };
    scratch.data = [0u8; SNIFF_LEN];
    scratch.len = copy_user_prefix(ubuf, ulen, &mut scratch.data);
    if scratch.len > 0 {
        let _ = PENDING_SNIFF.insert(&tid, scratch, 0);
    }
    Ok(())
}

/// 采用编译期常量切片读取用户空间前缀，确保 100% 通过各版本内核验证器
#[inline(always)]
fn copy_user_prefix(ubuf: *const u8, ulen: usize, dst: &mut [u8; SNIFF_LEN]) -> u16 {
    if ulen >= SNIFF_LEN {
        if unsafe { bpf_probe_read_user_buf(ubuf, dst) }.is_ok() {
            return SNIFF_LEN as u16;
        }
    } else if ulen >= 64 {
        if unsafe { bpf_probe_read_user_buf(ubuf, &mut dst[..64]) }.is_ok() {
            return 64;
        }
    } else if ulen >= 24 {
        if unsafe { bpf_probe_read_user_buf(ubuf, &mut dst[..24]) }.is_ok() {
            return 24;
        }
    }
    0
}

#[kprobe]
pub fn tcp_sendmsg(ctx: ProbeContext) -> u32 {
    let _ = try_tcp_io(&ctx, DIR_TX);
    0
}

#[kprobe]
pub fn tcp_cleanup_rbuf(ctx: ProbeContext) -> u32 {
    let _ = try_tcp_io(&ctx, DIR_RX);
    0
}

fn try_tcp_io(ctx: &ProbeContext, dir: u8) -> Result<(), i64> {
    let (root_pid, tgid, tid) = current_root_pid().ok_or(0i64)?;
    let sk = ctx.arg::<usize>(0).ok_or(0i64)? as *const u8;
    if sk.is_null() {
        return Ok(());
    }

    let bytes: u64 = if dir == DIR_TX {
        let sz = ctx.arg::<usize>(2).ok_or(0i64)?;
        if sz == 0 {
            return Ok(());
        }
        sz as u64
    } else {
        let copied = ctx.arg::<i32>(1).ok_or(0i64)?;
        if copied <= 0 {
            return Ok(());
        }
        copied as u64
    };

    // 读取 struct sock 起始处的 sock_common 字段（64 位 Linux 固定偏移）
    let family = unsafe { bpf_probe_read_kernel(sk.add(16) as *const u16)? };
    if family != AF_INET && family != AF_INET6 {
        return Ok(());
    }
    let dport_be = unsafe { bpf_probe_read_kernel(sk.add(12) as *const u16)? };
    let dport = u16::from_be(dport_be);

    let mut addr = [0u8; 16];
    if family == AF_INET {
        let v4 = unsafe { bpf_probe_read_kernel(sk as *const [u8; 4])? };
        addr[..4].copy_from_slice(&v4);
    } else {
        addr = unsafe { bpf_probe_read_kernel(sk.add(56) as *const [u8; 16])? };
    }

    if let Some(mut entry) = EVENTS.reserve::<KernelNetEvent>(0) {
        let ev = unsafe { &mut *entry.as_mut_ptr() };
        ev.root_pid = root_pid;
        ev.pid = tgid;
        ev.bytes = bytes;
        ev.dport = dport;
        ev.family = family;
        ev.addr = addr;
        ev.comm = ctx.command().unwrap_or([0u8; 16]);
        ev.dir = dir;
        ev.proto = PROTO_TCP;
        ev.sniff_len = 0;
        ev.sniff = [0u8; SNIFF_LEN];

        if dir == DIR_TX {
            if let Some(sniff) = unsafe { PENDING_SNIFF.get(&tid) } {
                ev.sniff_len = sniff.len;
                ev.sniff = sniff.data;
                let _ = PENDING_SNIFF.remove(&tid);
            }
        }
        entry.submit(0);
    }
    Ok(())
}

#[cfg(not(test))]
#[panic_handler]
fn panic(_info: &core::panic::PanicInfo) -> ! {
    loop {}
}

```

---

### 5. 用户态守护进程 `crates/netmon_daemon`

内嵌编译好的 eBPF 字节码，监听 `/run/user/$UID/nvim-netmon.sock` 接收新启动的 `nvim` 实例 PID，在用户态提取 TLS SNI / HTTP Host / DNS 域名，每 3 秒将活跃流量聚合追加写入固定日志文件 `~/.local/state/nvim/netmon.jsonl`。

**`~/.config/nvim/crates/netmon_daemon/Cargo.toml`**

```toml
[package]
name = "netmon_daemon"
version = "0.1.0"
edition = "2021"

[[bin]]
name = "nvim-netmon-daemon"
path = "src/main.rs"

[dependencies]
aya = "0.16"
chrono = "0.4"
libc = "0.2"
netmon_common = { path = "../netmon_common" }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

```

**`~/.config/nvim/crates/netmon_daemon/src/main.rs`**

```rust
use std::{
    collections::HashMap,
    fs::{self, OpenOptions},
    io::{BufRead, BufReader, Write},
    net::{Ipv4Addr, Ipv6Addr},
    os::unix::net::UnixListener,
    path::PathBuf,
    sync::{
        atomic::{AtomicBool, Ordering},
        Arc, Mutex,
    },
    thread,
    time::{Duration, Instant},
};

use aya::{
    include_bytes_aligned,
    maps::{HashMap as BpfHashMap, MapData, RingBuf},
    programs::{KProbe, TracePoint},
    Ebpf,
};
use chrono::Local;
use netmon_common::{KernelNetEvent, DIR_TX, PROTO_TCP};
use serde::Serialize;

#[derive(Hash, PartialEq, Eq, Clone)]
struct FlowKey {
    root_pid: u32,
    pid: u32,
    proto: u8,
    dst: String,
}

struct FlowAcc {
    comm: String,
    cmd: String,
    host: String,
    tx: u64,
    rx: u64,
}

#[derive(Serialize)]
struct LogRecord<'a> {
    date: &'a str,
    time: &'a str,
    nvim_pid: u32,
    pid: u32,
    comm: &'a str,
    host: &'a str,
    dst: &'a str,
    proto: &'a str,
    tx: u64,
    rx: u64,
    cmd: &'a str,
}

static RUNNING: AtomicBool = AtomicBool::new(true);

extern "C" fn on_sig(_: libc::c_int) {
    RUNNING.store(false, Ordering::Relaxed);
}

fn socket_path() -> PathBuf {
    let uid = unsafe { libc::getuid() };
    PathBuf::from(format!("/run/user/{uid}/nvim-netmon.sock"))
}

fn log_file_path() -> PathBuf {
    let base = std::env::var("XDG_STATE_HOME").unwrap_or_else(|_| {
        let home = std::env::var("HOME").unwrap_or_else(|_| "/tmp".into());
        format!("{home}/.local/state")
    });
    let dir = PathBuf::from(base).join("nvim");
    let _ = fs::create_dir_all(&dir);
    dir.join("netmon.jsonl")
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    unsafe {
        let rlim = libc::rlimit {
            rlim_cur: libc::RLIM_INFINITY,
            rlim_max: libc::RLIM_INFINITY,
        };
        let _ = libc::setrlimit(libc::RLIMIT_MEMLOCK, &rlim);
        libc::signal(libc::SIGINT, on_sig as usize);
        libc::signal(libc::SIGTERM, on_sig as usize);
    }

    let mut bpf = Ebpf::load(include_bytes_aligned!(concat!(
        env!("CARGO_MANIFEST_DIR"),
        "/../../target/bpfel-unknown-none/release/netmon-ebpf"
    )))?;

    for (prog, cat, name) in [
        ("sched_process_fork", "sched", "sched_process_fork"),
        ("sched_process_exit", "sched", "sched_process_exit"),
        ("sys_enter_write", "syscalls", "sys_enter_write"),
        ("sys_enter_sendto", "syscalls", "sys_enter_sendto"),
    ] {
        let tp: &mut TracePoint = bpf.program_mut(prog).unwrap().try_into()?;
        tp.load()?;
        tp.attach(cat, name)?;
    }

    for fn_name in ["tcp_sendmsg", "tcp_cleanup_rbuf"] {
        let kp: &mut KProbe = bpf.program_mut(fn_name).unwrap().try_into()?;
        kp.load()?;
        kp.attach(fn_name, 0)?;
    }

    let tracked: BpfHashMap<MapData, u32, u32> =
        BpfHashMap::try_from(bpf.take_map("TRACKED_PIDS").unwrap())?;
    let tracked = Arc::new(Mutex::new(tracked));
    let mut ring_buf = RingBuf::try_from(bpf.take_map("EVENTS").unwrap())?;

    let sock = socket_path();
    let _ = fs::remove_file(&sock);
    let listener = UnixListener::bind(&sock)?;

    // 监听来自各 nvim 实例的 PID 注册请求
    let tracked_bg = Arc::clone(&tracked);
    thread::spawn(move || {
        for stream in listener.incoming().flatten() {
            let reader = BufReader::new(stream);
            for line in reader.lines().map_while(Result::ok) {
                if let Some(pid_str) = line.strip_prefix("ADD ") {
                    if let Ok(pid) = pid_str.trim().parse::<u32>() {
                        if let Ok(mut map) = tracked_bg.lock() {
                            let _ = map.insert(pid, pid, 0);
                        }
                    }
                }
            }
        }
    });

    let log_path = log_file_path();
    let mut flows: HashMap<FlowKey, FlowAcc> = HashMap::new();
    let mut cmd_cache: HashMap<u32, String> = HashMap::new();
    let mut host_cache: HashMap<String, String> = HashMap::new();
    let mut last_flush = Instant::now();

    while RUNNING.load(Ordering::Relaxed) {
        while let Some(item) = ring_buf.next() {
            if item.len() < core::mem::size_of::<KernelNetEvent>() {
                continue;
            }
            let ev = unsafe { core::ptr::read_unaligned(item.as_ptr() as *const KernelNetEvent) };
            let ip = format_ip(ev.family, &ev.addr);
            if ip.starts_with("127.") || ip == "::1" || ip == "0.0.0.0" {
                continue;
            }
            let dst = format!("{ip}:{}", ev.dport);
            let sniff_slice = &ev.sniff[..(ev.sniff_len as usize).min(ev.sniff.len())];

            let detected_host = if ev.proto == PROTO_TCP {
                extract_tls_or_http_host(sniff_slice)
            } else {
                extract_dns_qname(sniff_slice)
            };

            if let Some(ref h) = detected_host {
                if ev.proto == PROTO_TCP {
                    host_cache.insert(ip.clone(), h.clone());
                }
            }

            let key = FlowKey {
                root_pid: ev.root_pid,
                pid: ev.pid,
                proto: ev.proto,
                dst,
            };

            let acc = flows.entry(key).or_insert_with(|| {
                let comm = c_bytes_to_string(&ev.comm);
                let cmd = cmd_cache
                    .entry(ev.pid)
                    .or_insert_with(|| read_cmdline(ev.pid, &comm))
                    .clone();
                FlowAcc {
                    comm,
                    cmd,
                    host: host_cache.get(&ip).cloned().unwrap_or_default(),
                    tx: 0,
                    rx: 0,
                }
            });

            if let Some(h) = detected_host {
                acc.host = h;
            }
            if ev.dir == DIR_TX {
                acc.tx += ev.bytes;
            } else {
                acc.rx += ev.bytes;
            }
        }

        if last_flush.elapsed() >= Duration::from_secs(3) {
            flush_logs(&log_path, &mut flows);
            if cmd_cache.len() > 2048 {
                cmd_cache.clear();
            }
            last_flush = Instant::now();
        }
        thread::sleep(Duration::from_millis(50));
    }

    flush_logs(&log_path, &mut flows);
    let _ = fs::remove_file(&sock);
    Ok(())
}

fn flush_logs(path: &PathBuf, flows: &mut HashMap<FlowKey, FlowAcc>) {
    if flows.is_empty() {
        return;
    }
    let Ok(mut file) = OpenOptions::new().create(true).append(true).open(path) else {
        return;
    };
    let now = Local::now();
    let date = now.format("%Y-%m-%d").to_string();
    let time = now.format("%H:%M:%S").to_string();

    for (k, v) in flows.drain() {
        let rec = LogRecord {
            date: &date,
            time: &time,
            nvim_pid: k.root_pid,
            pid: k.pid,
            comm: &v.comm,
            host: if v.host.is_empty() { "-" } else { &v.host },
            dst: &k.dst,
            proto: if k.proto == PROTO_TCP { "TCP" } else { "UDP" },
            tx: v.tx,
            rx: v.rx,
            cmd: &v.cmd,
        };
        if let Ok(line) = serde_json::to_string(&rec) {
            let _ = writeln!(file, "{line}");
        }
    }
}

fn format_ip(family: u16, addr: &[u8; 16]) -> String {
    if family == 2 {
        Ipv4Addr::new(addr[0], addr[1], addr[2], addr[3]).to_string()
    } else {
        Ipv6Addr::from(*addr).to_string()
    }
}

fn c_bytes_to_string(buf: &[u8]) -> String {
    let end = buf.iter().position(|&b| b == 0).unwrap_or(buf.len());
    String::from_utf8_lossy(&buf[..end]).into_owned()
}

fn read_cmdline(pid: u32, fallback: &str) -> String {
    let Ok(raw) = fs::read(format!("/proc/{pid}/cmdline")) else {
        return fallback.to_string();
    };
    let s: String = raw
        .split(|&b| b == 0)
        .filter(|p| !p.is_empty())
        .map(|p| String::from_utf8_lossy(p).into_owned())
        .collect::<Vec<_>>()
        .join(" ");
    if s.is_empty() {
        fallback.to_string()
    } else {
        s.chars().take(120).collect()
    }
}

/// 从 TLS ClientHello 扩展或 HTTP 请求头中零证书提取明文域名
fn extract_tls_or_http_host(b: &[u8]) -> Option<String> {
    if b.is_empty() {
        return None;
    }
    if let Ok(text) = core::str::from_utf8(b) {
        for line in text.lines() {
            if line.len() > 5 && line[..5].eq_ignore_ascii_case("host:") {
                return Some(line[5..].trim().to_string());
            }
        }
    }
    if b.len() < 44 || b[0] != 0x16 || b[5] != 0x01 {
        return None;
    }
    let mut p = 43;
    p += 1 + (*b.get(p)? as usize);
    let cs_len = u16::from_be_bytes([*b.get(p)?, *b.get(p + 1)?]) as usize;
    p += 2 + cs_len;
    let comp_len = *b.get(p)? as usize;
    p += 1 + comp_len;
    let ext_total = u16::from_be_bytes([*b.get(p)?, *b.get(p + 1)?]) as usize;
    p += 2;
    let end = (p + ext_total).min(b.len());

    while p + 4 <= end {
        let ext_type = u16::from_be_bytes([b[p], b[p + 1]]);
        let ext_len = u16::from_be_bytes([b[p + 2], b[p + 3]]) as usize;
        p += 4;
        if ext_type == 0x0000 && p + 5 <= end && b[p + 2] == 0 {
            let name_len = u16::from_be_bytes([b[p + 3], b[p + 4]]) as usize;
            if p + 5 + name_len <= end {
                return core::str::from_utf8(&b[p + 5..p + 5 + name_len])
                    .ok()
                    .map(str::to_string);
            }
        }
        p += ext_len;
    }
    None
}

/// 解析 UDP 53 端口 DNS 查询报文中的 QNAME 域名
fn extract_dns_qname(b: &[u8]) -> Option<String> {
    if b.len() < 17 {
        return None;
    }
    let mut p = 12;
    let mut labels = Vec::new();
    while p < b.len() {
        let len = b[p] as usize;
        if len == 0 {
            break;
        }
        if len > 63 || p + 1 + len > b.len() {
            return None;
        }
        labels.push(core::str::from_utf8(&b[p + 1..p + 1 + len]).ok()?);
        p += 1 + len;
    }
    (!labels.is_empty()).then(|| labels.join("."))
}

```

---

### 6. Neovim 插件库 `crates/nvim_core`（基于 `nvim-oxi`）

`nvim` 启动时自动检测并拉起后台守护进程、注册当前 `nvim` 的 PID；同时提供 `:NetMon` 命令，读取 `~/.local/state/nvim/netmon.jsonl` 中属于今天（`YYYY-MM-DD`）的记录并在居中浮动窗内展示汇总看板。

**`~/.config/nvim/crates/nvim_core/Cargo.toml`**

```toml
[package]
name = "nvim_core"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
chrono = "0.4"
libc = "0.2"
nvim-oxi = { version = "0.6", features = ["neovim-0-11"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

```

**`~/.config/nvim/crates/nvim_core/src/lib.rs`**

```rust
use std::{
    collections::BTreeMap,
    fs::File,
    io::{BufRead, BufReader, Write},
    os::unix::net::UnixStream,
    os::unix::process::CommandExt,
    path::PathBuf,
    process::{Command, Stdio},
    thread,
    time::Duration,
};

use chrono::Local;
use nvim_oxi::{
    api::{
        self,
        opts::{CreateCommandOpts, OptionOpts, SetKeymapOpts},
        types::{Mode, WindowBorder, WindowConfig, WindowRelativeTo, WindowStyle},
    },
    Dictionary, Function, Result,
};
use serde::Deserialize;

#[derive(Deserialize)]
struct LogEntry {
    date: String,
    time: String,
    comm: String,
    host: String,
    dst: String,
    proto: String,
    tx: u64,
    rx: u64,
}

fn sock_path() -> PathBuf {
    let uid = unsafe { libc::getuid() };
    PathBuf::from(format!("/run/user/{uid}/nvim-netmon.sock"))
}

fn daemon_bin_path() -> PathBuf {
    let home = std::env::var("HOME").unwrap_or_default();
    PathBuf::from(format!("{home}/.config/nvim/bin/nvim-netmon-daemon"))
}

fn log_path() -> PathBuf {
    let base = std::env::var("XDG_STATE_HOME").unwrap_or_else(|_| {
        let home = std::env::var("HOME").unwrap_or_else(|_| "/tmp".into());
        format!("{home}/.local/state")
    });
    PathBuf::from(base).join("nvim/netmon.jsonl")
}

/// 异步连接或拉起守护进程，并注册当前 Neovim 进程 PID
fn register_current_nvim() {
    let pid = std::process::id();
    thread::spawn(move || {
        let sock = sock_path();
        if UnixStream::connect(&sock).is_err() {
            let bin = daemon_bin_path();
            if !bin.exists() {
                return;
            }
            let mut cmd = Command::new(bin);
            cmd.stdin(Stdio::null())
                .stdout(Stdio::null())
                .stderr(Stdio::null());
            unsafe {
                cmd.pre_exec(|| {
                    libc::setsid();
                    Ok(())
                });
            }
            let _ = cmd.spawn();
            for _ in 0..10 {
                thread::sleep(Duration::from_millis(40));
                if sock.exists() {
                    break;
                }
            }
        }
        if let Ok(mut stream) = UnixStream::connect(&sock) {
            let _ = writeln!(stream, "ADD {pid}");
        }
    });
}

fn human_bytes(b: u64) -> String {
    const KB: f64 = 1024.0;
    const MB: f64 = KB * 1024.0;
    let bf = b as f64;
    if bf >= MB {
        format!("{:.2} MB", bf / MB)
    } else if bf >= KB {
        format!("{:.1} KB", bf / KB)
    } else {
        format!("{b} B")
    }
}

fn open_today_dashboard() -> Result<()> {
    let today = Local::now().format("%Y-%m-%d").to_string();
    let path = log_path();

    // 按 (进程名, 域名/目标) 聚合当日流量，同时保留最近明细
    let mut summary: BTreeMap<(String, String), (u64, u64, String)> = BTreeMap::new();
    let mut recent = Vec::new();
    let mut total_tx = 0u64;
    let mut total_rx = 0u64;

    if let Ok(file) = File::open(&path) {
        for line in BufReader::new(file).lines().map_while(std::result::Result::ok) {
            let Ok(rec) = serde_json::from_str::<LogEntry>(&line) else {
                continue;
            };
            if rec.date != today {
                continue;
            }
            total_tx += rec.tx;
            total_rx += rec.rx;
            let target = if rec.host != "-" {
                format!("{} ({})", rec.host, rec.dst)
            } else {
                rec.dst.clone()
            };
            let entry = summary
                .entry((rec.comm.clone(), target.clone()))
                .or_insert((0, 0, String::new()));
            entry.0 += rec.tx;
            entry.1 += rec.rx;
            entry.2 = rec.time.clone();
            recent.push(format!(
                "  {}  {:<15} {:<4} ↑{:<9} ↓{:<9} {}",
                rec.time,
                rec.comm,
                rec.proto,
                human_bytes(rec.tx),
                human_bytes(rec.rx),
                target
            ));
        }
    }

    let mut lines = vec![
        format!(
            " 今日网络监控 ({today})  |  总上报: ↑{}  |  总下载: ↓{}  |  按 q 关闭",
            human_bytes(total_tx),
            human_bytes(total_rx)
        ),
        format!(" 日志文件: {}", path.display()),
        "─".repeat(86),
        " [按进程与目标汇总]".to_string(),
    ];

    if summary.is_empty() {
        lines.push("  今日暂无外部网络通信记录（若刚产生流量，等待最多 3 秒落盘后刷新）".to_string());
    } else {
        for ((comm, target), (tx, rx, last_time)) in &summary {
            lines.push(format!(
                "  {last_time}  {:<15} ↑{:<10} ↓{:<10} {}",
                comm,
                human_bytes(*tx),
                human_bytes(*rx),
                target
            ));
        }
        lines.push("─".repeat(86));
        lines.push(" [今日最近流水]".to_string());
        for item in recent.iter().rev().take(15) {
            lines.push(item.clone());
        }
    }

    let mut buf = api::create_buf(false, true)?;
    buf.set_lines(0.., false, lines)?;

    let cols: i64 = api::get_option_value("columns", &OptionOpts::default()).unwrap_or(120);
    let rows: i64 = api::get_option_value("lines", &OptionOpts::default()).unwrap_or(40);
    let width = (cols - 10).clamp(60, 104) as u32;
    let height = (rows - 8).clamp(14, 30) as u32;

    let win_cfg = WindowConfig::builder()
        .relative(WindowRelativeTo::Editor)
        .width(width)
        .height(height)
        .col(((cols - width as i64) / 2).max(0) as f64)
        .row(((rows - height as i64) / 2).max(0) as f64)
        .style(WindowStyle::Minimal)
        .border(WindowBorder::Rounded)
        .build();

    let _win = api::open_win(&buf, true, &win_cfg)?;
    let km_opts = SetKeymapOpts::builder().noremap(true).silent(true).build();
    buf.set_keymap(Mode::Normal, "q", "<Cmd>close<CR>", &km_opts)?;
    buf.set_keymap(Mode::Normal, "<Esc>", "<Cmd>close<CR>", &km_opts)?;
    Ok(())
}

fn setup() -> Result<()> {
    register_current_nvim();

    let opts = CreateCommandOpts::builder()
        .desc("查看今日 Neovim 网络行为看板")
        .build();
    api::create_user_command("NetMon", |_| open_today_dashboard(), &opts)?;
    Ok(())
}

#[nvim_oxi::plugin]
fn nvim_core() -> Result<Dictionary> {
    Ok(Dictionary::from_iter([(
        "setup",
        Function::from_fn(|()| setup()),
    )]))
}

```

---

### 7. 一键构建与赋权脚本 `~/.config/nvim/build.sh`

首次构建会自动检查 `nightly` `rust-src` 与 `bpf-linker`，使用临时文件加 `mv` 原子替换 `lua/nvim_core.so`（避免运行中的 Neovim 触发 `SIGBUS`），并为独立守护进程赋予最小 eBPF 权限：

```bash
#!/usr/bin/env bash
set -euo pipefail

NVIM_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$NVIM_DIR"

# 1. 确保已安装 Rust Nightly rust-src 组件与 bpf-linker
if ! command -v bpf-linker >/dev/null 2>&1; then
  echo "正在安装 bpf-linker..."
  cargo install bpf-linker
fi
rustup toolchain install nightly --component rust-src >/dev/null 2>&1 || true

# 2. 编译内核态 eBPF 字节码 (无标准库 bpfel-unknown-none)
echo "==> [1/3] 编译内核态 eBPF 探针..."
cargo +nightly build \
  --manifest-path "$NVIM_DIR/ebpf/Cargo.toml" \
  --target-dir "$NVIM_DIR/target" \
  -Z build-std=core \
  --target bpfel-unknown-none \
  --release

# 3. 编译用户态守护进程与 nvim-oxi 插件
echo "==> [2/3] 编译守护进程与 nvim_core 动态库..."
cargo build --release

mkdir -p "$NVIM_DIR/bin" "$NVIM_DIR/lua"

# 停止旧守护进程后更新二进制并赋予最小内核观测能力（免 root 运行 nvim）
pkill -f nvim-netmon-daemon 2>/dev/null || true
cp "$NVIM_DIR/target/release/nvim-netmon-daemon" "$NVIM_DIR/bin/nvim-netmon-daemon"

echo "==> [3/3] 为守护进程赋予最小 eBPF 权限 (cap_bpf, cap_perfmon, cap_net_admin)..."
sudo setcap cap_bpf,cap_perfmon,cap_net_admin+ep "$NVIM_DIR/bin/nvim-netmon-daemon"

# 原子替换 nvim_core.so，防止正在运行的 nvim 实例崩溃
TMP_SO="$NVIM_DIR/lua/.nvim_core.so.tmp.$$"
cp "$NVIM_DIR/target/release/libnvim_core.so" "$TMP_SO"
mv -f "$TMP_SO" "$NVIM_DIR/lua/nvim_core.so"

echo "✔ 构建完成！启动 nvim 后将在后台自动监控并写入 ~/.local/state/nvim/netmon.jsonl"

```

---

## 三、 编译与测试验证步骤

1. **赋予脚本可执行权限并构建**：
```bash
chmod +x ~/.config/nvim/build.sh
~/.config/nvim/build.sh

```


2. **启动并产生子进程网络请求**：
打开 `nvim`，在编辑器内执行一次外部网络请求测试进程树追踪与域名提取：
```vim
:!curl -sI https://github.com > /dev/null

```


3. **验证日志落盘与内置看板**：
等待约 3 秒聚合刷新周期后，在 `nvim` 中执行 `:NetMon`（或按 `Space + n + m`），即可在居中浮动窗口看到 `curl` 针对 `github.com` 的 DNS 查询与 HTTPS 上下行字节统计；也可直接在终端查看原始日志文件 `cat ~/.local/state/nvim/netmon.jsonl`。
