# RTK AI
https://github.com/rtk-ai/rtk

## Releases
https://github.com/rtk-ai/rtk/releases

## Current Version
https://github.com/rtk-ai/rtk/releases/tag/v1.2.0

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
