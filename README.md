# ReiTV

在《最终幻想 XIV》的 Dalamud 窗口内播放点播和直播视频。支持普通窗口、迷你窗口和亮暗主题。视频解码由独立的 ReiTV.Host 进程完成。

**Windows x64 · Dalamud API 15 · 公开预览版**

## 安装

1. 确保已安装 [Microsoft .NET 10 运行时（Windows x64）](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)。独立播放服务需要此运行时。
2. 在游戏中输入 `/xlsettings`，打开「实验性功能」，找到「自定义插件仓库」。
3. 粘贴下方地址，点击 **＋** 并保存。输入 `/xlplugins`，刷新列表，搜索 **ReiTV** 并安装。

```text
https://raw.githubusercontent.com/re1kira/ReiTV/main/pluginmaster.json
```

这是第三方插件仓库。仅在信任发布者时添加。已有同名开发插件时，先停用旧版，避免同时加载。

## 使用

- 输入 `/reitv` 打开或恢复窗口。输入 `/reitv stop` 关闭窗口并退出播放服务。
- 在「订阅」中输入本地路径或 HTTP(S) 地址。支持单仓 TVBox JSON、常见 CMS JSON/XML、M3U、Genre/TXT 和本地 MP4。可用「直接播放」打开 MP4 或 HLS，已导入订阅时该入口在「…」中。
- 导入后，在订阅页直接输入片名并按回车。可边搜索边选片，在选集页切换来源、线路和集数。选集后首帧等待上限为 20 秒，失败后可重试或返回。
- 首次使用建议用本地 MP4 验证播放。若服务无法启动，请检查 .NET 10 x64 运行时和安装目录中的 `host` 文件夹。下载和更新均需能访问 GitHub Raw 和 Releases。

## 内容与隐私

安装包不附带订阅、影片、账号或用户配置。普通来源由用户提供，成人分区和独立黄果入口默认关闭，仅限符合法定年龄的用户在本次会话中手动开启。仅使用受信任且有权观看的来源。

合集搜索会将关键词发送给各个已启用、支持搜索且未屏蔽的来源。启用成人内容后也可能查询黄果，可单独屏蔽。插件可跟随系统已配置的本机代理，能在设置里关闭。上次成功导入的普通订阅地址保存在本机，可能含有私人参数，请勿直接公开配置或未经处理的日志。

## 发布与反馈

- [版本与校验值](https://github.com/re1kira/ReiTV/releases) · [第三方许可与源码](THIRD-PARTY.md)
- [反馈问题](https://github.com/re1kira/ReiTV/issues) 时，请说明插件版本、Dalamud API 版本、操作步骤和报错。不要提交带签名的媒体地址、凭据或私人订阅。
- 这是二进制发布仓库。已进行离线布局、独立播放服务及解码测试。尚未完成游戏内安装、更新和长时间播放验证。

## 界面预览

以下为离线绘制的示例画面。

![亮色标准窗口](preview/light.png)

![暗色迷你窗口](preview/mini.png)
