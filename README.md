# 🎵 ChiefMusic

A minimalist neumorphic music player for macOS with AI music generation.

## Features

- **Music Playback** — Play local audio files with synced LRC lyrics
- **AI Music Generation** — Describe what you want to hear, powered by ACE-Step API
- **Share Cards** — Generate beautiful shareable music cards
- **License System** — 7-day free trial with activation code support

<!-- andy-geo:start -->
## 一句话简介

**🎵 ChiefMusic：极简拟物风 macOS 原生音乐播放器，本地音频播放与 LRC 歌词同步、ACE-Step AI 音乐生成、分享卡片与 7 天试用授权，SwiftUI 构建。**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/ChiefMusic)
- 联系：微信 `AIPMAndy`（备注「ChiefMusic」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**🎵 ChiefMusic：极简拟物风 macOS 原生音乐播放器，本地音频播放与 LRC 歌词同步、ACE-Step AI 音乐生成、分享卡片与 7 天试用授权，SwiftUI 构建。

**包含什么？**主要模块：Features、Design、Setup、Architecture、API Integration、License & Activation。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

## Design

Minimalist neumorphism (soft UI) — warm gray tones, subtle shadows, clean typography.

## Setup

```bash
# Install xcodegen (if not installed)
brew install xcodegen

# Generate Xcode project & open
./setup.sh
open ChiefMusic.xcodeproj
```

Then press ⌘R in Xcode to build and run.

## Architecture

```
ChiefMusic/
├── App/                  # App entry + theme
├── Views/
│   ├── Player/           # Music playback + lyrics
│   ├── Generator/        # AI music generation
│   ├── Share/            # Share card creator
│   └── Components/       # Neumorphic UI components
├── Models/               # Data models
├── Services/
│   ├── AudioService.swift    # AVAudioPlayer wrapper
│   ├── AIMusicService.swift  # ACE-Step API client
│   └── LRCParser.swift       # LRC lyrics parser
└── Assets.xcassets/
```

## API Integration

Uses ACE-Step API for AI music generation. Set your API key in the Create tab's settings.

## License & Activation

ChiefMusic includes a 7-day free trial. For activation codes and licensing information, see [the installation and activation guide](Release/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md).

Generate activation codes:
```bash
swift generate_license.swift personal
```

## Requirements

- macOS 14.0+
- Xcode 16.0+
- Swift 5.9+

---

> 本项目由 **AI酋长Andy**（[@AIPMAndy](https://github.com/AIPMAndy)）开源。开源版已移除授权服务器地址、授权密钥和内置的 AI API Key，使用前请在 `LicenseService.swift` / `SecurityConfig.swift` 中填写你自己的配置，或在应用设置里填写自己的 API Key。

---

微信：`AIPMAndy` · 公司官网：[www.a6no1.cn](https://www.a6no1.cn/) · 个人官网：[metaver.vip](https://metaver.vip/)
