# Orca 当前主题快照

导出时间：2026-11-28，Orca 1.4.281，Windows（AppsUseLightTheme = 1，即浅色模式）。

## 生效中的主题

| 位置 | 取值 |
| --- | --- |
| 跟随系统 | `theme = "system"`（如仅使用 Light，建议改为 `light`） |
| 应用（浅色） | `plugin:wurenrumian.night-owl-custom/night-owl-light` |
| 应用（深色） | Custom 插件已移除深色变体，请改选 Light |
| 终端（浅色） | `plugin:wurenrumian.night-owl-custom/night-owl-light` |
| 终端（深色） | Custom 插件已移除深色变体，请改选 Light |
| 图标主题 | `plugin:vincentferniot.catppuccin-icons/catppuccin-latte` |
| 侧边栏模式 / 底色 | `default` / `#18181b` |
| 界面字体 | Segoe UI |
| 编辑器字体 | Consolas, 'Courier New', monospace |
| 终端字体 | CaskaydiaCove NF, Microsoft YaHei UI（14px，400/700） |
| 终端浅色/深色分开 | 是（`terminalUseSeparateLightTheme = true`） |

Custom 插件现在只保留 Night Owl Light；系统切到深色时也请选择 Light，不再提供 Night Owl Dark。

## Night Owl Light 主要色值

| token | 值 |
| --- | --- |
| `--background` / `--editor-surface` | `#fbfbfb` |
| `--card` / `--popover` / `--sidebar` | `#f0f0f0` |
| `--foreground` / `--muted-foreground` | `#403f53` |
| `--primary` | `#2aa298` |
| `--accent` | `#d3e8f8` |
| `--border` / `--input` | `#d9d9d9` |

主题文件结构：`themes/*.json` 是应用主题（`base` + `tokens` + `tokenColors`），`terminal/*.json` 是终端配色。

## 本地 Custom 可读性调整

2026-11-28：仅调整浅色变体的界面文字与终端默认前景，代码高亮保持不变。Custom 插件已安装并生效，目前只保留 Light。

| token | 原值 | 新值 |
| --- | --- | --- |
| `--foreground` | `#403f53` | `#1d1e29` |
| `--primary-foreground` | `#2b2b2b` | `#101218` |
| `--muted-foreground` | `#403f53` | `#5f5e6d` |
| `--accent-foreground` | `#403f53` | `#1d1e29` |
| `--sidebar-foreground` | `#403f53` | `#292a38` |
| `--worktree-sidebar-foreground` | `#292a38`（继承） | `#000000` |
| `--sidebar-primary-foreground` | `#2b2b2b` | `#14151d` |
| 终端 `foreground` | `#403f53` | `#262733` |

## 这个目录是什么

`wurenrumian.night-owl-custom` 是基于 `stablyai.orca-night-owl-theme`（MIT）的 **Light-only 可编辑副本**。
上游：https://github.com/stablyai/orca-plugins/tree/main/plugins/night-owl-theme

它在本机是一个独立 git 仓库，并已作为 Orca 项目注册：

| 项 | 值 |
| --- | --- |
| 项目路径 | `D:\Project\orca-theme` |
| Orca repo id | `3de605ca-aa97-4bf0-ae96-b5802cd9a6e7` |
| kind | git（`main` 分支，已含首个提交） |
| 状态 | 已作为本地插件安装；当前仅保留 Night Owl Light |

副本里的 manifest 已按自己的命名改过（`publisher: wurenrumian`、`id: night-owl-custom`，
主题标题带 `(Custom)`），因为 `orca-night-owl-theme` 是官方保留 id，直接装会被拒。

想把改动装回 Orca 时：

```powershell
orca plugin validate D:\Project\orca-theme
orca plugin check D:\Project\orca-theme
orca plugin install D:\Project\orca-theme
orca plugin update wurenrumian.night-owl-custom   # 之后每次改完再推
```

装好后到 Settings → Appearance 把主题指到 `plugin:wurenrumian.night-owl-custom/night-owl-light`，
终端同理；深色变体已移除。不想要了运行 `orca plugin uninstall wurenrumian.night-owl-custom`。
