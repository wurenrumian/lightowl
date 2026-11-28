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

已作为本地插件安装到 Orca：

| 项 | 值 |
| --- | --- |
| plugin key | `wurenrumian.night-owl-custom` |
| 主题名 | Night Owl (Custom)、Night Owl Light (Custom) |
| 来源 | local-path `D:\Project\orca-theme` |

原始 id `orca-night-owl-theme` 是官方保留名，装不了，所以改成 `night-owl-custom`。

改完自检并应用到 Orca：

```powershell
orca plugin validate D:\Project\orca-theme
orca plugin check D:\Project\orca-theme
orca plugin update wurenrumian.night-owl-custom   # 把改动推回 Orca
```

然后在 Settings → Appearance 里把主题指到 `plugin:wurenrumian.night-owl-custom/night-owl-light`（或深色的 `/night-owl`），终端同理。
