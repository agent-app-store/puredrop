<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <img src="assets/PureDrop-cn.png" alt="PureDrop 净传 — iPhone 智能照片去重与超稳无损高速传图至 Mac" width="100%" />
</p>

<p align="center">
  <img src="assets/icon.png" alt="PureDrop 净传应用图标" width="88" />
</p>

<h1 align="center">PureDrop 净传</h1>

<p align="center">
  <strong>iPhone 端智能照片去重 + 替代 AirDrop 的超稳无损高速 Mac 传图工具（iOS &amp; macOS）</strong><br />
  先在 iPhone 本地离线筛选去重，再以分片断点续传、SHA-256 校验与自动归档无损直传 Mac。
</p>

<p align="center">
  🌐 <a href="https://puredrop.tabenren.com/zh.html">中文宣传网站</a> · <a href="https://puredrop.tabenren.com/">English Website</a>
</p>

---

## 为什么选择 PureDrop 净传？

1. **告别拷出一堆相似废片**：旅拍与日常随手拍会产生大量连拍、微调角度与模糊废片。PureDrop 在 iPhone 本地运行**三层融合视觉去重引擎**（`dHash` + `Vision FeaturePrint` + Apple 美学评分），传输前自动聚类并优选最佳代表帧，减少 30%–60% 无效传输与硬盘占用。
2. **彻底解决 AirDrop 传图痛点**：告别 AirDrop 断线重来、大批量卡死崩溃、重复拷贝与「下载」目录一片混乱。PureDrop 采用自研**高可靠分片断点续传协议**，支持局域网 / AWDL 直连、整文件 SHA-256 校验、Mac 端增量跳过、Live Photo 保真与按年月/相册自动归档。

## 核心特性

- **三层融合端侧去重（100% 离线隐私）**：
  - **64-bit dHash**（`< 1ms/张`）毫秒级过滤连拍与微调。
  - **Apple Vision 深度视觉指纹**（`VNGenerateImageFeaturePrintRequest`），跨天、跨角度相似构图同样精准识别。
  - **美学评分与废片惩罚**（`VNCalculateImageAestheticsScoresRequest`）叠加收藏加权，自动挑出最清晰好看的代表帧。
  - 支持 **轻度 / 均衡 / 强力** 三档基于本地 SQLite 缓存毫秒级重算，支持相似组网格对比与双指全屏放大微调。
- **字节级无损 + 断点续传**：
  - 原文件直出（HEIC / JPEG / PNG / ProRAW / Live Photo 静图+视频），**零压缩零转码**，完整保留 EXIF / GPS / Display P3 广色域与拍摄时间。
  - **2MB 流式分片传输** + `.part` 断点续传 + **SHA-256** 完整性校验后原子落盘，万张照片恒定低内存绝不崩溃。
  - **Mac 端增量查重跳过**：已传过的照片自动跳过，杜绝重复拷贝。
- **Mac 菜单栏常驻接收 & 智能归档**：
  - 轻量级菜单栏常驻应用（`MenuBarExtra`），Bonjour（`_puredrop._tcp`）零配置自动发现，支持可选 6 位安全配对码。
  - 支持按 **年/月**、**拍摄日**、**相册名**、**传输批次** 自动建目录归档，支持外接移动硬盘，并可一键合体导入 macOS「照片」App（保留实况照片动态）。
  - 传后可在 iPhone 一键将过滤掉的重复废片安全移入系统「最近删除」（保留 30 天可恢复）。
- **6 套雅致纸感主题 + 四国语言包**：
  - 内置 6 套低饱和主题配色（经典暖棕、浓情红豆、复古红绿、青碧素雅、深海蔚蓝、暖阳暖沙）。
  - 完整支持简体中文、English、日本語、한국어，自动跟随系统语言。

## 系统要求

- **iOS 端**：iOS 17.0 及以上（iOS 18.0+ 可启用 Apple Vision 原生美学评分）。
- **macOS 端**：macOS 14.0 及以上（Apple 芯片与 Intel Mac 均支持）。
