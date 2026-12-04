# Setup Env

- [1. macOS](#1-macos)
- [2. Debian](#2-debian)
- [3. Container](#3-container)

## 1. macOS

```bash
curl -fsSL https://raw.githubusercontent.com/acathe/setup-env/master/main.sh \
    | bash -s -- [--setup macos] [--flag]
```

| main args       | script args                       |
| --------------- | --------------------------------- |
| `--command-ssh` | `--command-ssh-host <v>`          |
|                 | `--command-ssh-hostname <v>`      |
|                 | `--command-ssh-user <v>`          |
|                 | `--command-ssh-identity-file <v>` |
|                 | `--command-ssh-comment <v>`       |
|                 | `--command-ssh-no-copy-key`       |
| `--app-chatgpt` |                                   |
| `--app-ghostty` |                                   |
| `--app-vscode`  |                                   |

## 2. Debian

```bash
curl -fsSL https://raw.githubusercontent.com/acathe/setup-env/master/main.sh \
    | bash -s -- --setup debian [--flag]
```

| main args              | script args                |
| ---------------------- | -------------------------- |
| `--command-modern-cli` |                            |
| `--command-ssh`        |                            |
| `--code-bash`          |                            |
| `--code-go`            |                            |
| `--code-markdown`      |                            |
| `--code-protobuf`      |                            |
| `--code-python`        |                            |
| `--code-rust`          |                            |
| `--app-claude`         |                            |
| `--app-docker`         |                            |
| `--app-ghostty`        |                            |
| `--app-git`            | `--app-git-user-name <v>`  |
|                        | `--app-git-user-email <v>` |
| `--app-tmux`           |                            |
| `--app-vscode`         |                            |
| `--app-yazi`           |                            |

```bash
xargs -L1 code --install-extension < debian/vscode/extensions.txt
code --uninstall-extension ms-python.vscode-pylance
```

## 3. Container

```bash
curl -fsSL https://raw.githubusercontent.com/acathe/setup-env/master/main.sh \
    | bash -s -- --setup container [--flag]
```

| main args        | script args |
| ---------------- | ----------- |
| `--image magpie` |             |
