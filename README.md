# ReiTV

在《最终幻想 XIV》的 Dalamud 窗口内播放点播和直播视频。支持普通窗口、迷你窗口和亮暗主题。视频解码由独立的 ReiTV.Host 进程完成。

**0.1.10 · Windows x64 · Dalamud API 15 · 公开预览版**

## 安装

1. 确保已安装 [Microsoft .NET 10 运行时（Windows x64）](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)。独立播放服务需要此运行时。
2. 在游戏中输入 `/xlsettings`，打开「实验性功能」，找到「自定义插件仓库」。
3. 粘贴下方地址，点击 **＋** 并保存。输入 `/xlplugins`，刷新列表，搜索 **ReiTV** 并安装。

```text
https://raw.githubusercontent.com/re1kira/ReiTV/main/pluginmaster.json
```

这是第三方插件仓库。仅在信任发布者时添加。已有同名开发插件时，先停用旧版，避免同时加载。


## 发布与反馈

- [版本与校验值](https://github.com/re1kira/ReiTV/releases) · [第三方许可与源码](THIRD-PARTY.md)
- [反馈问题](https://github.com/re1kira/ReiTV/issues) 时，请说明插件版本、Dalamud API 版本、操作步骤和报错。不要提交带签名的媒体地址、凭据或私人订阅。
