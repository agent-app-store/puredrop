<p align="center">
  <strong>English</strong> | <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/PureDrop-en.png" alt="PureDrop — Smart iPhone Photo Deduplication & Resumable Lossless Transfer to Mac" width="100%" />
</p>

<p align="center">
  <img src="assets/icon.png" alt="PureDrop App Icon" width="88" />
</p>

<h1 align="center">PureDrop (净传)</h1>

<p align="center">
  <strong>Smart On-Device Photo Deduplication &amp; Ultra-Reliable Lossless Transfer from iPhone to Mac</strong><br />
  Filter similar burst shots offline on iPhone, then stream originals to Mac with chunked resume, SHA-256 verification, and auto-archiving.
</p>

<p align="center">
  🌐 <a href="https://puredrop.tabenren.com/">Official Website (English)</a> · <a href="https://puredrop.tabenren.com/zh.html">中文宣传页</a>
</p>

---

## Why PureDrop?

1. **Stop Copying Hundreds of Near-Duplicate Shots**: Everyday and travel shooting leaves your camera roll packed with bursts, micro-angle duplicates, and blurry frames. PureDrop runs a **3-layer on-device visual engine** (`dHash` + `Vision FeaturePrint` + Apple Aesthetics scoring) right on your iPhone to cluster similar shots and pick the sharpest best frame before transfer.
2. **Fix Every AirDrop Pain Point**: AirDrop drops mid-transfer, crashes on 500+ photo batches, has no resume support, and dumps everything flat into Downloads. PureDrop uses a custom **chunked resumable protocol** over local Wi-Fi / AWDL with SHA-256 verification, incremental skip, Live Photo pairing, and automatic Mac folder archiving.

## Core Features

- **3-Layer On-Device Deduplication (`100% Offline`)**:
  - **64-bit dHash** (`< 1ms/photo`) for instant burst filtering.
  - **Apple Vision FeaturePrint** (`VNGenerateImageFeaturePrintRequest`) for cross-day, cross-angle visual similarity.
  - **Apple Aesthetics & Utility Scoring** (`VNCalculateImageAestheticsScoresRequest`) + favorite bonus to auto-select the best representative frame.
  - Instant 3-tier toggle (**Light** / **Balanced** / **Strict**) backed by a local SQLite fingerprint cache, plus full-screen pinch-to-zoom cluster review.
- **Byte-for-Byte Lossless & Resumable Transfer**:
  - Streams original `PHAssetResource` files (HEIC / JPEG / PNG / ProRAW / Live Photo HEIC+MOV) with **zero re-encoding** and full EXIF/GPS/Display P3 preservation.
  - **2 MB chunked streaming** with `.part` resume and end-to-end **SHA-256** verification before atomic commit.
  - **Incremental Dedup Index on Mac**: Already-transferred photos are automatically skipped on future sessions.
- **Smart Mac Archiving & Menu Bar Receiver**:
  - Lightweight macOS Menu Bar companion (`MenuBarExtra`) with zero-config Bonjour auto-discovery (`_puredrop._tcp`) and optional 6-digit pairing code.
  - Auto-organize into folders by **Year/Month**, **Capture Date**, **Album**, or **Transfer Batch**, or import directly into **Apple Photos** with intact Live Photos.
  - Optional post-transfer cleanup on iPhone moves filtered duplicates safely to iOS **Recently Deleted** (30-day recovery).
- **6 Paper Themes & 4 Built-In Languages**:
  - 6 calm paper palettes (Warm Brown, Red Bean, Vintage Sage, Teal Clay, Deep Sea, Warm Sand).
  - English, Simplified Chinese (`简体中文`), Japanese (`日本語`), and Korean (`한국어`) — automatically follows system language.

## System Requirements

- **iOS**: iOS 17.0+ (iOS 18.0+ recommended for Apple Vision Aesthetics scoring).
- **macOS**: macOS 14.0+ (Apple Silicon & Intel).
