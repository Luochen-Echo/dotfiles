# 📦 My Dotfiles (Minimalist Edition)

这是我的数字生存包。包含了我在 macOS 上赖以生存的所有软件清单和终端配置，旨在实现“新机分钟级复原”。

## 项目结构
```
.
├── Brewfile          # 软件清单
├── zshrc             # 终端配置 (即你的 zhsrc)
├── starship.toml     # Starship 的配置文件 (如果有)
├── README.md         # 迁移说明书
└── install.sh        # (进阶) 一键安装脚本
```
## 🚀 快速迁移指南

在拿到新 Mac 后，按照以下步骤操作：

### 1. 安装 Homebrew
```bash
/bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
