# AGENTS.md

本文写给在本仓库中工作的 AI 代理和开发者：项目概况、代码结构、各模块职责、界面分区，以及必须遵守的约定。
路径均相对于仓库根目录。源码注释和文档为中文。

---

## 1. 项目概况

- **Winc**：用 Rust 编写的轻量桌面代码编辑器，读作 /wɪŋk/。目标是冷启动约 0.1 s、打开大文件不卡、按键与滚动即时响应。
- **界面栈**：窗口用 `winit 0.30`；渲染由自研界面库 CPUI 的 `cpui-render` 在 **CPU 上**完成（文字整形、字形光栅化、逐像素合成），没有 GPU 和 Web 技术栈。图标几何来自 `cpui-icons`。
- **平台**：macOS 11+、Linux（X11/Wayland，glibc 2.28+）、Windows 10 1809+。主要在 macOS 上开发和测试。
- **语言与工具链**：Rust edition 2024，工具链 `1.99.1`（`rust-toolchain.toml` 自动选用）。workspace resolver 3。
- **版本号**：只在根目录 `VERSION` 中维护（当前 `0.4.0`）。各 crate 的 `Cargo.toml` 版本号不改。
- **许可证**：GPL-3.0-or-later。
- **分支**：`dev` 是默认分支和开发分支，PR 提到 `dev`；`main` 存放已发布的代码，只有维护者把 `dev` 合入 `main`。
- **主要功能**：多光标、拆分窗格、查找替换、语法高亮（自研 limn）、LSP/DAP、外部格式化工具、Markdown/图片/SVG/PDF/LaTeX/Word/表格预览、Git（差异、暂存、提交图、追溯）、内置终端、SSH 远程与 WSL、Vim 模式、插件系统、主题、英文/简中/繁中界面。

## 2. 常用命令

```bash
cargo run --release                       # 构建并运行（default-member 是 crates/winc）
cargo run --release -- <路径>              # 打开文件或目录
cargo fmt --all --check                   # 格式检查（CI 强制）
cargo clippy --workspace --all-targets -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
cargo xtask test                          # macOS/Linux：只测与 HEAD 相比改动涉及的 crate
cargo xtask test --all                    # macOS/Linux：测试整个 workspace
cargo test --workspace --locked --no-fail-fast   # Windows 上用这条（与 CI 相同）
cargo xtask bench                         # 启动、内存、滚动等性能预算测试
cargo xtask syntax [--check] [--bless]    # 由 languages/*.syntax 重新生成语法代码
```

`.winc/run.json` 中保存了本项目自己的运行配置（run / clean / run SSH / check / test）。

### xtask 子命令（`xtask/src/main.rs`）

| 子命令 | 作用 |
| --- | --- |
| `test [--all] [--base REV]` | 只测改动涉及的 crate（`dev.rs`），并清理过期产物 |
| `tidy` | 删除 `target/debug/deps` 中无引用的 `.rcgu.o`（macOS 问题） |
| `bench [n]` | release 构建，测启动、内存、滚动，对照性能预算（`bench.rs`） |
| `samples` | 在 `target/samples/` 生成大文件、超大文件、压缩文件用于测试 |
| `syntax [--check] [--bless]` | 生成 `crates/winc-syntax/src/lang/generated.rs` 与 `generated/*.rs`；`--bless` 同时更新高亮快照 |
| `vim-fixtures [--check] [--full] [--vim PATH]` | 用本机 vim 9.1 录制 Vim 对照用例到 `crates/winc-vim/fixtures/` |
| `app` / `dmg` | 打包 macOS `winc.app` 与 dmg |
| `sparkle` / `linux-appcast` / `windows-appcast` | 生成签名的更新源 |
| `icons DIR` / `file-icons` | 由 SVG 生成应用图标、文件类型图标 |
| `server [targets]` | 交叉编译 `winc-server` 到 `target/remote-server/` |

## 3. 代码结构

```
Winc/
├── Cargo.toml            # workspace：成员 crates/* 与 xtask；各 crate 的 release 优化级别是有意设置的，勿统一
├── VERSION               # 产品版本号（唯一来源）
├── clippy.toml           # 根 clippy 配置（另有 3 份 crate 级副本，见 §7）
├── rust-toolchain.toml / rustfmt.toml
├── .cargo/config.toml    # `cargo xtask` 别名；MSVC 静态链接 CRT
├── .winc/run.json        # 本项目的运行配置
├── .github/              # CI 工作流、贡献指南、Issue 模板
├── release/              # 各平台打包与发布脚本（见 release/README.md）
├── xtask/                # 开发自动化
└── crates/
    ├── winc/             # 可执行文件入口，只调用 winc_app::run()
    ├── winc-app/         # 应用本体：窗口、事件、全部界面（约 43 万行，最大）
    ├── winc-layout/      # 窗口布局几何（绘制与点击共用）
    ├── winc-editor/      # 无界面的编辑器逻辑（文档、文件树、Git、格式化…）
    ├── winc-core/        # 文本内核：行、编辑、撤销、选区、差异
    ├── winc-syntax/      # 语法高亮（limn）与语言定义
    ├── winc-lsp/         # LSP / DAP 客户端
    ├── winc-search/      # 项目搜索引擎
    ├── winc-preview/     # 预览的解析与光栅化
    ├── winc-typeset/     # Markdown 预览排版
    ├── winc-pty/         # 终端仿真 + 伪终端辅助进程
    ├── winc-backend/     # 文件系统访问入口（本机 / 远端虚拟路径）
    ├── winc-server/      # 运行在远端主机的服务进程（经 SSH）
    ├── winc-watch/       # 在 WSL/远端上监视目录
    ├── winc-config/      # 配置、状态、项目文件、插件清单
    ├── winc-keymap/      # 快捷键表
    ├── winc-theme/       # 配色、字体、尺寸常量、文件类型图标
    ├── winc-vim/         # Vim 模式的无界面部分
    ├── winc-i18n/        # 界面文案（Fluent）
    ├── winc-emoji/       # Emoji 序列规则
    └── winc-version/     # 版本号（编译时读取 VERSION）
```

### 3.1 crate 依赖分层（自底向上）

1. `winc-emoji`、`winc-version`、`winc-backend`、`winc-i18n`（无 winc 依赖）
2. `winc-core`（emoji）；`winc-pty`（emoji、version）
3. `winc-syntax`、`winc-vim`（core）；`winc-search`（backend、core）；`winc-preview`（backend、core、i18n）
4. `winc-watch`（backend、search）；`winc-config`（backend、syntax、i18n）；`winc-typeset`（emoji、preview、syntax、core、i18n）
5. `winc-lsp`（watch）；`winc-server`（backend、search、watch）；`winc-keymap`（config、i18n、preview）；`winc-theme`（backend、config、core、i18n、syntax）
6. `winc-layout`（config、keymap、theme）；`winc-editor`（backend、core、lsp、search、syntax、watch、config、preview、i18n）
7. `winc-app`（依赖以上几乎全部）→ `winc`（bin）

**原则：逻辑放在拥有它的 crate 中**。与界面无关的逻辑不要写进 `winc-app`；平台相关代码放在已有的平台模块之后。

## 4. 各模块功能

### 4.1 底层 crate

| crate | 职责 | 关键模块 / 类型 |
| --- | --- | --- |
| `winc-core` | 文本内核；位置用 `char` 偏移，行号从 0 开始 | `text`（`Lines`、`LineEnding`、indent、wrap、`EditBuffer`）、`editing`（edit/movement/selection/transform）、`diff`、`graph`（提交图）、`hash`；`Transaction`、`History`、`Selection`、`Change` |
| `winc-syntax` | 词法高亮 | `lexer`、`lang`（含生成代码）、`runtime`（`LanguageRegistry`，运行时 `.syntax` 规则）、`brackets`、`definition`（无 LSP 的跳转定义）；`Highlighter`、`highlight_block`、`TokenKind`。语言定义在 `crates/winc-syntax/languages/<id>.syntax`，格式见该目录 `README.md`，顺序见 `order.txt` |
| `winc-search` | 匹配、解码、遍历、并行搜索；远端用同一份代码 | `engine`（`Searcher`、`search_parallel`）、`matcher`、`query`（`Query`、`Filter`）、`walk`、`exclude`（`DEFAULT_EXCLUDE`）、`host` |
| `winc-lsp` | 按需启动的 LSP 客户端与 DAP，后台线程 | `client`、`server`、`transport`、`rpc`、`protocol`、`position`（`PositionEncoding`）、`dap` |
| `winc-editor` | **无界面**的编辑器：`Editor`（含 `Document` 与可选 `Workspace`），不做绘制 | `document/`（内容、磁盘、编码、大文件、诊断、editorconfig、语言）、`editing/`（命令、多光标、折叠/折行、搜索、片段、粘贴）、`workspace/`（tree 文件树、picker `FileIndex`、project_search、watch）、`navigation/`（书签、定义、用法、符号）、`git/`（blame、branch、commit、log、merge、rebase、sync、worktree）、`tools/`（format、http、latex、shell、wsl）、`diff_view`、`hex`、`backup`、`background`（后台任务池）、`panes`（窗格树） |
| `winc-backend` | **所有文件操作的入口**；远端文件用与本机相同的 `Path`（虚拟路径） | `fs`（与 `std::fs` 同名同义）、`remote`、`local`、`host_path`、`process`、`target`；`ensure_local` 拒绝虚拟路径 |
| `winc-server` | 远端主机上经 `ssh` 启动的进程，只用 stdin/stdout | 子命令 `watch`、`search`、`resolve`、`terminal` |
| `winc-watch` | inotify 目录监视（WSL / 远端），NUL 分隔协议，协议见 `lib.rs` 文档 | lib + bin |
| `winc-preview` | 预览的解析与光栅化，只处理字节与文本 | `image`、`svg`、`markdown`、`table`（xlsx/csv/SQLite）、`docx`、`epub`、`latex`、`pdf`、`pptx`、`synctex` |
| `winc-typeset` | Markdown 预览排版 | `block`、`inline`、`code`、`math`、`diagram`（flowchart/pie/sequence）、`table`；`LaidBlock`、`Memo` |
| `winc-pty` | 终端 VT 仿真（`vte`）+ 伪终端辅助进程 | `term`（`Terminal`）、`protocol`（两端共用的二进制帧）、`host`、`msys`；shell 集成脚本在 `crates/winc-pty/shell/` |
| `winc-config` | 配置与状态文件 | `Config`（用户 `config.json`、项目 `<root>/.winc/config.json`）、`State`（`state.json`）；`files`（配置目录、原子写、`canonicalize`）、`project`（`.winc-project`，兼容 `.code-workspace` 等）、`run`（`.winc/run.json`，视为不可信）、`plugin/`（插件清单；schema 为 `crates/winc-config/plugin.schema.json`） |
| `winc-keymap` | 快捷键表：`Preset` + 用户 `Custom`；`Lookup::Chord` 两段式 | `action`（`Action` 枚举）、`presets`、`custom`、`import`（导入其他编辑器键位） |
| `winc-theme` | `Palette`、`ViewFonts`、**尺寸常量**（`lib.rs` 约 890 行起：`TOP_BAR`、`ISLAND_MARGIN`、`STATUS_HEIGHT`、`TREE_ROW`…） | `palettes`、`winc`（默认主题）、`kinds`（文件类型图标与颜色）、`custom`（JSONC 用户主题）、`vscode`（导入 VS Code 主题） |
| `winc-vim` | Vim/Helix 模式的无界面部分 | `key`、`command`（`ENTRIES`）、`parser`、`vim`、`host`（`Host` trait）、`motion`、`operator`、`register`、`ex` |
| `winc-i18n` | Fluent 文案，`t!("id")` / `t!("id", k = v)` | `locales/{en-US,zh-CN}/<domain>.ftl`，13 个域：common、commands、editor、workspace、git、terminal、preview、settings、config、format、menu、lsp、debug |
| `winc-emoji` | ZWJ、肤色、旗帜、键帽等 Emoji 序列规则，文本、渲染、终端共用 | — |
| `winc-version` | 编译时嵌入 `VERSION` | — |

### 4.2 `winc-app` 顶层模块（`crates/winc-app/src/`）

`lib.rs` 的 `run()` 是入口。启动流程：helper 模式（askpass / elevated）→ crash 钩子与 `forbid_blocking` → 解析 CLI → 加载配置、语言、键位、状态 → 单实例（交给已运行的实例，或占锁）→ 后台预加载主题与字体 → 窗口出现前就把文件读进 `Editor` → 建 `EventLoop<Envelope>` 并运行 `Winc`。

| 路径 | 职责 |
| --- | --- |
| `winc.rs`、`winc/` | **多窗口层**：`Winc` 实现 winit `ApplicationHandler<Envelope>`，持有每个窗口的 `App`；`Shared` 为跨窗口状态（LSP `Hub` 等）；`Request` 为跨窗口操作（新窗口、打开设置、移动标签…） |
| `app.rs`、`app/` | **单窗口的 `App` 状态与全部功能**（见 4.3） |
| `view.rs`、`view/` | **绘制**：读取 `App` 状态画出每一帧（见 §5） |
| `field.rs` | `TextField`：单行/多行输入框 |
| `icons.rs`、`icons/` | 运行时描边绘制的界面图标（`cpui-icons`） |
| `cli.rs` | 命令行解析（`file:line:col`、`ssh://`、`--wait`、`--diff`、`-` 标准输入、`--new-instance`） |
| `instance.rs` | 单实例：锁、监听、转发启动参数 |
| `crash.rs` / `telemetry.rs` / `bench.rs` / `frame_log.rs` | 崩溃日志 / 匿名统计 / `WINC_BENCH` 基准模式 / `WINC_FRAME_LOG` 帧统计 |
| `updates.rs`、`release_notes.rs`、`relaunch.rs` | 应用内更新（非 macOS；macOS 用 `macos/updates.rs` Sparkle）、更新日志、重启 |
| `askpass.rs`、`credentials.rs`、`elevated.rs` | git/ssh 密码提示、系统密钥库、以管理员身份保存 |
| `system.rs`、`shell_command.rs`、`shell_integration.rs`、`web.rs` | 打开/显示文件、安装 `winc` 命令、Windows 右键菜单与文件关联、通过 `curl` 发 HTTP（不链接网络库） |
| `plugin_page.rs` | 插件页节点树的布局 |
| 平台模块 | `macos/`（全部 AppKit/ObjC）、`windows/`（Win32）、`x11.rs`、`wayland.rs`、`gnome.rs`、`portal.rs`、`color_scheme.rs`、`trash.rs`、`recents.rs`、`large_alloc.rs` |

### 4.3 `winc-app/src/app/` 功能模块

**核心规则**（见 `app.rs` 头部）：子模块只读写 `App` 的字段，自己不保存长期状态；`view/` 读取这些状态来绘制。

| 模块 | 职责 |
| --- | --- |
| `lifecycle/` | 启动、`handle_event`（`UserEvent` 总分派）与 `tick`、窗口、重绘与局部重绘（`damage.rs`）、外观/主题切换、提示框、通知、关闭、热退出备份、标题栏、`window/layout.rs`（`App::relayout`） |
| `input/` | `keyboard`（含输入法）、`mouse`、`touch`、`actions`（`App::run_action`，**每个命令的唯一实现**，快捷键/命令面板/菜单共用）、`palette`（命令面板）、`context_menu` |
| `editor/` | 编辑命令、多光标、折叠、粘性滚动、查找、跳转定义、格式化、剪贴板、滚动条、磁盘冲突、hex |
| `workspace/` | 会话、文件树及拖动、标签页、快速打开、全局搜索、文件监视、加载/保存、大纲、最近项目、窗格 |
| `git/` | Git 界面侧逻辑（约 4 万行）：状态刷新（后台单任务）、blame、分支、提交、日志、合并、变基、工作树、克隆 |
| `diff/` | 并排差异标签页 |
| `lsp/` | 每窗口的 LSP `Manager`；服务器进程在共享的 `lsp/hub.rs` |
| `debug/` | DAP 调试，由 `.winc/run.json` 驱动，适配器来自插件 |
| `terminal/` | 终端面板与标签页，基于 `winc-pty` 辅助进程；运行配置 |
| `preview/` | Markdown（可实时编辑）、图片/SVG、表格、PDF、LaTeX；解码在后台线程 |
| `plugins/` | 整个插件系统（约 8.6 万行）：安装、注册表与市场、JSON-RPC 代码插件（`code/`）、插件页、贡献点（主题/文件类型/键位）、菜单与按钮、权限、`winc plugin new/check/pack/import-vscode` |
| `settings/` | 设置浮层，修改即时生效并写回 `Config` |
| `remote/` | SSH 工作区（系统 `ssh` + 部署的 `winc-server`） |
| `vim/` | Vim 模式胶水层；关闭时 `App::vim` 为 `None` |
| `status/` | 状态栏项目、面包屑、语言选择 |
| `scroll/`、`animation/` | 滚动与惯性（只通过 `set_scroll_line`/`set_pane_scroll` 写）、动画时钟 |
| `hits.rs`、`hover.rs`、`focus.rs` | 命中区域表、悬停目标 `Hover`、键盘焦点 `Focus` |
| `bar_buttons.rs`、`fields.rs`、`selected.rs`、`setup.rs`、`tickets.rs` | 栏按钮、当前焦点输入框、向系统暴露选区、首次启动页、后台任务“最新者胜出”票据 |
| `snapshot/` | `#[cfg(test)]` 离屏界面行为测试（约 480 个） |

### 4.4 状态与事件流

- **每个窗口一个 `App`**（`crates/winc-app/src/app.rs` 中 `pub struct App`）。字段包括 `editor`、`config`、`state`、`focus`、`layout`、`hits`、`overlays`、`lsp`、`terminal`、`git`、`plugins`、`vim`、`settings`、`link: AppLink` 等。
- **分派**：winit → `Winc`（`winc/events.rs`）按窗口路由 → 目标 `App` 的处理（`app/lifecycle/events.rs`）→ 事件后 `Winc::after_event` 处理 `Shared.requests` 中的跨窗口请求。
- **键盘**（`app/input/keyboard.rs`）：模态框 → Esc 取消拖动 → 设置浮层 → 键位表 `winc_keymap::lookup` → `App::run_action(Action)` → 否则按 `Focus` 分给编辑区/输入框/文件树/picker。
- **后台任务**：用 `App::spawn_then(done, job)`、`spawn_blocking_then`、`spawn_ordered_then`（`app.rs` 约 1150 行）。任务完成后经 `WindowProxy` 发回 `UserEvent`；很多 `UserEvent` 只是唤醒信号，处理时再去轮询共享收件箱。测试中没有 proxy，任务内联执行并直接调用 `App::finished`。
- `App::tick()` 返回下次唤醒时间，`about_to_wait` 转为 `ControlFlow::WaitUntil`。

## 5. 界面分区

### 5.1 主窗口布局（逻辑像素，原点在左上角）

```
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│ (ISLAND_MARGIN = 6)                                                                           │
│ ┌─ 侧栏 sidebar ────────────────┐   ┊ ┌─ 顶栏 top_bar（TOP_BAR = 40）───────────────┐ ┌───────┐  │
│ │ [窗口按钮][侧栏开关][视图切换]   │ s ┊ │ 左侧控件│标签页…│预览│栏按钮│插件工具栏│窗口按钮 │ │ 插件  │ │
│ ├ sidebar_header：项目/分支+工具  ┤ p ┊ ├───────────────────────────────────────────┤ │ 面板  │ │
│ │ tree_filter（过滤框，可选）     │ l ┊ │ 编辑区 editor：                             │ │plugin_│ │
│ │ open_editors（已打开的编辑器）  │ i ┊ │   gutter 行号栏 │ text 文本 │ minimap ║滚动条│ │panel  │ │
│ │ tree：文件树 / 搜索 / 提交 /    │ t ┊ │   查找条 search（浮在右上角）                │ │（最右）│ │
│ │       插件页（SidebarView）    │   ┊ │   拆分窗格 panes + 分隔线 / 分栏预览          │ │       │ │
│ │ outline（大纲，文件视图底部）    │   ┊ ├── terminal_divider ───────────────────────┤ │       │ │
│ │                               │   ┊ │ 辅助栏（下方或右侧停靠）：终端/调试/问题/       │ │       │ │
│ │                               │   ┊ │ 大纲/搜索结果/插件停靠页                     │ │       │ │
│ └───────────────────────────────┘     └───────────────────────────────────────────┘ └───────┘ │
│ ┌─ Git 面板 git_panel（侧栏 + 编辑区下方，日志/提交图）──────────────────────────────────────────┐ │
│ └───────────────────────────────────────────────────────────────────────────────────────────┘ │
├─ 状态栏 status（STATUS_HEIGHT = 26；隐藏时只留 ISLAND_MARGIN）───────────────────────────────────┤
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**浮层**（从下到上绘制）：变更弹窗 / refs 浮窗 / 取色器 → 查找条 → 在文件中查找对话框 → 跳转条 / 快速打开与命令面板（同一张卡片）/ 位置浮窗 → 提示气泡 → ⌃Tab 标签切换 → 通知条与冲突卡片 → 补全列表 → 拖动卡片 → 功能对话框 / 设置浮层（铺满窗口）/ 插件输入框 / 项目图标对话框 → 窗口内菜单 → 提示框 alert → tooltip。

### 5.2 区域与代码对照

`app/`、`view/` 均指 `crates/winc-app/src/` 下的目录；`layout/` 指 `crates/winc-layout/src/`。

| 区域 | 布局（几何） | 绘制（view） | 状态 / 逻辑（app） |
| --- | --- | --- | --- |
| 主分区 `Layout` | `layout/lib.rs`（`Layout::compute`） | `view.rs`（`draw`：总绘制顺序） | `app/lifecycle/window/layout.rs`（`App::relayout` + 各 `place_*`） |
| 尺寸常量 | `crates/winc-theme/src/lib.rs` | — | — |
| 顶栏 / 标签栏 | `layout/lib.rs`（`tabs`）；`window/layout.rs`（`place_bar_buttons` 等） | `view/workspace/top_bar.rs`、`view/bar_buttons.rs` | `app/bar_buttons.rs`、`app/workspace/tab_drag.rs`；插件工具栏 `app/plugins/interface/bars.rs` |
| 自绘窗口按钮 | `app/lifecycle/title_bar.rs` | `view/workspace/top_bar.rs` | `app/lifecycle/title_bar.rs`、`gnome.rs` |
| 侧栏（文件树、视图切换） | `layout/workspace/sidebar.rs`（`SidebarView`、`TreeTool`） | `view/workspace/sidebar.rs`（+`sidebar/`）、`view/workspace/panel.rs` | `app/workspace/tree.rs`、`tree_filter.rs`、`tree_drag.rs` |
| 侧栏·搜索 | `layout/workspace/panel.rs` | `view/workspace/panel.rs`、`no_folder.rs` | `app/workspace/global.rs` |
| 侧栏·提交（Git） | — | `view/git/commit.rs` | `app/git/commit.rs`、`app/git/changes.rs` |
| 侧栏·插件页 | — | `view/plugin_page.rs` | `app/plugins/section_pages.rs` |
| 已打开的编辑器 / 大纲 | — | `view/workspace/open_editors.rs`、`outline.rs` | `app/workspace/open_editors.rs`、`outline.rs` |
| 编辑区（行号栏/文本/缩略图/标尺） | `layout/lib.rs`；`window/layout.rs`（`place_minimap`） | `view/editor.rs`（+`editor/`：area、caret、glyphs、minimap、sticky、hex、color_picker） | `app/editor.rs`、`app/editor/*` |
| 拆分窗格 / 分栏预览 | `app/workspace/panes.rs`（`place_panes`）、`window/layout.rs`（`place_split`） | `view.rs`（`draw_pane`、`draw_pane_dividers`） | `app/workspace/panes.rs`；窗格树 `winc_editor::panes` |
| 开始页 / 欢迎页 | — | `view/workspace/start.rs`、`view/editor/placeholder.rs` | `app/workspace/startup_view.rs`、`app/setup.rs` |
| 预览 | — | `view/preview.rs`（+`preview/`） | `app/preview.rs` |
| 差异 / 日志 / 合并 | — | `view/diff.rs`、`view/git/log.rs`、`view/git/merge.rs` | `app/diff.rs`、`app/git/log.rs`、`app/git/merge.rs` |
| 终端 / 辅助栏 | `window/layout.rs`（`place_terminal`、`place_terminal_dock`）、`app/terminal/split_layout.rs` | `view/terminal.rs`（+`terminal/`：tabs、grid、find、debug、problems） | `app/terminal.rs`、`app/terminal/docks.rs`、`app/workspace/aux_tabs.rs` |
| Git 面板（底部） | `app/plugins/panel.rs`（`place_git_and_plugin_panels`） | `view/git/panel.rs` | `app/git/panel.rs` |
| 插件面板（最右） | `app/plugins/panel.rs`（`place_plugin_panel`） | `view/plugin_page.rs`（+`plugin_page/`） | `app/plugins/*` |
| 状态栏 | `layout/lib.rs`（`status`） | `view/status.rs`（+`status/crumbs.rs`） | `app/status.rs`、`app/status/*` |
| 查找条 / 跳转条 | `layout/overlays.rs`（`SearchParts`、`goto_bar`） | `view/find_bar.rs`、`view/overlays.rs` | `app/editor/find.rs` |
| 快速打开 / 命令面板 | `layout/overlays.rs`（`PickerParts`） | `view/overlays.rs`（`draw_picker`） | `app/workspace/picker.rs`、`app/input/palette.rs` |
| 位置浮窗（定义/用法/书签） | `app/workspace/picker.rs`（`place_places`） | `view/editor/places.rs` | `app/editor/definition.rs` |
| 在文件中查找对话框 | — | `view/workspace/search_dialog.rs` | `app/workspace/search_dialog.rs` |
| 补全列表 | — | `view/suggest.rs`、`view/popover.rs` | `app/lsp/completion.rs` |
| 悬停提示 | — | `view/tooltip.rs`（+`tooltip/blame.rs`） | `app/hover.rs` |
| 通知条 | — | `view/overlays/notice.rs` | `app/lifecycle/notice.rs` |
| 功能对话框 | `layout/dialog.rs`（`DialogLayout`） | `view/dialog.rs` | `app/git/form.rs` 等 |
| 插件输入框 | `layout/plugin_input.rs` | `view/plugin_input.rs` | `app/plugins/inputs.rs` |
| 设置（浮层或独立窗口） | `layout/settings.rs`（+`settings/`） | `view/settings.rs`（+`settings/`）、`view/controls.rs` | `app/settings.rs`、`app/settings/*`；独立窗口 `winc/settings.rs` |
| 窗口内菜单 / 提示框 | — | `view/popup_menu.rs`、`view/alert.rs` | `app/input/context_menu/popup.rs`、`app/lifecycle/alert.rs` |
| ⌃Tab 标签切换 / 项目图标 | — | `view/workspace/tab_switch.rs`、`view/overlays/project_icon.rs` | `app/workspace/tab_switch.rs`、`project_icon.rs` |

`view/` 下的辅助模块：`card.rs`（浮层卡片出现/消失动画）、`drag.rs`（拖放提示）、`fields.rs`（输入框与插入点）、`shaped.rs`（需整形的等宽文字）。

### 5.3 每帧流程：布局 → 绘制 → 渲染

1. `App::redraw`（`app/lifecycle/window.rs`）调用 `prepare_frame`，其中执行 `relayout()`。
2. `relayout` 先用 `Layout::compute` 算出主分区，再用一串 `place_*` 补上 Git 面板、插件面板、终端、窗格、picker、大纲等。**很多字段在 `compute` 后是空矩形，要等对应的 `place_*` 填写。**
3. `renderer.draw(|frame| view::draw(self, frame))`。`view::draw` 规定全部绘制顺序：底色 → 侧栏 → 各窗格（前台窗格最后）→ 插件面板 → 终端 → Git 面板 → 状态栏 → 卡片圆角 → 浮层 → 对话框/设置 → 菜单/提示框 → tooltip。
4. 卡片圆角通过最后用窗口底色覆盖四角实现（`round_surface_corners`，半径见 `app/lifecycle/corners.rs`）。
5. 局部重绘目前只用于光标闪烁（`app/lifecycle/damage.rs`）；其余情况 `request_redraw()` 整帧重画。

### 5.4 命中测试与焦点

- **绘制即登记**：view 绘制时把可点击区域写入 `app.hits`（`app/hits.rs`），每帧清空重建；没有画出来的区域点不到。新增可点击元素时，要在绘制代码中登记命中区域。
- 判断函数 `winc_layout::hit(regions, x, y)`，重叠时取靠前的一项。
- 鼠标入口 `app/input/mouse.rs`；`app/input/mouse/target.rs` 的 `target_at` / `hover_at` 按层级判断（模态框 → 窗口边缘 → 窗口按钮 → 浮层 → 各区域），细分在 `regions.rs`、`click.rs`、`drag.rs`。
- 焦点枚举 `Focus`（`app/focus.rs`），`set_focus` 在 `app/lifecycle/events.rs`；焦点离开时 `relayout` 会自动关闭 picker、跳转条和查找对话框。

### 5.5 主题与图标

- `Palette` 与尺寸常量：`crates/winc-theme/src/lib.rs`；内置主题：`palettes.rs`、`winc.rs`、`veil.rs`、`list.rs`。
- 用户主题：JSONC，解析在 `custom.rs`，目录为配置目录下的 `themes/`（`winc_config` 的 `themes_dir()`）。
- 主题加载与切换：`app/lifecycle/appearance.rs`。
- 界面图标：`crates/winc-app/src/icons.rs` 与 `icons/`（运行时描边，不用位图）；文件类型图标见 `crates/winc-theme/src/kinds.rs` 和 `crates/winc-app/assets/file-icons/`（由 `cargo xtask file-icons` 生成）。

## 6. 配置与数据文件

| 文件 | 位置 / 说明 |
| --- | --- |
| 用户配置 `config.json` | macOS `~/Library/Application Support/winc/`；Linux `$XDG_CONFIG_HOME/winc/`；Windows `%APPDATA%\winc\`；便携版为 `winc.exe` 旁的 `data/` |
| 项目配置 | `<root>/.winc/config.json` |
| 状态 `state.json` | 与配置同目录，读取时容错 |
| 运行配置 | `<root>/.winc/run.json`（JSONC，视为不可信，执行前需批准；schema 见 `crates/winc-config/src/run.rs`） |
| 项目文件 | `.winc-project`（JSONC），兼容 `.code-workspace`、`.sublime-project`、IDEA 项目 |
| 插件清单 | `plugins/<目录>/plugin.json`，schema 为 `crates/winc-config/plugin.schema.json` |

写入均为原子操作（临时文件 → sync → rename）。

## 7. 开发约定与注意事项

### 7.1 必须遵守

- **CI 零警告**：`fmt --check`、`clippy -D warnings`、`doc`（`-D warnings`）、测试，在 macOS/Linux/Windows 三平台运行。
- **lint**：`unsafe_code = "deny"`；公开条目必须有文档（`missing_docs`）；返回 `Result`/可能 panic 的条目要写 `# Errors`/`# Panics` 小节；`unsafe` 块要有 `// SAFETY:` 注释；禁止 `dbg!`、`todo!`。
- **文件系统访问**：`winc-app`、`winc-editor`、`winc-preview` 有自己的 `clippy.toml`，禁止直接用 `std::fs::*`、`Path::exists/is_file/is_dir/metadata/read_dir`、`File::open/create`。一律用 **`winc_backend::fs`**（同时支持本机和远端虚拟路径）。仅涉及本机的代码可写 `#[allow(clippy::disallowed_methods, reason = "…")]`。测试代码已整体豁免。
- **canonicalize**：禁止 `std::fs::canonicalize` / `Path::canonicalize`，改用 `winc_config::files::canonicalize`（去掉 Windows `\\?\` 前缀）。
- **4 份 clippy.toml 必须同步**：根目录与上述 3 个 crate 的 `clippy.toml`（clippy 只读最近的一份）。修改根配置时同步修改另外三份，`xtask/src/dev.rs` 中有测试检查。
- **UI 线程不得阻塞等待远端 I/O**：`winc_backend::remote::forbid_blocking` 在运行时强制检查。耗时或远端操作走 `spawn_then` 系列。
- **过期结果**：后台任务用 `app/tickets.rs` 的票据实现“最新者胜出”，不要自己比较版本号。
- **跨窗口**：通过 `Request` / `Shared` 进行，不要直接访问其他窗口的 `App`。
- **界面文案**：全部放在 `winc-i18n`。新增字符串时，在同一个域的 `locales/en-US/*.ftl` 和 `locales/zh-CN/*.ftl` 中**同时**添加；代码中用 `winc_i18n::t!("id")`。新增域文件还要加入 `crates/winc-i18n/build.rs` 的 `FILES`。
- **生成文件勿手改**：`crates/winc-syntax/src/lang/generated.rs` 与 `generated/*.rs`，修改 `languages/*.syntax` 后运行 `cargo xtask syntax`。
- **新语言**：在 `crates/winc-syntax/languages/` 添加 `<id>.syntax` 并更新 `order.txt`；limn 不支持的写 `limn embedded`，放到 `src/runtime/<id>.syntax` 并登记在 `src/runtime.rs` 的 `BUILTIN`。
- **构建期嵌入资源**：`.ftl` 语言包（`winc-i18n/build.rs`）、`plugin.schema.json`（`winc-config/build.rs`）、图标与 `VERSION`（`winc/build.rs`）。修改这些文件后需重新构建才生效。

### 7.2 风格与取舍

- 注释与文档用中文，正式、中性，100 列折行；描述“做什么、为什么”，不写修改历史。
- 慎加依赖：项目重视二进制体积与启动速度，每个新依赖都要权衡（例如 HTTP 通过调用 `curl` 实现，不链接网络库）。
- 不要统一 `Cargo.toml` 中按 crate 设置的 release 优化级别，注释中有实测依据。
- 模块组织为 `foo.rs` + `foo/`（不用 `mod.rs`，`app/snapshot/mod.rs` 是唯一例外）。
- 功能模块（Git、终端、调试、插件、Vim）可单独关闭，关闭时不启动任何相关工作；新代码要遵循这种按需加载。
- 平台相关代码放在 `cfg` 门控的平台模块中（ObjC 全部在 `macos/`）。

### 7.3 测试

- 单元测试放在同级的 `<module>/tests.rs`，crate 内没有 `tests/` 目录。
- `winc-app` 的界面测试在 `app/snapshot/`：用 `app_with` / `blank_app` 构造 `App`，`offscreen` 创建 1280×820、2 倍缩放的离屏渲染器，`paint` 绘制一帧，`on_mouse_*` / `on_key` 模拟输入，断言行为而非像素。需要截图时调用 `shoot`，PNG 写到 `WINC_SNAPSHOT_DIR`（未设置时为系统临时目录下的 `winc-snapshots`）。`sample_folder(name)` 为每个测试建独立临时目录，名字不能重复。
- `git`、`lsp`、`remote`、`terminal` 的快照测试是 `#[cfg(unix)]`，在 Windows 上不运行。
- 测试检查行为而非外观；每个功能最多一两个聚焦的测试。数据丢失、写错目标、状态损坏类的测试必须保留；不要把错误行为写成预期结果。

### 7.4 提交与 PR

- 提交标题与 PR 标题格式：`type: subject`，`type` ∈ `build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test`，**不加 scope**；subject 用祈使语气，**只能是可打印 ASCII**（不能有中文、全角标点、emoji）。
- 每个 PR 关联一个 Issue（描述中写 `Fixes #123`），只做一件事，不夹带无关重构。
- 可能影响启动、内存或滚动时，运行 `cargo xtask bench` 并附上结果；界面改动附前后截图。
