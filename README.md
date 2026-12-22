# scoop-bucket

Personal [Scoop](https://scoop.sh) bucket maintained by [@doubyoungle](https://github.com/doubyoungle).

[![Tests](https://github.com/doubyoungle/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/doubyoungle/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/doubyoungle/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/doubyoungle/scoop-bucket/actions/workflows/excavator.yml)

## Install this bucket

```pwsh
scoop bucket add doubyoungle https://github.com/doubyoungle/scoop-bucket
```

## Available manifests

| Manifest | Description |
| --- | --- |
| [argus_windedge](bucket/argus_windedge.json) | A modern task manager for Windows |
| [arke](bucket/arke.json) | A file explorer for Windows that never freezes |
| [cc-go](bucket/cc-go.json) | CC Desktop - Claude Code CLI desktop host (Electron + official Agent SDK, reuses ~/.claude) |
| [clipboardx](bucket/clipboardx.json) | Lightweight Windows clipboard history and file dialog jump tool that does not steal focus |
| [misterdownloadmanager](bucket/misterdownloadmanager.json) | Fast, resumable download manager with browser integration, video/torrent support, and an MCP server |
| [pi-agent-desktop](bucket/pi-agent-desktop.json) | Pi - A cross-platform AI coding agent, bringing the Claude Code experience to your desktop. No environment setup, no terminal commands. |
| [pi-desktop](bucket/pi-desktop.json) | Local-first AI coding agent desktop client |
| [workbuddy-cn](bucket/workbuddy-cn.json) | 腾讯云推出的 AI Agent 办公助手，可自主规划并交付多模态复杂任务结果 |

```pwsh
scoop install doubyoungle/argus_windedge
scoop install doubyoungle/arke
scoop install doubyoungle/cc-go
scoop install doubyoungle/clipboardx
scoop install doubyoungle/misterdownloadmanager
scoop install doubyoungle/pi-agent-desktop
scoop install doubyoungle/pi-desktop
scoop install doubyoungle/workbuddy-cn
```

## Automation

- The **Excavator** workflow runs every 4 hours and automatically updates manifests to the latest upstream versions (`checkver` + `autoupdate`).
- The **CI** workflow runs Scoop's manifest tests on every push and pull request.

To make new manifests, copy `bucket/app-name.json.template` to `bucket/<app-name>.json` and follow the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md) and the [App Manifests wiki](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests).
