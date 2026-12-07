# dotfiles

用 [chezmoi](https://www.chezmoi.io/) 管理的个人 dotfiles —— **Arch Linux + niri (Wayland)** 桌面。

## 包含的配置

| 路径 | 内容 |
|---|---|
| `dot_config/niri/` | niri 合成器，模块化：`binds` 快捷键、`colors`/`glow` 配色、`layout` 布局、`monitor` 输出、`rules` 窗口规则、`animations` 动画、`effects` 护眼/普通特效、`scripts/` 亮度/壁纸/shell 工具脚本 |
| `dot_config/alacritty/` | Alacritty 终端（含 noctalia 主题） |
| `dot_config/noctalia/` | noctalia shell：状态栏、启动器、mpvpaper 动态壁纸、壁纸选择器 |

niri 用 `include` 把各模块拼起来（见 `config.kdl` 顶部），`__custom__.kdl` / `input__custom__.kdl` 是个人覆盖层，更新时自动保留。

---

## 安装 chezmoi

```sh
# Arch
sudo pacman -S chezmoi
```

## 在新机器上恢复（一键）

```sh
chezmoi init --apply git@github.com:eMoonT/dotfiles.git
# 或 https：
chezmoi init --apply https://github.com/eMoonT/dotfiles.git
```

这会把仓库拉到 `~/.local/share/chezmoi` 并把所有配置应用到 home。

---

## 日常使用方法

### 标准修改流程

```sh
chezmoi edit ~/.config/niri/binds.kdl   # 1. 编辑源文件
chezmoi diff                            # 2. 看差异
chezmoi apply                           # 3. 应用到 ~
chezmoi cd                              # 4. 进源目录
git add -A && git commit -m "改了什么" && git push   # 5. 提交
```

### 常用命令

| 命令 | 作用 |
|---|---|
| `chezmoi edit <目标路径>` | 编辑源文件（如 `chezmoi edit ~/.config/niri/config.kdl`） |
| `chezmoi diff` | 比较「源文件」和「实际 home」的差异 |
| `chezmoi apply` | 把源文件应用到 home |
| `chezmoi add <文件或目录>` | 把 home 的现有文件纳入管理 |
| `chezmoi cd` | 进入源目录（`~/.local/share/chezmoi`，是个 git 仓库） |
| `chezmoi update` | 拉远程最新 + 应用（换机或同步） |
| `chezmoi managed` | 列出所有被管理的文件 |
| `chezmoi doctor` | 自检环境 |

### 直接改 ~/.config 后怎么同步回来

```sh
# 改完 ~/.config/... 后，把改动收回源目录
chezmoi add ~/.config/niri/binds.kdl
chezmoi cd && git add -A && git commit -m "..." && git push
```

---

## 源文件命名约定

chezmoi 用前缀表达文件属性，源目录里的文件名会「翻译」成 home 里的路径：

| 源文件名 | 应用到的路径 |
|---|---|
| `dot_config/niri/config.kdl` | `~/.config/niri/config.kdl` |
| `dot_bashrc` | `~/.bashrc`（`dot_` = 开头的点） |
| `executable_foo.sh` | 同路径，并加可执行位 |
| `private_secret` | 同路径，权限 600 |
| `symlink_effects.kdl` | 创建符号链接（不是普通文件） |
| `xxx.tmpl` | chezmoi 模板（`{{ .变量 }}`） |

> 注意：仓库里的 `__custom__.kdl` / `input__custom__.kdl` 不是 chezmoi 语法，而是 **niri `include` 的个人覆盖层**，被 `config.kdl` 引用，chezmoi 只当普通文件同步。

---

## 目录

```
~/.local/share/chezmoi        # 源目录（= 本仓库）
├── dot_config/
│   ├── niri/                 # → ~/.config/niri/
│   ├── alacritty/            # → ~/.config/alacritty/
│   └── noctalia/             # → ~/.config/noctalia/
└── README.md
```

---

## 注意

- 这套配置针对 **Arch Linux + niri + MediaTek/Mali（anland）** 环境，显示器/GPU 相关的部分换机要调。
- **系统级文件不在本仓库**：`/usr/bin/Xwayland` 包装脚本、`/etc/systemd/` 单元、`/usr/lib/anland/` 等需要按环境手动恢复，chezmoi 只管理 home 下的用户配置。
- 涉及本机文件锁/缓存的目录（如浏览器 profile、`~/.cache`）不应 `chezmoi add`。
