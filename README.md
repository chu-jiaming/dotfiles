# 🛠️ Dotfiles

Personal dotfiles for macOS, managed with [GNU Stow](https://www.gnu.org/software/stow/).

<p align="left">
  <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/GNU%20Stow-2C2C2C?style=flat-square&logo=gnu&logoColor=white" />
  <img src="https://img.shields.io/badge/Zsh-F15A24?style=flat-square&logo=zsh&logoColor=white" />
  <img src="https://img.shields.io/badge/Yabai-3A3A3A?style=flat-square" />
  <img src="https://img.shields.io/badge/Ghostty-282C34?style=flat-square" />
</p>

![Terminal](./assets/terminal.png)

## 📦 Setup

```zsh
brew install stow

git clone git@github.com:chu-jiaming/dotfiles.git ~/dotfiles
cd ~/dotfiles

./install.sh
```

The repository mirrors `$HOME` and Stow creates symlinks automatically.

```text
~/dotfiles/.zshrc
        ↓
~/.zshrc

~/dotfiles/.config/yabai/yabairc
        ↓
~/.config/yabai/yabairc
```

## 🔄 Daily Workflow

Treat `~/dotfiles` as the source of truth, especially when adding, deleting, or
renaming files. Existing files can also be edited through their symlinks in
`$HOME`, but structural changes should be made in the repository.

```zsh
cd ~/dotfiles

# Edit, add, delete, or rename configuration files here.
vim .config/yabai/yabairc
```

Run the installer after structural changes. It uses `stow --restow` to create
links for new files and remove obsolete managed links. It does not overwrite
unrelated regular files; Stow reports a conflict instead.

```zsh
./install.sh
```

Then review and commit the changes:

```zsh
git diff
git status
git add .config/yabai/yabairc
git commit -m "update yabai config"
git push
```

When editing an existing linked file, editing either path changes the same
file:

```text
~/dotfiles/.config/yabai/yabairc
        ↕
~/.config/yabai/yabairc
```

## Shadowrocket

Import [proxy.conf](https://raw.githubusercontent.com/chu-jiaming/dotfiles/main/.config/shadowrocket/proxy.conf)
via **Config → +**, select **Use Config**, then set **Home → Global Routing → Config**.
Shadowrocket downloads the profile separately from Stow. Edit
[direct.list](.config/shadowrocket/direct.list), push to `main`, then use **Compile Config**
to refresh the list. Use **Update Config** for changes to the profile itself.

- Use a proxy node with an IP address. A node hostname may require system DNS before the tunnel starts.
- Turn on **Settings → UDP → Enable Relay** and **Include All Networks**.
  Turn off **Global Routing → Enable Fallback** to avoid switching nodes.
  Use **Always On** for automatic reconnection where available.
- Domains in `direct.list` use AliDNS over HTTPS for local CDN selection.
  AliDNS can see those queries and your public IP. Default and fallback DNS use
  Cloudflare DoH through the proxy. An empty fallback selects the system resolver.
- Direct access applies to matching hosts in any app. Shared services and IP-only
  calls, including some meeting media, stay proxied. A node without UDP support
  can cause calls to fail. Direct connections expose your network IP to those hosts.
- The profile only governs traffic captured by Shadowrocket. Existing direct connections
  can survive a node outage. The profile cannot block traffic after the VPN stops.

Check **Config → Test Rule** with `www.bilibili.com`, `mp.weixin.qq.com` and
`meeting.tencent.com` (DIRECT), then `www.qq.com` and `example.org` (PROXY).
Keep credentials, subscription URLs and exported client state out of this public repository.

---

# ⌨️ Shortcut Keys

## ⚙️ 1. 系统与服务

| 快捷键 | 操作 |
| ------ | ---------------------- |
| `⌃⌥⌘Y` | 重启 Yabai 服务 |
| `⌃⌥⌘S` | 重启 skhd 服务 |
| `⌃⌥⌘T` | 占位操作（当前为 `true`，无实际效果） |
| `⌃⌥⌘R` | 同时重启 Yabai 与 skhd |

## 🪟 2. 窗口管理（Yabai）

### 🎯 聚焦与移动

| 快捷键 | 操作 |
| --------------------------------- | ---------------------------------------- |
| `⌃⌘H` / `⌃⌘J` / `⌃⌘K` / `⌃⌘L` | 分别聚焦左 / 下 / 上 / 右侧窗口 |
| `⌃⌥H` / `⌃⌥J` / `⌃⌥K` / `⌃⌥L` | 平铺窗口：与左 / 下 / 上 / 右窗口交换位置；浮动窗口：移动到相应半屏位置 |
| `⌃⌥⌘H` / `⌃⌥⌘J` / `⌃⌥⌘K` / `⌃⌥⌘L` | 将当前窗口 warp 到左 / 下 / 上 / 右侧窗口位置 |
| `⌃⌥1` … `⌃⌥9` | 将当前窗口移动到空间 1 … 9 |
| `⌃⌥0` | 将当前窗口移动到空间 10 |
| `⌥⌘Tab` | 将当前窗口移动到下一台显示器；到末尾时循环到上一台，并聚焦该窗口 |

### 📐 调整尺寸与布局

| 快捷键 | 操作 |
| ---------- | --------------------------------- |
| `⌃⌥↓` | 向下扩大窗口 100 px；必要时改为向下侧边界调整 |
| `⌃⌥←` | 向左缩小窗口 100 px |
| `⌃⌥→` | 向右扩大窗口 100 px |
| `⌃⌥↑` | 向上扩大窗口 100 px |
| `⌃⌥Return` | 近似最大化：占当前显示器 `90% × 90%`，保留边距 |
| `⌃⌥X` | 将当前窗口居中 |
| `⌃⌥F` | 浮动窗口：铺满显示器；平铺窗口：切换 Yabai 全屏缩放 |
| `⌃⌥R` | 轮换当前空间中的窗口顺序 |
| `⌃⌥E` | 均分当前空间中所有平铺窗口 |
| `⌃⌥O` | 切换当前窗口节点的横向 / 纵向分割方向 |
| `⌃⌥T` | 切换浮动状态；切换为浮动后自动居中 |
| `⌃⌥=` | 当前窗口宽、高各增加 50 px（配置中为物理键码 `0x18`） |
| `⌃⌥-` | 当前窗口宽、高各减少 50 px（配置中为物理键码 `0x1B`） |

## 🚀 3. 应用启动

| 快捷键 | 操作 |
| ----- | ---------- |
| `⌥T` | 打开 Ghostty |
| `⌃⇧M` | 打开 Music |
| `⌥W` | 打开 WeChat |
| `⌥F` | 打开 Finder |

## 🖱️ 4. 鼠标窗口操作（Yabai）

| 手势 | 操作 |
| -------------- | --------- |
| `⌥` + 左键拖拽 | 移动窗口 |
| `⌥` + 右键拖拽 | 调整窗口大小 |
| 将窗口拖放到另一个平铺窗口上 | 交换两个窗口的位置 |

## 👻 5. Ghostty

### 🧩 分屏、标签页与配置

| 快捷键 / 入口 | 操作 |
| ----------------------------- | ------------------------------------- |
| `⌘D` | 在右侧新建分屏 |
| `⇧⌘D` | 在下方新建分屏 |
| `⌘⌥←` / `⌘⌥↓` / `⌘⌥↑` / `⌘⌥→` | 聚焦左 / 下 / 上 / 右侧分屏 |
| `⌘[` / `⌘]` | 切换到上一个 / 下一个分屏（按创建顺序） |
| `⌃⌘←` / `⌃⌘↓` / `⌃⌘↑` / `⌃⌘→` | 向相应方向调整当前分屏边界，每次 10 px |
| `⇧⌘Return` | 临时放大当前分屏；再次按下恢复布局 |
| `⌃⌘=` | 均分当前标签页中的分屏尺寸 |
| `⌘W` | 关闭当前 surface（通常即当前分屏；没有分屏时可能关闭标签页/窗口） |
| `⌘T` | 新建标签页 |
| `⇧⌘P` | 打开命令面板；可搜索分屏、关闭、缩放、均分等操作 |
| `⇧⌘,` | 重新加载 Ghostty 配置 |

---

## 📁 Structure

```text
~/dotfiles
├── .config
│   ├── fastfetch
│   ├── ghostty
│   ├── secrets
│   ├── sioyek
│   ├── skhd
│   ├── starship.toml
│   └── yabai
├── .gitconfig
├── .stow-local-ignore
├── .zshrc
├── install.sh
└── README.md
```

## 🔗 Managed With

* [GNU Stow](https://www.gnu.org/software/stow/)
* [Git](https://git-scm.com/)
