# RTK AI

> **Note:** if you use the GSK, do not follow this manual installation. The GSK automates it: run `gsk rtk_install` (Windows, Linux and WSL), and the GSK keeps the version up to date (`gsk rtk_update`). This repository is meant only for those who do not have the GSK.

https://github.com/rtk-ai/rtk

## Releases
https://github.com/rtk-ai/rtk/releases

## Current Version
https://github.com/rtk-ai/rtk/releases/tag/v1.3.0

## Install

### Windows
- Add the current directory to the Windows PATH.

### Linux/WSL
```bash
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
```

> Installs to ~/.local/bin. Add to PATH if needed:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc  # or ~/.zshrc
```

### Both
```bash
rtk init -g

rtk --version

rtk init --show
```
