# Mist White 素白微岚 · Orca 主题

一个只做一件事的 Orca 插件：提供 **素白微岚 · 浅色** 与 **素白微岚 · 深色** 两套界面主题，以及各自配套的终端 ANSI 调色板。

配色取自 [Texzi Origami Glass](https://github.com/AiurArtanis/texzi-origami-orca)（MIT，作者 AiurArtanis）的同一套调色板，单独摘出来自行维护：不带面板、不带状态栏入口、不带图标主题，也不跟随上游更新。

## 安装

- **从仓库安装**：Orca → 设置 → 插件 → 从 Git URL 安装，填 `https://github.com/wurenrumian/mist-white-theme`
- **本地安装**：同一入口选本地文件夹，指向本仓库根目录

## 使用

设置 → 界面 → 浅色主题 / 深色主题 → 选「素白微岚 · 浅色」或「素白微岚 · 深色」。终端配色在同页或终端设置里选同名的终端主题。

## 目录

```
orca-plugin.json               插件清单（manifestVersion 2，execution: data）
themes/mist-white-light.json   浅色界面主题：79 个界面 token + 30 条语法规则
themes/mist-white-dark.json    深色界面主题：79 个界面 token + 30 条语法规则
terminal/mist-white-light.json 浅色终端 ANSI 16 色 + 光标 / 选区
terminal/mist-white-dark.json  深色终端 ANSI 16 色 + 光标 / 选区
```

改颜色直接改这四个 JSON（界面主题约 10.5 KiB，终端约 0.7 KiB），重载插件或在设置里重新选一次主题即可看到效果。文件上限：单个主题 JSON 不得超过 16 KiB。

## 许可

MITNC-1.0 (MIT + NO CLAUDE)。原始配色版权归 AiurArtanis (Texzi)，见 `LICENSE`。
