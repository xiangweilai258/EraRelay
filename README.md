# EraRelay

在手机、平板和 Windows 上玩 eraTW（画蛇添足版）。

**[下载 v0.6.2 最终纪念版](https://github.com/xiangweilai258/EraRelay/releases/tag/v0.6.2)** · [使用说明](docs/02-使用说明.md) · [这一版改了什么](docs/05-v0.6.2版本说明.md) · [历次更新](docs/04-版本更新记录.md)

EraRelay 从一个很简单的愿望开始，希望在手机上也能舒服地玩一局 eraTW。它基于 [LaoBro/era-core](https://github.com/LaoBro/era-core)，围绕横屏阅读、触屏操作、立绘和蛇版脚本做了适配。**项目在 v0.6.2 收官。** 公开版本和技术资料留在这里，供大家使用和研究。

## 第一次打开

1. **请自备游戏，先备份存档。** 安装包内只有运行工具。请选择可信来源，把游戏完整解压，保留原有插件和资源。
2. **Android** 下载 arm64 的 APK。**Windows** 下载 x64 的 ZIP，完整解压到新目录，运行 `EraCore.Maui.exe`。
3. **选游戏文件夹的上一级。** 如果目录如下，就选 `emuera`。应用会把里面的游戏列出来。

   ```text
   emuera/                 ← 在这里扫描
   └─ eraTW/
      ├─ ERB/
      ├─ CSV/
      └─ 其他游戏文件
   ```

4. Android 玩蛇版，请在首页右上角 **⋮ → 更改目录** 使用直读，按提示允许「所有文件访问」，进入上面的父目录，点「扫描此目录」。系统选择器适合部分其他游戏，无法加载蛇版需要的 DLL 和文件数据库。
5. 点列表中的游戏。进入游戏后可直接点画面里的选项。阅读历史后先滑回底部再点画面，需要键入文字时点右上角键盘。

## 这一版

- 减少长记录滚动时重复创建画面元素的情况，改进跨行大图显示、触屏状态和旧版 WebView 的图片加载。
- 调整 Windows 读图方式和 Android 目录查询，改善文件名大小写与部分等价字符的识别。
- 修复加载脚本时相互调用带来的递归问题，改进错误行号、目录选择和排障提示。

本版不支持音乐播放和游戏内 Bad Apple 动画。快速施法、输入宏和部分图形像素指令仍不完整。其他 era 游戏的兼容性请以实际运行情况为准。

**验证范围**见[版本说明](docs/05-v0.6.2版本说明.md)。本版没有完成 Android 真机验证和完整蛇版流程。遇到问题可先查看应用内的疑难解答，也可以在 [Issues](https://github.com/xiangweilai258/EraRelay/issues) 留下复现步骤供查阅。项目已结束开发，不承诺后续修复。请勿公开账号信息、存档、完整游戏、密钥或未脱敏的日志。

## 来源与致谢

EraRelay 基于 [LaoBro/era-core](https://github.com/LaoBro/era-core) 开发，源自 Emuera 的开源传承。我们做的是移植、兼容适配与游玩体验改进，感谢上游作者及社区的工作。

本项目不包含、不分发游戏内容。游戏版权归各自作者所有。

[授权与致谢](https://github.com/xiangweilai258/EraRelay/blob/main/LICENSE-NOTICE.md) · [技术与构建文档](https://github.com/xiangweilai258/EraRelay/tree/main/docs)

## 特别致谢

特别感谢我的姐姐 Crystal。她未必理解 ERA 游戏意味着什么，也从未问过 WebView 到底渲染了什么，但她始终相信我在做的这件事有意义。开源在上一代人眼中或许是“赚钱”的反面；而在她眼里，那不过是我需要支持时，她恰好站在我身边的理由。若你在某个深夜享受着新引擎驱动的 eraTW，请记得，这引擎背后，还有一位姐姐无私的信任。

Thanks to my sister, for always being there.
