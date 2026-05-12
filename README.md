<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <img alt="LOGO" src="https://cdn.jsdelivr.net/gh/MaaAssistantArknights/design@main/logo/maa-logo_512x512.png" width="256" height="256" />
</p>

<div align="center">

# MaaPracticeBoilerplate · MXU Edition

</div>

本仓库 fork 自 [MaaXYZ/MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate)，
**唯一差别是默认 GUI 客户端从 [MFAAvalonia](https://github.com/SweetSmellFox/MFAAvalonia) 换为 [MXU](https://github.com/MistEO/MXU)**
（基于 Tauri + React 的 PI V2 通用 GUI 客户端）。

适合：希望产出物以 MXU 为前端、给玩家解压双击 `mxu.exe` 直接玩的 MaaFramework 项目作者。

> **MaaFramework** 是基于图像识别技术、运用 [MAA](https://github.com/MaaAssistantArknights/MaaAssistantArknights) 开发经验去芜存菁、完全重写的新一代自动化黑盒测试框架。
> 低代码的同时仍拥有高扩展性，旨在打造一款丰富、领先、且实用的开源库，助力开发者轻松编写出更好的黑盒测试程序，并推广普及。

## 即刻开始

请阅读[如何开发](./docs/zh_cn/develop/how_to_develop.md)。

**MXU 相关注意事项**：
- MXU 要求 `interface.json` 遵循 **PI V2 ≥ v2.5.0** 协议
- 打包产物布局：`mxu.exe + maafw/* + interface.json + resource/ + agent/`
- MXU 本身采用 AGPL-3.0；本模板与你的 `interface.json` / `resource/` / `agent/` 不受 AGPL 约束（详见 [MXU 协议说明](https://github.com/MistEO/MXU#-license)）
- 若需切回 MFAAvalonia 版，使用上游 [MaaXYZ/MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate)

## 生态共建

MAA 正计划建设为一类项目，而非舟的单一软件。

若您的项目依赖于 MaaFramework，我们欢迎您将它命名为 MaaXXX, MXA, MAX 等等。当然，这是许可而不是限制，您也可以自由选择其他与 MAA 无关的名字，完全取决于您自己的想法！

同时，我们也非常欢迎您提出 PR，在 [社区项目列表](https://github.com/MaaXYZ/MaaFramework#%E7%A4%BE%E5%8C%BA%E9%A1%B9%E7%9B%AE) 中添加上您的项目！

## 常见问题

请阅读[常见问题](./docs/zh_cn/develop/faq.md)

## 鸣谢

本项目由 **[MaaFramework](https://github.com/MaaXYZ/MaaFramework)** 强力驱动！

感谢以下开发者对本项目作出的贡献（下面链接改成你自己的项目地址）:

[![Contributors](https://contrib.rocks/image?repo=MaaXYZ/MaaFramework&max=1000)](https://github.com/MaaXYZ/MaaFramework/graphs/contributors)
