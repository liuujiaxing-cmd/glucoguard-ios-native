# GlucoGuard · 糖卫士

SwiftUI 血糖记录应用的**源码与设计样例**。可以从一次读数的录入、保存和图表展示开始阅读。

Source and design reference for an iOS glucose journal. This snapshot has no Xcode project, workspace or Swift package. The hosted AI integration is disabled.

[录入界面](SugarGuard/SmartLogView.swift) · [趋势图](SugarGuard/GlucoseTrendChart.swift) · [设计截图](DesignAndPattern/GlucoguardScreenShot) · [版本记录](InformationAndVersion/VERSION_HISTORY.md)

## 从哪里开始

| 想了解的功能 | 源码 | 实现边界 |
| --- | --- | --- |
| 拍照和语音录入 | [OCRService](SugarGuard/Services/OCRService.swift) · [VoiceManager](SugarGuard/Services/VoiceManager.swift) | OCR 从识别文本中筛选候选值，使用者需要核对读数。 |
| 本地记录和用药计划 | [DataManager](SugarGuard/Models/DataManager.swift) | 使用 UserDefaults 保存编码后的数据。 |
| 历史记录和图表 | [历史页](SugarGuard/HistoryView.swift) · [图表详情](SugarGuard/HistoryChartsDetailView.swift) | 适合研究 SwiftUI 的数据展示与交互。 |
| CSV 与云端同步 | [CloudKit 扩展](SugarGuard/Models/DataManager+CloudKit.swift) | 同步示例只尝试保存一条记录，不能据此恢复整份数据。 |
| AI 请求 | [AIService](SugarGuard/Services/AIService.swift) | 默认没有密钥，请求会在联网前返回认证错误。 |

## 查看源码

```sh
git clone https://github.com/liuujiaxing-cmd/glucoguard-ios-native.git
cd glucoguard-ios-native
```

当前快照缺少 Xcode 工程。要在设备上实验，需要另建 iOS target，添加源码和资源，配置签名、权限用途说明和使用到的系统能力。目录中的申报、运营和设计文档描述历史版本，不能作为当前构建和服务可用性的证明。

在安装了 Swift 工具链的 macOS 上，可从仓库根目录检查语法。

```sh
swiftc -frontend -parse SugarGuard/*.swift SugarGuard/*/*.swift
```

此命令只解析 Swift 文件。类型检查、签名、真机构建和临床验证均不在此检查范围内。

## 数据与使用范围

请用虚构记录演示。请勿把服务密钥写入客户端或提交到仓库。若重新接入外部模型，应先审查传输字段、用户同意和服务端凭据管理。请勿在公开 Issue 上传真实健康记录、账号或截图中的个人信息。

本项目用于学习与界面研究，不提供诊疗建议。[反馈代码问题](https://github.com/liuujiaxing-cmd/glucoguard-ios-native/issues)
