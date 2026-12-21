# Serein Chat

> 一个 **684 KB** 的 Android DeepSeek 客户端：三种协议接入、零第三方依赖、对话数据只留在本机。

[下载最新版](https://github.com/Treetore/serein-chat/releases) · [项目源码](https://github.com/Treetore/serein-chat) · [问题反馈](https://github.com/Treetore/serein-chat/issues) · [加入 QQ 群](https://qm.qq.com/q/Ww5b5dF5mO)

---

## 为什么做它

官方网页端够用，但手机上总有几件事不顺手：切服务商要改配置、余额要点进网页看、想看看这轮花了几厘钱得自己算、历史记录导不出去。

Serein Chat 是照着官方 API 文档自己写的一个 Android 客户端。它不做模型，只把 API 的能力摊开给你：三种协议任选、思考强度可调、附件能解析成上下文、每轮花销直接标在回复下面。

整个应用 684 KB，没有 Gradle、没有 AndroidX、没有 OkHttp，25 个 Java 文件、8600 行代码。

## 亮点

| | |
| --- | --- |
| **三种协议** | OpenAI 兼容（`/v1/chat/completions`）、Anthropic 兼容（`/anthropic/v1/messages`）、Responses（`/responses`），服务商可多套并存、一键切换 |
| **附件真进入上下文** | PDF / Word / PowerPoint 走 Files API 解析为 `file_id` 引用；图片走视觉；文本类文件免解析直接注入 |
| **联网搜索与引用** | 声明 `deepseek_web_search` / `deepseek_read_url`，回答带来源卡片，点引用跳到原文 |
| **每轮花费估算** | 用量行最右侧直接显示本轮花费，按官方定价分模型、分缓存命中/未命中、分高峰与空闲时段 |
| **思考强度三档** | 低 / 高 / 最高，走 `output_config.effort`（不是被服务端忽略的 `budget_tokens`） |
| **会话标题 AI 起名** | 由模型生成会话名，而不是截断你第一句话 |
| **本地性能面板** | 首字延迟、生成速度、平均耗时，只统计并保存在本机 |
| **语音** | 朗读走官方 TTS（海星 / 暗潮两种音色），语音输入走官方 ASR |
| **历史互通** | 与官方 `deepseek_data-*.zip`（`export_format_version=3`）双向导入导出 |

## 界面

**欢迎页（浅色）**

![欢迎页（浅色）](screens/01-welcome-light.png)

**欢迎页（深色）**

![欢迎页（深色）](screens/02-welcome-dark.png)

**会话抽屉**

![会话抽屉](screens/03-drawer.png)

**设置**

![设置](screens/04-settings.png)

**高级参数**

![高级参数](screens/05-advanced.png)

## 一些实现取舍

- **不引入依赖**：手写 `aapt2 → javac → d8 → zipalign → apksigner` 构建流水线，代价是每次都要自己处理资源与签名，好处是 APK 只有 684 KB、没有供应链风险。
- **密钥不落明文**：API Key 用系统 Keystore 做 AES-256-GCM 加密后存储，`allowBackup=false`，导出与备份都不带密钥。
- **不做遥测**：没有统计 SDK、没有崩溃上报、没有埋点。性能数据只写本机数据库，面板里能一键清空。
- **参数该下发才下发**：思考或联网开启时，`temperature`、`top_p` 这类采样参数由服务端接管，客户端主动不发；两者都关闭时才按你的设置发送。
- **流式渲染按住刷新率定帧**：逐字渐映 + Markdown 增量排版，避免长回复时整块重排。

## 关于隐私

对话内容只在你、你的设备和所选服务商之间传输。应用不收集、不上传、不分析任何使用数据。唯一离开设备的是你主动发出的 API 请求。

## 快速开始

1. 从 [Releases](https://github.com/Treetore/serein-chat/releases) 下载最新 APK（当前 v2.00，684 KB，minSdk 26 / targetSdk 35）。
2. 安装后进入「设置 → 服务商」，填入服务商地址与 API Key。
3. 选好模型即可对话；需要联网搜索时打开输入栏的「智能搜索」。

> 需要 Android 8.0 及以上。API Key 由你自己的账号提供，本项目不含任何内置密钥。

## 技术栈

`Java` · `Android Framework`（无 AndroidX）· `HttpURLConnection` · `SQLite` · `SSE` · `Android Keystore`
构建：`aapt2` / `javac` / `d8` / `zipalign` / `apksigner`，GitHub Actions 打标签自动发版。

## 链接

- 项目主页：<https://github.com/Treetore/serein-chat>
- 下载发行版：<https://github.com/Treetore/serein-chat/releases>
- 问题与建议：<https://github.com/Treetore/serein-chat/issues>
- 社群（QQ 群）：<https://qm.qq.com/q/Ww5b5dF5mO>

## 免责声明

本项目是第三方开源客户端，与任何模型厂商无从属关系，不代表其立场。模型输出的内容由服务商生成，请自行核验重要信息。使用本应用产生的 API 费用由你的账号承担。

## 许可证

[MITNC-1.0](https://github.com/Treetore/serein-chat/blob/main/LICENSE)
