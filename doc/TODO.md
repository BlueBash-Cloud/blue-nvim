将个人 Neovim 配置与基于 `nvim-oxi` 自研的插件合二为一时，最核心的架构决策是采用 **“薄 Lua 引导层 + 单一 Cargo Workspace + 单体 `cdylib`（Uber-Plugin）”** 模式，而不是把每个插件编译成独立的 `.so` 文件。

将所有自研插件汇总编译为同一个动态库（如 `lua/nvim_core.so`），只链接一次 Rust 标准库与公共依赖，不仅能将总体积控制在数 MB 内、启动耗时压到 1 毫秒以下，还能让模糊搜索器、Git 引擎、状态栏与图标库在进程内直接共享同一套后台线程池、仓库句柄与内存缓存。

---

## 一、 同目录单体仓库（Monorepo）目录架构

Neovim 启动时只会按固定规则扫描 `init.lua`、`lua/`、`lsp/`、`queries/` 等运行时子目录，对同级目录下的 `Cargo.toml`、`crates/` 和 `target/` 完全无感。因此可以直接把 `~/.config/nvim` 本身作为一个标准的 **Rust Cargo Workspace**：

```text
~/.config/nvim/
├── init.lua                    # 极简入口（约 25 行）：首次自动编译检查 + 调用 require("nvim_core").setup()
├── pack_legacy.lua             # 仅保留极少数暂不重写的深水区插件（如 rustaceanvim / metals）
├── nvim-pack-lock.json         # Neovim 0.12 内置 vim.pack 锁文件
├── build.sh                    # 原子替换编译脚本（防运行期覆盖 .so 触发 SIGBUS）
├── Cargo.toml                  # Rust Workspace 根配置
├── Cargo.lock
│
├── lsp/                        # Neovim 原生 LSP 声明目录（替代 nvim-lspconfig）
│   ├── lua_ls.lua
│   └── taplo.lua
│
├── lua/
│   └── nvim_core.so            # Cargo 编译产物（由 target/release/libnvim_core.so 原子安装至此）
│
└── crates/                     # 所有用 Rust 重写的插件模块（按纯逻辑层与 UI 层解耦）
    ├── nvim_core/              # [cdylib] 唯一动态库入口：聚合挂载各子模块、注册全局键位/选项/主题
    ├── oxi_kit/                # [rlib] 基础底座：libuv AsyncHandle 跨线程调度器、高亮与浮动窗构建器
    ├── oxi_icons/              # [rlib] 替代 nvim-web-devicons：基于 phf 编译期完美哈希表的 O(1) 图标库
    ├── oxi_theme/              # [rlib] 替代色彩主题插件：直接调用 nvim_set_hl 批量刷入全量高亮组
    ├── oxi_ui/                 # [rlib] 替代 lualine + buffer_hint + F1 手册：状态栏缓存渲染与无焦点浮窗
    ├── oxi_git/                # [rlib] 替代 gitsigns：gix + imara-diff 内存级行内 Diff 与 Hunk/行级 Stage
    ├── oxi_picker/             # [rlib] 替代 telescope 全家桶：ignore + grep + nucleo 多线程模糊检索与文件树
    └── oxi_edit/               # [rlib] 编辑增强：无空格智能合并行、括号配对、跨文件 quickfix 替换助手

```

---

## 二、 插件重写边界划分（哪些该用 Rust 写，哪些直接删掉）

借助 Neovim 0.12 的原生能力演进，许多旧插件无需重写即可直接淘汰，把 Rust 开发精力集中在算力密集与高频交互模块上：

| 原有插件能力 | 在新架构中的归宿 | Rust 技术栈 / 原生替代方案 |
| --- | --- | --- |
| **Telescope 全家桶**（找文件、Grep、目录树、`ui.select`） | **Rust 重写**（`oxi_picker`） | `ignore`（遍历目录并过滤 `.gitignore`）+ `grep-searcher`（内存级 `rg`）+ `nucleo`（多线程模糊匹配）+ 双栏浮动窗 |
| **Gitsigns + Git 变动面板** | **Rust 重写**（`oxi_git`） | `gix`（纯 Rust 读取 `.git` 对象与索引）+ `imara-diff`（Histogram 算法）+ `set_extmark` 渲染符号与局部 Stage |
| **Lualine + Devicons + Buffer 浮窗** | **Rust 重写**（`oxi_ui` + `oxi_icons`） | `phf` 编译期静态哈希表查图标；订阅 `DiagnosticChanged` / `BufEnter` 预渲染状态栏字符串供 `%!v:lua...` 零分配读取 |
| **色彩主题（Evergarden / Kanagawa）** | **Rust 重写**（`oxi_theme`） | 在 Rust 中用强类型结构体定义调色板，启动时循环调用 `api::set_hl` 一次性注入，零 Lua 表构造开销 |
| **通用 LSP 配置（`nvim-lspconfig`）** | **原生替代**（直接移除） | 使用原生 `lsp/*.lua` 配合 `vim.lsp.enable()` 启动 `lua_ls`、`taplo` 等标准服务器 |
| **语法高亮框架（`nvim-treesitter`）** | **原生替代**（直接移除） | 用 `tree-sitter` CLI 管理编译好的 parser `.so`，在 `oxi_core` 的 `FileType` 事件里直接启动原生 Treesitter 高亮与折叠 |
| **撤销树 / 注释切换** | **原生替代**（直接移除） | 保留原生 `gc`/`gcc` 注释与内置 `:packadd nvim.undotree` |
| **自动补全（`blink.cmp`）** | **二选一**（原生极简或保留） | 追求纯血自研可基于内置 `vim.lsp.completion`（`autocomplete` 选项）做轻量补全封装；若重度依赖复杂 Snippet 与签名排版则保留 `blink.cmp` |
| **专属语言扩展（`rustaceanvim` / `metals`）** | **建议保留**（由 `vim.pack` 管理） | 涉及大量 `rust-analyzer` / `Metals` 私有扩展 LSP 协议与 Coursier 引导逻辑，完全重写维护成本过高，适合留在 `pack_legacy.lua` |

---

## 三、 核心机制设计：跨线程异步调度（避免阻塞主线程与段错误）

Neovim 的 C API 是**严格单线程**的。在 `nvim-oxi` 中，绝不能在后台 Rust 线程里直接调用 `nvim_oxi::api::*`；同时，像全库模糊检索、大文件 Diff 计算也不能放在主线程阻塞按键输入。

因此必须在 `crates/oxi_kit` 中封装一套标准的 **“后台多核计算 + 无锁队列 + `libuv::AsyncHandle` 唤醒主线程渲染”** 底座：

```rust
// crates/oxi_kit/src/dispatcher.rs
use std::sync::{mpsc, OnceLock};
use nvim_oxi::{libuv::AsyncHandle, schedule};

type UiTask = Box<dyn FnOnce() + Send + 'static>;

static TX: OnceLock<mpsc::Sender<UiTask>> = OnceLock::new();
static HANDLE: OnceLock<AsyncHandle> = OnceLock::new();

/// 在插件初始化时（主线程）调用一次，注册 libuv 异步唤醒句柄
pub fn init_dispatcher() -> nvim_oxi::Result<()> {
    let (tx, rx) = mpsc::channel::<UiTask>();
    let handle = AsyncHandle::new(move || {
        // Drain 所有已就绪的后台任务，投递到 Neovim 主事件循环安全执行 API 调用
        while let Ok(task) = rx.try_recv() {
            schedule(move |()| {
                task();
            });
        }
        Ok::<_, std::convert::Infallible>(())
    })?;

    let _ = TX.set(tx);
    let _ = HANDLE.set(handle);
    Ok(())
}

/// 供任意后台 Rayon / std::thread 线程调用：将 UI 更新闭包安全送回主线程
pub fn dispatch_to_nvim<F>(task: F)
where
    F: FnOnce() + Send + 'static,
{
    if let (Some(tx), Some(handle)) = (TX.get(), HANDLE.get()) {
        if tx.send(Box::new(task)).is_ok() {
            let _ = handle.send();
        }
    }
}

```

有了这层底座后，所有自研插件都遵循纯函数解耦模式：

1. **算法层纯 Rust 化**：例如 `oxi_git` 的 Diff 解析、`oxi_picker` 的 `nucleo` 匹配不依赖 `nvim-oxi`，直接在终端跑 `cargo test` 即可毫秒级验证逻辑。
2. **渲染层批量提交**：后台线程算完前 50 条匹配项或当前文件的 Diff Hunk 后，调用 `dispatch_to_nvim` 回到主线程，一次性更新 Buffer 行与 `extmark` 高亮。

---

## 四、 关键配置文件模板

### 1. Workspace 根配置 `Cargo.toml`

开启 LTO 与符号剥离以压缩 `.so` 体积，并统一管理 `nvim-oxi` 版本特性：

```toml
[workspace]
resolver = "2"
members = [
    "crates/nvim_core",
    "crates/oxi_kit",
    "crates/oxi_icons",
    "crates/oxi_theme",
    "crates/oxi_ui",
    "crates/oxi_git",
    "crates/oxi_picker",
    "crates/oxi_edit",
]

[workspace.dependencies]
# 根据当前 Neovim 版本开启对应 feature（如 neovim-0-11 或最新主干特性）与 libuv 支持
nvim-oxi = { version = "0.6", features = ["neovim-0-11", "libuv"] }
ignore = "0.4"
nucleo = "0.5"
gix = { version = "0.68", default-features = false, features = ["Status", "revision"] }
imara-diff = "0.1"
phf = { version = "0.11", features = ["macros"] }

[workspace.lints.rust]
unsafe_code = "deny"

[profile.release]
lto = "thin"
codegen-units = 1
strip = "symbols"
panic = "abort"

```

### 2. 唯一动态库入口 `crates/nvim_core/src/lib.rs`

注意 `#[nvim_oxi::plugin]` 宏修饰的函数名**必须与最终生成的 `.so` 文件名严格一致**（即 `fn nvim_core` 对应 `lua/nvim_core.so`，Lua 执行 `require("nvim_core")` 时会查找 C 符号 `luaopen_nvim_core`）：

```rust
// crates/nvim_core/src/lib.rs
use nvim_oxi::{Dictionary, Function, Result};

fn setup() -> Result<()> {
    oxi_kit::dispatcher::init_dispatcher()?;

    // 1. 基础编辑器选项与色彩主题（纯 Rust API 设置 vim.opt 与高亮组）
    oxi_theme::evergarden::apply()?;
    oxi_edit::options::apply()?;
    oxi_edit::keymaps::register_all()?;

    // 2. 挂载自研子插件（Autocmds、Commands、全局快捷键）
    oxi_ui::statusline::setup()?;
    oxi_ui::buffer_hint::setup()?;
    oxi_git::setup()?;
    oxi_picker::setup()?;

    Ok(())
}

#[nvim_oxi::plugin]
fn nvim_core() -> Result<Dictionary> {
    Ok(Dictionary::from_iter([
        ("setup", Function::from_fn(|()| setup())),
        // 暴露给 statusline 表达式调用的高频同步接口
        ("statusline", Function::from_fn(|()| oxi_ui::statusline::render())),
        // 按需暴露给外部命令或脚本调用的 API
        ("git_status", Function::from_fn(|()| oxi_git::open_picker())),
    ]))
}

```

### 3. 防崩溃原子构建脚本 `build.sh`（Linux 必看坑点）

在 Linux 下，当 Neovim 正在运行并已通过 `dlopen` 将 `lua/nvim_core.so` 映射进内存时，**千万不要直接用 `cp target/release/libnvim_core.so lua/nvim_core.so` 覆盖原文件**——直接覆写正在被 `mmap` 的同一 inode 会导致当前运行的 Neovim 立即触发 `SIGBUS` 崩溃退出。

必须使用 `install` 或“临时文件 + `mv`”原子替换目录项（创建新 inode，旧进程继续持有旧文件描述符直至 `:restart`）：

```bash
#!/usr/bin/env bash
set -euo pipefail

NVIM_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$NVIM_DIR"

cargo build --release -p nvim_core

mkdir -p "$NVIM_DIR/lua"
# 先写入同目录临时文件再 mv 原子替换 inode，确保正在运行的 nvim 进程不会触发 SIGBUS
TMP_SO="$NVIM_DIR/lua/.nvim_core.so.tmp.$$"
cp "$NVIM_DIR/target/release/libnvim_core.so" "$TMP_SO"
mv -f "$TMP_SO" "$NVIM_DIR/lua/nvim_core.so"

echo "✔ nvim_core.so 构建并原子更新完成，在 Neovim 中执行 :restart 即可生效"

```

### 4. 极简引导入口 `init.lua`

Lua 层退化为纯粹的“构建引导器 + 极少数保留插件声明”，并在编辑器内直接提供一键异步重编并热重启的闭环开发体验：

```lua
local config_dir = vim.fn.stdpath("config")
local core_so = config_dir .. "/lua/nvim_core.so"

-- 1. 新机器首次克隆配置仓库时，若尚未编译 .so 则自动同步构建一次
if not vim.uv.fs_stat(core_so) then
  vim.notify("首次启动：正在编译 Rust nvim_core 插件库...", vim.log.levels.INFO)
  local res = vim.system({ config_dir .. "/build.sh" }, { text = true }):wait()
  if res.code ~= 0 then
    error("nvim_core 编译失败:\n" .. (res.stderr or ""))
  end
end

-- 2. 一键启动所有 Rust 自研核心配置与插件（主题、键位、状态栏、Git、Picker）
require("nvim_core").setup()

-- 3. 加载极少数保留的外部深水区插件（如 rustaceanvim / metals）
require("pack_legacy")

-- 4. 自举开发工作流：在 Neovim 内改完 crates/ 代码后，一键后台重编并自动 :restart 热重载
vim.api.nvim_create_user_command("RustConfigRebuild", function()
  vim.notify("正在后台增量编译 nvim_core...", vim.log.levels.INFO)
  vim.system({ config_dir .. "/build.sh" }, { text = true }, function(out)
    vim.schedule(function()
      if out.code == 0 then
        vim.cmd.restart()
      else
        vim.notify("编译失败:\n" .. (out.stderr or ""), vim.log.levels.ERROR)
      end
    end)
  end)
end, { desc = "增量重编 Rust 配置插件并热重启 Neovim" })

```

---

## 五、 推荐的渐进式迁移路线

由于你已经在同一个目录下配置了 `rustaceanvim`，当你用 Neovim 打开 `~/.config/nvim/crates/` 编写自己的插件时，可以直接享受完整的 `rust-analyzer` 补全与跳转，改完执行 `:RustConfigRebuild` 即可在 1~2 秒内重编并原地重启生效：

1. **第一阶段（先搭骨架与无状态模块）**：搭好 Workspace、`oxi_kit` 异步调度器，先把 `options`、`keymaps`（包括刚才写的无空格合并行、窗口缩放）、`buffer_hint`、`evergarden` 主题和 `oxi_icons` 迁入 `nvim_core`，跑通编译与 `:RustConfigRebuild` 闭环。
2. **第二阶段（替换状态栏与 Git）**：接入 `oxi_ui` 状态栏，随后用 `gix` + `imara-diff` 实现 `oxi_git`，替换掉 `lualine` 与 `gitsigns`。
3. **第三阶段（攻坚 Picker 彻底摘掉 Plenary 与 Telescope）**：基于 `nucleo` + `ignore` 实现统一浮动选择器 `oxi_picker`，一次性接管找文件、带参 Grep、目录浏览与 `vim.ui.select` Code Action 弹窗。
