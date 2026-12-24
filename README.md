# Rime Squirrel Themes · 鼠须管输入法皮肤

[![Platform](https://img.shields.io/badge/Platform-macOS-000000?logo=apple&logoColor=white)](https://rime.im/)
[![Rime](https://img.shields.io/badge/Rime-Squirrel%20(%E9%BC%A0%E9%A1%BB%E7%AE%A1)-4A90E2)](https://github.com/rime/squirrel)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

面向 **macOS 平台 [Rime 鼠须管（Squirrel）](https://rime.im/)** 精心调校的输入法外观皮肤合集。每一套皮肤均提供 **亮色 / 暗色** 双版本，支持随 macOS 系统外观自动切换。

## ✨ 特性

- **亮暗自动适配**：完整配置 `color_scheme` 与 `color_scheme_dark`，跟随 macOS 深浅色模式无缝切换。
- **清爽横排体验**：采用横排线性候选栏（`candidate_list_layout: linear`）与内嵌编码（`inline_preedit: true`），减少视线跳跃。
- **非破坏性补丁**：采用 Rime 官方推荐的路径补丁语法（`style/...` 与 `preset_color_schemes/...`），不会覆盖 `squirrel.yaml` 中内置的其他皮肤与 `app_options` 应用默认中英文配置。
- **灵活选用**：既提供包含全部主题的根目录合集版 [`squirrel.custom.yaml`](./squirrel.custom.yaml)，也在 [`themes/`](./themes) 下保留按主题拆分的独立配置。

---

## 🎨 皮肤列表与效果预览

| 皮肤名称 | 亮色方案 ID | 暗色方案 ID | 风格特点 | 独立配置文件 |
| :--- | :--- | :--- | :--- | :--- |
| **仿搜狗默认样式** | `sogou_light` | `sogou_dark` | 半透明毛玻璃、大圆角、经典搜狗橙高亮、Display P3 广色域 | [`themes/sogou/squirrel.custom.yaml`](./themes/sogou/squirrel.custom.yaml) |
| **仿 macOS 原生样式** | `macos_native_light` | `macos_native_dark` | 纯色背景、紧凑微圆角、经典 macOS 蓝高亮、PingFang SC 字体 | [`themes/macos-native/squirrel.custom.yaml`](./themes/macos-native/squirrel.custom.yaml) |

### 1. 仿搜狗默认样式（Sogou Style）

大圆角半透明毛玻璃背景搭配经典的搜狗橙色高亮条，观感柔和现代。

- **亮色模式（`sogou_light`）**

  ![仿搜狗默认样式 - 亮色](./assets/images/sogou-light.png)

- **暗色模式（`sogou_dark`）**

  ![仿搜狗默认样式 - 暗色](./assets/images/sogou-dark.png)

### 2. 仿 macOS 原生样式（macOS Native Style）

还原 macOS 原生中文输入法的简洁克制风格，纯色高对比度背景配合系统蓝色高亮。

- **亮色模式（`macos_native_light`）**

  ![仿 macOS 原生样式 - 亮色](./assets/images/macos-native-light.png)

- **暗色模式（`macos_native_dark`）**

  ![仿 macOS 原生样式 - 暗色](./assets/images/macos-native-dark.png)

---

## 📁 目录结构

```text
.
├── squirrel.custom.yaml                   # 合集版配置（包含全部主题，适合一键切换）
├── themes/
│   ├── sogou/
│   │   └── squirrel.custom.yaml           # 仿搜狗默认样式（独立配置）
│   └── macos-native/
│       └── squirrel.custom.yaml           # 仿 macOS 原生样式（独立配置）
├── assets/
│   └── images/                            # 各皮肤亮/暗色预览图
├── LICENSE
└── README.md
```

---

## 🚀 安装与使用

### 前置要求

- 操作系统：macOS
- 输入法前端：已安装 [Rime 鼠须管（Squirrel）](https://github.com/rime/squirrel)（建议 `0.15+` 或 `1.0+` 版本）

### 方式一：使用合集版配置（推荐，方便随时切换皮肤）

1. **备份原有配置**（如果 `~/Library/Rime/squirrel.custom.yaml` 已存在）：
   ```bash
   cp ~/Library/Rime/squirrel.custom.yaml ~/Library/Rime/squirrel.custom.yaml.bak
   ```
2. **复制合集配置文件到鼠须管用户目录**：
   ```bash
   git clone https://github.com/Noah-Wei/rime-squirrel-themes.git
   cp rime-squirrel-themes/squirrel.custom.yaml ~/Library/Rime/squirrel.custom.yaml
   ```
   > 也可以直接下载 [`squirrel.custom.yaml`](./squirrel.custom.yaml)，在状态栏点击鼠须管图标 → 选择 **「用户设定…」** 打开 `~/Library/Rime/` 文件夹并拖入。
3. **切换皮肤**：打开 `~/Library/Rime/squirrel.custom.yaml`，修改顶部的 `style/color_scheme` 与 `style/color_scheme_dark` 为对应方案 ID（默认启用 `sogou_light` / `sogou_dark`）。
4. **重新部署**：点击菜单栏鼠须管图标 → **「重新部署」**（默认快捷键 `` Control + Option + ` ``），或在终端执行：
   ```bash
   "/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
   ```

### 方式二：仅安装单套皮肤

如果只需要其中某一套皮肤，直接将对应独立配置文件复制到 `~/Library/Rime/squirrel.custom.yaml` 并重新部署即可：

```bash
# 仅使用仿搜狗默认样式
cp rime-squirrel-themes/themes/sogou/squirrel.custom.yaml ~/Library/Rime/squirrel.custom.yaml

# 或仅使用仿 macOS 原生样式
cp rime-squirrel-themes/themes/macos-native/squirrel.custom.yaml ~/Library/Rime/squirrel.custom.yaml
```

### 方式三：合并到已有的 `squirrel.custom.yaml`

如果你已经在 `~/Library/Rime/squirrel.custom.yaml` 中写了自己的配置（例如自定义 `app_options`、`show_notifications_when` 等），请**不要直接覆盖文件**，而是将所需方案复制合并到已有的 `patch:` 节点下方：

```yaml
patch:
  # 保留你原有的其他自定义项（例如 app_options/...）

  # 指定亮暗色皮肤
  style/color_scheme: sogou_light
  style/color_scheme_dark: sogou_dark

  # 粘贴对应皮肤的 preset_color_schemes/<scheme_id> 区块
  preset_color_schemes/sogou_light:
    ...
  preset_color_schemes/sogou_dark:
    ...
```

> ⚠️ **注意**：同一个 `squirrel.custom.yaml` 文件中**只能有一个 `patch:` 根节点**，请务必保持 2 空格缩进。

---

## 🛠️ 自定义与微调

- **修改字体与字号**：调整配色区块下的 `font_face`、`font_point`、`label_font_point` 即可。
- **修改颜色（重要）**：Rime / 鼠须管使用的十六进制颜色格式为 **BGR**（`0xBBGGRR`）或 **ABGR**（`0xAABBGGRR`），而非网页常见的 RGB 顺序。
  - 例如：`#FF7A00`（橙色）在 Rime 中需要写为 `0x007AFF`（带不透明度 `FF` 时为 `0xFF007AFF`）。
  - 例如：`#005AD7`（蓝色）在 Rime 中需要写为 `0xD75A00`。
- **延伸参考文档与工具**：
  - [鼠鬚管介面配置指南（LEOYoon-Tsaw）](https://github.com/LEOYoon-Tsaw/Rime_collections/blob/master/%E9%BC%A0%E9%AC%9A%E7%AE%A1%E4%BB%8B%E9%9D%A2%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97.md)
  - [Squirrel 官方默认配置参考（`data/squirrel.yaml`）](https://github.com/rime/squirrel/blob/master/data/squirrel.yaml)
  - [Squirrel-Designer 图形化皮肤设计器](https://github.com/LEOYoon-Tsaw/Squirrel-Designer)

---

## ❓ 常见问题

<details>
<summary><strong>Q1：替换配置并重新部署后，皮肤没有生效？</strong></summary>

请按以下顺序排查：
1. 确认文件名为 `squirrel.custom.yaml` 且位于 `~/Library/Rime/` 目录下（而不是 `build/` 子目录）。
2. 检查 YAML 缩进是否使用了空格（不要使用 Tab），且没有重复写多个 `patch:`。
3. 如果你使用的是 `0.15` 之前的旧版鼠须管，请升级至最新版本（旧版不支持 `candidate_list_layout`、`translucency` 或 `color_scheme_dark`）。
4. 可在终端查看 `$TMPDIR/rime.squirrel/` 下的部署日志定位语法报错。

</details>

<details>
<summary><strong>Q2：Windows（小狼毫 Weasel）或其他平台的 Rime 可以使用吗？</strong></summary>

本仓库皮肤专门针对 **macOS 鼠须管（Squirrel）** 调优，使用了 macOS 专属特性（如 `PingFang SC`、`translucency`、`display_p3`、`color_scheme_dark`）。Windows 小狼毫（`weasel.custom.yaml`）的样式参数结构与鼠须管存在差异，无法直接照搬使用，但你可以参考其中的色值（同为 BGR / ABGR 格式）进行移植。

</details>

---

## 🤝 贡献与反馈

欢迎提交 Issue 反馈显示问题、提出配色优化建议，或通过 Pull Request 贡献新的鼠须管皮肤方案（提交新皮肤时建议附带亮色与暗色效果图）。

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
