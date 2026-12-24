# AnyogrivatyThene

Analyzed SKILL.md:L1-391

这个主题是一个独立的插件文件夹，直接把整个目录打包发给别人就行：

**插件目录：**
`C:\Users\Administrator\.gemini\config\plugins\pastel-pixel`

里面包含完整的配置文件和 4 张壁纸（无外部依赖，开箱即用）：

```text
pastel-pixel/
├── plugin.json
├── themes/
│   ├── pastel-pixel-dark.json
│   └── pastel-pixel-light.json
└── assets/
    ├── home-dark.svg
    ├── chat-dark.svg
    ├── home-light.svg
    └── chat-light.svg
```

### 分享方式

1. **打包发送**：把 `pastel-pixel` 整个文件夹压缩成 `pastel-pixel.zip`，发给对方。
2. **上传 GitHub（推荐长期维护）**：建一个仓库把上述文件放进去，后面更新配色或壁纸也方便。

### 对方如何安装

解压后把 `pastel-pixel` 文件夹放到对应目录：

- **Windows**：`%USERPROFILE%\.gemini\config\plugins\pastel-pixel`
- **macOS / Linux**：`~/.gemini/config/plugins/pastel-pixel`

放好后插件会自动加载（如果界面缓存没立刻刷出，重启一下应用），对方在 **Settings > Appearance > Preset** 里选择 **Pastel Pixel** 即可启用。

需要我帮你直接打成一个 `pastel-pixel.zip` 压缩包，或者加一份 `README.md` 吗？
