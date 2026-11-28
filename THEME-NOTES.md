# Orca 当前主题快照

导出时间：2026-11-28，Orca 1.4.281，Windows（AppsUseLightTheme = 1，即浅色模式）。

## 生效中的主题

| 位置 | 取值 |
| --- | --- |
| 跟随系统 | `theme = "system"` |
| 应用（浅色） | `plugin:stablyai.orca-night-owl-theme/night-owl-light` |
| 应用（深色） | `plugin:cd3vane.jetbrains-themes/islands-dark` |
| 终端（浅色） | `plugin:stablyai.orca-night-owl-theme/night-owl-light` |
| 终端（深色） | `plugin:cd3vane.jetbrains-themes/islands-dark` |
| 图标主题 | `plugin:vincentferniot.catppuccin-icons/catppuccin-latte` |
| 侧边栏模式 / 底色 | `default` / `#18181b` |
| 界面字体 | Segoe UI |
| 编辑器字体 | Consolas, 'Courier New', monospace |
| 终端字体 | CaskaydiaCove NF, Microsoft YaHei UI（14px，400/700） |
| 终端浅色/深色分开 | 是（`terminalUseSeparateLightTheme = true`） |

因为系统是浅色，**此刻看到的是 Night Owl Light**；切到深色会变成 JetBrains Islands Dark。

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

## 这个目录是什么

`stablyai.orca-night-owl-theme` 插件（v1.0.0，MIT）的**可编辑副本**，从
`%APPDATA%\orca\plugins\stablyai.orca-night-owl-theme\<hash>` 复制而来。
上游：https://github.com/stablyai/orca-plugins/tree/main/plugins/night-owl-theme

它在本机是一个独立 git 仓库，并已作为 Orca 项目注册：

| 项 | 值 |
| --- | --- |
| 项目路径 | `D:\Project\orca-theme` |
| Orca repo id | `3de605ca-aa97-4bf0-ae96-b5802cd9a6e7` |
| kind | git（`main` 分支，已含首个提交） |
| 状态 | 只是项目，**没有**作为插件安装，Orca 当前主题仍是官方 Night Owl |

副本里的 manifest 已按自己的命名改过（`publisher: wurenrumian`、`id: night-owl-custom`，
主题标题带 `(Custom)`），因为 `orca-night-owl-theme` 是官方保留 id，直接装会被拒。

想把改动装回 Orca 时：

```powershell
orca plugin validate D:\Project\orca-theme
orca plugin check D:\Project\orca-theme
orca plugin install D:\Project\orca-theme
orca plugin update wurenrumian.night-owl-custom   # 之后每次改完再推
```

装好后到 Settings → Appearance 把主题指到 `plugin:wurenrumian.night-owl-custom/night-owl-light`
（深色是 `/night-owl`），终端同理；不想要了 `orca plugin uninstall wurenrumian.night-owl-custom`。
