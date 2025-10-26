# 🚀 SSH Manager - Releases

A beautiful terminal UI (TUI) for managing SSH connections, written in Rust.

![License](https://img.shields.io/badge/license-Proprietary-red)
![Platform](https://img.shields.io/badge/platform-macOS-blue)
![Latest](https://img.shields.io/github/v/release/crmzx8/ssh-manager-releases)

> **Note:** This is the public releases repository. The source code is proprietary and not publicly available.

---

## ✨ Features

- 🔍 **Interactive Search** - Press F to search connections in real-time
- 🔐 **Secure Password Storage** - AES-256-GCM encryption for passwords
- 📁 **Group Organization** - Organize connections by sections/folders
- 🎨 **Multiple Themes** - Choose from 4 color themes (Matrix Green, Megaman Pink, Cyan, and Red)
- ⚡ **Fast Navigation** - Vim-style keybindings (j/k) for quick navigation
- 📝 **SSH Config Integration** - Manages your ~/.ssh/config file
- 🌟 **Cyberpunk UI** - Animated splash screen with lightning effects

---

## 📦 Installation

### Download Latest Release

Go to the [**Releases page**](https://github.com/crmzx8/ssh-manager-releases/releases/latest) and download the `ssh-manager` binary for your platform.

### Option 1: Install to /usr/local/bin (System-wide - Recommended)

```bash
# Download the binary from releases page, then:
chmod +x ssh-manager
sudo mv ssh-manager /usr/local/bin/

# Verify installation
ssh-manager
```

### Option 2: Install to ~/.local/bin (User-only)

```bash
# Create ~/.local/bin if it doesn't exist
mkdir -p ~/.local/bin

# Download the binary from releases page
# Move it to ~/.local/bin
chmod +x ssh-manager
mv ssh-manager ~/.local/bin/

# Add to PATH if not already there (add to ~/.bashrc or ~/.zshrc)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc  # or ~/.bashrc
source ~/.zshrc  # or source ~/.bashrc

# Verify installation
ssh-manager
```

### Option 3: Run from current directory

```bash
# Download the binary from releases page, then:
chmod +x ssh-manager

# Run it
./ssh-manager
```

---

## ⌨️ Keybindings

| Key | Action |
|-----|--------|
| **F** | Search mode |
| **Enter / L** | Connect to selected host |
| **A** | Add new connection |
| **E** | Edit connection |
| **D** | Delete connection |
| **Tab / Shift+Tab** | Switch sections |
| **↑↓ / jk** | Navigate |
| **Q / W** | Change theme |
| **Esc** | Quit / Cancel |

---

## 🎨 Themes

Toggle between themes with `Q` and `W`:

- **Matrix Green** - Classic terminal green
- **Megaman Pink** - Cyberpunk magenta
- **Megaman Cyan** - Electric cyan
- **Megaman Red** - Hot red

Your theme choice is saved automatically.

---

## 🚀 Quick Start

1. Download the latest binary from [Releases](https://github.com/crmzx8/ssh-manager-releases/releases)
2. Make it executable: `chmod +x ssh-manager`
3. Run it: `./ssh-manager`
4. Press `A` to add your first SSH connection
5. Use arrow keys or `j/k` to navigate
6. Press `Enter` to connect!

---

## 📋 Requirements

- **macOS** (current releases are for macOS only)
- **SSH client** (usually pre-installed on macOS)
- **sshpass** (optional, for password authentication)
  ```bash
  brew install sshpass
  ```

---

## 🔧 Configuration

All connections are stored in `~/.ssh/config`. The tool manages this file automatically, but you can also edit it manually.

Example configuration:
```ssh-config
# SSH Config managed by ssh-manager
# Theme: Magenta

Host production
    HostName 192.168.1.100
    User root
    Port 22
    IdentityFile ~/.ssh/production_key
```

Encrypted passwords are stored securely in `~/.ssh/ssh-manager-passwords.json`.

---

## 🐛 Bug Reports & Feature Requests

Found a bug or have a feature idea?

[**Open an issue**](https://github.com/crmzx8/ssh-manager-releases/issues/new) and I'll take a look!

---

## 📄 License

**Proprietary Software - All Rights Reserved**

Copyright (c) 2025 Chester Ramirez Martinez (CRM)

This is closed-source, proprietary software. The compiled binaries are provided for personal, non-commercial use only.

**You may:**
- ✅ Download and use the binary for personal purposes
- ✅ Report bugs and request features

**You may NOT:**
- ❌ Reverse engineer, decompile, or disassemble the binary
- ❌ Use this software for commercial purposes
- ❌ Redistribute or resell this software

For licensing inquiries, please open an issue.

---

## 🙏 Acknowledgments

Built with:
- **Rust** 🦀 - Systems programming language
- **ratatui** - Terminal UI framework
- **crossterm** - Terminal manipulation
- **ring** - Cryptographic operations

---

**Made with ❤️ by Chester Ramirez Martinez**

⭐ Star this repo if you find it useful!
