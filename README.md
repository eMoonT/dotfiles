# dotfiles

用 [chezmoi](https://www.chezmoi.io/) 管理的个人 dotfiles —— **Arch Linux + niri (Wayland)** 桌面。

## 包含的配置

| 路径 | 内容 |
|---|---|
| `dot_zshrc` | zsh 配置：zinit 插件管理、starship 提示符、补全/高亮/自动建议 |
| `dot_config/starship.toml` | starship 提示符（noctalia 配色、git/语言模块） |
| `dot_config/nvim/` | Neovim 配置 —— **AstroNvim**（lazy.nvim + community + polish） |
| `dot_config/niri/` | niri 合成器：`binds`/`colors`/`layout`/`monitor`/`rules`/`animations`/`effects` 模块 + `scripts/` 工具脚本 |
| `dot_config/alacritty/` | Alacritty 终端（noctalia 主题） |
| `dot_config/noctalia/` | noctalia shell：状态栏、启动器、mpvpaper 动态壁纸 |
| `dot_config/fish/` | fish shell 配置（备选 shell） |
| `dot_config/fcitx5/` | fcitx5 输入法（Rime） |
| `dot_config/btop` `gtk-3.0` `gtk-4.0` `qt5ct` `qt6ct` | 主题与外观 |

niri 用 `include` 把各模块拼起来（见 `config.kdl` 顶部），`__custom__.kdl` / `input__custom__.kdl` 是个人覆盖层，更新时自动保留。

---

## 依赖安装

一次性装齐（Arch）：

```sh
sudo pacman -S --needed \
  zsh git curl unzip less fzf \
  neovim ripgrep fd tree-sitter-cli nodejs npm python gcc make lazygit \
  ttf-jetbrains-mono-nerd zoxide
```

## 安装 paru
```sh
sudo pacman -S --needed base-devel git 
git clone https://aur.archlinux.org/paru.git 
cd paru 
makepkg -si
```
## 安装 noctalia & nyxuri
```sh
paru -S noctalia nyxuri
```


| 用途 | 包 | 说明 |
|---|---|---|
| **zsh + zinit** | `zsh` `git` | zinit 首次启动自动 `git clone` 到 `~/.local/share/zinit` |
| **starship** | （由 zinit 自动下载） | `.zshrc` 里 `zinit ice from"gh-r"` 从 GitHub Release 拉二进制；也可 `pacman -S starship` 提前装 |
| **fzf-tab** | `fzf` | Tab 补全菜单用 fzf 选 |
| **AstroNvim** | `neovim` `git` `ripgrep` `fd` `lazygit` `nodejs` `npm` `python` `gcc` `make` `tree-sitter-cli` | 缺 LSP/treesitter 会功能受限 |
| **图标字体** | `ttf-jetbrains-mono-nerd` | 提示符/编辑器/终端的 Nerd Font 图标（也可换 `ttf-nerd-fonts-symbols`） |

> 字体装完在 alacritty / niri 里指定该 Nerd Font 为终端字体，图标才正常显示。

---

## 安装 chezmoi

```sh
sudo pacman -S chezmoi
```

## 在新机器恢复（一条命令）

```sh
chezmoi init --apply git@github.com:eMoonT/dotfiles.git
# 或 https：
chezmoi init --apply https://github.com/eMoonT/dotfiles.git
```

拉下来后所有配置直接应用。首次进 zsh，zinit 会自动下载自己 + 各插件 + starship；首次进 `nvim`，lazy.nvim 会自动装插件。

---

## zsh + zinit

配置在 `dot_zshrc`，**无需手动装 zinit**——首次启动 zsh 时脚本会自动 clone：

```sh
git clone https://github.com/zdharma-continuum/zinit ~/.local/share/zinit/zinit.git
```

`.zshrc` 里加载的插件：

| 插件 | 作用 |
|---|---|
| `starship/starship` | 提示符（从 GitHub Release 下载二进制） |
| `zsh-users/zsh-completions` | 补全定义库 |
| `zsh-users/zsh-autosuggestions` | 输入时灰色提示历史命令 |
| `zsh-users/zsh-syntax-highlighting` | 命令语法高亮（**必须最后加载**） |
| `zsh-users/zsh-history-substring-search` | ↑↓ 按已输入前缀搜历史 |
| `Aloxaf/fzf-tab` | Tab 补全菜单换成 fzf 选择（需 `fzf`） |
| `skywind3000/z.lua` | 智能目录跳转（`z 目录名`） |
| `OMZ::plugins/sudo` | 双击 Esc 给命令加 sudo |

### 常用 zinit 命令

| 命令 | 作用 |
|---|---|
| `zinit update --all` | 更新所有插件 |
| `zinit self-update` | 更新 zinit 自身 |
| `zinit list` | 列出已装插件 |
| `zinit delete <插件名>` | 删除插件 |

### 设为默认 shell

```sh
# 确认在 /etc/shells
grep -q /usr/bin/zsh /etc/shells || echo /usr/bin/zsh | sudo tee -a /etc/shells
sudo usermod -s /usr/bin/zsh "$USER"
```

重新登录生效。

### ⚠️ 已知小坑：`useradd -m<Tab>` 报 `invalid option definition`

Arch 自带的 `/usr/share/zsh/functions/Completion/Unix/_user_admin` 里 description 写了 `sub[ud]id`，方括号破坏 `_arguments` 解析。修：

```sh
sudo sed -i 's/sub\[ud\]id/subuid\/subgid/g' /usr/share/zsh/functions/Completion/Unix/_user_admin
rm -f ~/.zcompdump
```

（`pacman -Syu` 更新 zsh 后可能复发，重跑即可。）

---

## starship

提示符，由 zinit 从 GitHub Release 自动下载（`dot_zshrc` 里 `zinit ice from"gh-r"` 那段），不需要单独安装。

配置文件：`dot_config/starship.toml`，采用 **noctalia 配色**，启用了 git、目录、语言版本（node/python/rust/go…）、命令耗时、代理等模块。

- 自定义某模块显示/隐藏，改 `[模块名]` 段的 `format` / `disabled`
- `right_format = "$all"` 会把所有未显式配置的模块显示在右侧（含 `container` 模块——在 systemd-nspawn 容器里会显示 `⬢ [systemd-nspawn]`，不想要就 `[container] disabled = true`）
- 验证：`starship prompt` 直接看渲染效果

手动装（可选）：`sudo pacman -S starship`

---

## AstroNvim（Neovim）

配置在 `dot_config/nvim/`，是 **AstroNvim v4** 结构：

```
init.lua          # 引导 lazy.nvim，加载 lazy_setup / polish
lua/lazy_setup.lua
lua/community.lua # AstroCommunity 插件包
lua/polish.lua    # 本地自定义（不会被 update 覆盖）
lua/plugins/      # 自己的插件配置
lazy-lock.json    # 插件版本锁定
```

### 首次使用

装好依赖（neovim、git、ripgrep、fd、nodejs、npm、python、gcc、tree-sitter-cli）后，直接：

```sh
nvim
```

`init.lua` 会自动 clone `lazy.nvim` 并安装所有插件（首次约几分钟，需联网）。装完 `:Lazy` 看状态。

### 升级 AstroNvim

在 nvim 里：

```
:AstroUpdate
```

或升级所有插件：`:Lazy update`。

### 注意

- **本地自定义放 `lua/plugins/` 或 `lua/polish.lua`**——`AstroUpdate` 不会覆盖这两个位置
- `lazy-lock.json` 已锁定插件版本，新机器装出来是同一套版本
- 缺 `ripgrep`/`fd` → Telescope 搜索会退化成慢速；缺 `nodejs`/`npm` → LSP 装不上
- 图标显示成方框 → 装 Nerd Font 并在终端指定它

---

## chezmoi 日常用法

### 标准修改流程

```sh
chezmoi edit ~/.zshrc          # 编辑源文件
chezmoi diff                   # 看差异
chezmoi apply                  # 应用到 ~
chezmoi cd && git add -A && git commit -m "改了什么" && git push
```

### 常用命令

| 命令 | 作用 |
|---|---|
| `chezmoi edit <目标路径>` | 编辑源文件 |
| `chezmoi diff` | 比较源和实际 |
| `chezmoi apply` | 应用 |
| `chezmoi add <文件/目录>` | 纳入管理 |
| `chezmoi cd` | 进源目录（git 仓库） |
| `chezmoi update` | 拉远程 + 应用 |
| `chezmoi managed` | 列出被管理文件 |

### 源文件命名约定

| 源文件名 | 应用到的路径 |
|---|---|
| `dot_zshrc` | `~/.zshrc` |
| `dot_config/nvim/` | `~/.config/nvim/` |
| `executable_xxx` | 同路径 + 可执行位 |
| `private_xxx` | 权限 600 |
| `symlink_xxx` | 符号链接 |
| `xxx.tmpl` | chezmoi 模板 |

---

## 注意

- 配置针对 **Arch Linux + niri + MediaTek/Mali（anland）** 环境，显示器/GPU 相关部分换机要调
- **系统级文件不在本仓库**：`/usr/bin/Xwayland` wrapper、`/etc/systemd/` 单元、`/usr/lib/anland/` 等需按环境手动恢复
- 浏览器 profile / `~/.cache` 不应 `chezmoi add`
