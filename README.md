# linux-dot-config

个人 Linux 工具配置仓库（dotfiles）。每个工具一个子目录，内部结构与 `~/.config` 保持一致，方便整体复制或软链接管。

- 首次收录：`zellij`（2026-10-26，对应 zellij 0.45.1）
- 当前 `~/.config/zellij` 的内容与本仓库一致（含底部 tab 间白/灰交替的修复，见下文）
- 在接管之前，对 `~/.config/zellij` 的改动**不会**自动同步到本仓库，反之亦然

## 目录结构

```text
linux-dot-config/
├── README.md            ← 本文件
└── zellij/
    ├── config.kdl       ← 主配置：界面交互 + Byobu 风格快捷键 + high_contrast_byobu 主题
    └── layouts/
        └── byobu.kdl    ← 默认布局：全屏工作区 + 底部 1 行原生 tab 栏
```

## 快速试用（不改动现有配置）

不动 `~/.config/zellij`，直接用本仓库起一个会话（`--config-dir` 会同时切换 layouts 目录）：

```bash
zellij --config-dir "$HOME/Documents/kk/linux-dot-config/zellij"
```

校验配置是否合法（同样可以只试目录）：

```bash
zellij --config-dir "$HOME/Documents/kk/linux-dot-config/zellij" setup --check
```

编辑期间想反复试，也可以用环境变量：

```bash
export ZELLIJ_CONFIG_DIR="$HOME/Documents/kk/linux-dot-config/zellij"
```

## 接管为唯一配置（选一种）

**方式 A：整体复制（简单粗暴，效果等同现状）**

```bash
rm -rf "$HOME/.config/zellij"
cp -r "$HOME/Documents/kk/linux-dot-config/zellij" "$HOME/.config/zellij"
```

**方式 B：软链（推荐，从此本仓库是唯一源）**

```bash
mv "$HOME/.config/zellij" "$HOME/.config/zellij.bak.$(date +%F)"
ln -s "$HOME/Documents/kk/linux-dot-config/zellij" "$HOME/.config/zellij"
```

接管后正常流程就是：在本仓库改配置 → zellij 保存后热加载 → 观察效果 → git 提交留档。

> 日后再加新工具（如 git、starship、kitty）时，保持同样结构：`<工具名>/<配置文件>`，与 `~/.config` 内路径一一对应。

## zellij 配置速览

### 界面与交互

| 选项 | 作用 |
| --- | --- |
| `default_layout "byobu"` | 每次新会话加载底部 1 行 tab 栏布局 |
| `pane_frames false` | 关闭分屏四周粗边框 |
| `simplified_ui true` | 平直色块风格（tab 栏走 ASCII 分隔符、贴近 Byobu） |
| `mouse_mode true` | 滚轮翻页、点击切 tab、拖拽选中 |
| `scroll_buffer_size 50000` | 每个窗格 5 万行历史 |
| `copy_on_select true` | 选中即复制到系统剪贴板 |

### Byobu 风格快捷键（`keybinds clear-defaults=true`，默认按键已全部清空）

| 按键 | 动作 |
| --- | --- |
| F2 / Shift+F2 / Ctrl+F2 | 新建 tab / 上下分屏 / 左右分屏 |
| F3、F4（或 Alt+←/→） | 上一个 / 下一个 tab |
| Alt+1 … Alt+5 | 跳到第 N 个 tab |
| F8 | 重命名 tab（Enter 确认，Esc 取消） |
| Alt+↑ / Alt+↓ | 分屏间移动焦点 |
| Shift+F11（或 Alt+z） | 当前分屏最大化/还原 |
| Alt+w | 呼出/隐藏浮动小窗 |
| Ctrl+x | 关闭当前分屏 |
| F7（或 Alt+PgUp） | 进入翻页/搜索模式（j/k 翻行，`s` 或 `/` 输入搜索词，n/p 跳转） |
| F6 | Detach 挂起会话 |
| Ctrl+g | 锁定模式：禁用以上全部快捷键，再按解锁 |

### 布局（layouts/byobu.kdl）

`default_tab_template` 里 `children`（实际工作区）在上，底部挂一行 `zellij:tab-bar` 官方插件。

### 主题（high_contrast_byobu）

底部 tab 颜色由两组键控制：

- `ribbon_selected`：激活 tab —— 荧光绿背景 `166 227 161` + 纯黑文字
- `ribbon_unselected`：非激活 tab —— 暗色 `49 50 68`（Catppuccin surface0）背景 + `205 214 244` 文字

**关键考据 —— 非激活 tab 为什么必须把 `background` 和 `emphasis_1` 设成同值：**

zellij 0.42+ 的 tab-bar 插件在 `simplified_ui`（ASCII 分隔符）模式下，会按 tab 奇偶位置交替使用
`ribbon_unselected.background` 与 `ribbon_unselected.emphasis_1` 两种背景描出"斑马纹"；同时
`emphasis_1` 又兼任鼠标悬停高亮色，**两副担子合并在一个键上**。主题里不定义 `ribbon_unselected`
时，缺失值回落到内置默认（深灰 238 / 近白 255），这就是"非激活 tab 时白时灰"的根因。

- 源码位置：`default-plugins/tab-bar/src/tab.rs`（`render_tab`）
- 上游 issue：<https://github.com/zellij-org/zellij/issues/4249>（开放中，大意为"交替色无法单独主题化"）
- 本仓采用的取舍：全统一为 `49 50 68`，代价是悬停无高亮。若想要回悬停高亮，把 `emphasis_1`
  改为 `69 71 90`（#45475a），但"斑马纹"会一并回来 —— 一个键，两个后果，只能二选一。

另两处颜色也一并记录：

- `text_selected`：终端内鼠标拖拽选中 = 亮黄背景 `249 226 175` + 纯黑文字（这是本主题设计的初衷）
- 其余（table/list/frame/exit_code 等）沿用 Catppuccin Mocha 色板（粉色红 `243 139 168`、蓝 `137 180 250`、黄 `249 226 175`、正文 `205 214 244`、底色 `24 24 37`）

> 官方主题文档对该结构有完整说明：<https://zellij.dev/documentation/themes.html>。
> 新增主题可以放进 `zellij/themes/*.kdl`（改动会被 zellij 实时读取），也很用得上
> 官方测试插件 <https://github.com/imsnif/theme-tester> 预览全组件效果。

## 修改与热加载

- zellij 会**主动监视**主配置 `config.kdl`：多数字段保存后立即生效，无需重启会话
- 直接在 `config.kdl` 里定义的主题（本仓现状）改完即生效；独立 `themes/*.kdl` 同样实时生效
- 改完先跑 `zellij setup --check` 确认 KDL 语法（改坏了会报具体位置）

## Git 同步

初始提交已建于 `main` 分支。保留到远程仓库：

```bash
git remote add origin git@github.com:<你的用户名>/linux-dot-config.git
git push -u origin main
```

日常维护节奏：改动 zellij 配置验证无误后 `git add -A && git commit`，避免两边（`~/.config` 与本仓库）漂移太久。
