# libbox (Deprecated)

> [!WARNING]
> **This repository is deprecated and no longer maintained (frozen at `v1.14.10`).**
> It has been superseded by **[singbox-libbox/libbox-android](https://github.com/singbox-libbox/libbox-android)** for Android, and **[singbox-libbox/libbox-apple](https://github.com/singbox-libbox/libbox-apple)** is now available for Apple platforms (`macOS`, `iOS`, `tvOS`).
>
> **本仓库已废弃并停止维护（最终版本停留在 `v1.14.10`）。**
> Android 平台已由 **[singbox-libbox/libbox-android](https://github.com/singbox-libbox/libbox-android)** 接替，同时新增了适用于 Apple 全平台（`macOS`、`iOS`、`tvOS`）的 **[singbox-libbox/libbox-apple](https://github.com/singbox-libbox/libbox-apple)**。

## 📦 New Repositories / 新仓库指引

| Repository | Platform | Distribution | Latest Version |
| --- | --- | --- | --- |
| **[singbox-libbox/libbox-android](https://github.com/singbox-libbox/libbox-android)** | Android (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`) | `libbox.aar` via GitHub Releases & JitPack | [![JitPack](https://jitpack.io/v/singbox-libbox/libbox-android.svg)](https://jitpack.io/#singbox-libbox/libbox-android) |
| **[singbox-libbox/libbox-apple](https://github.com/singbox-libbox/libbox-apple)** | Apple (`macOS 13.0+`, `iOS 15.0+`, `tvOS 17.0+`) | `Libbox.xcframework` via Swift Package Manager | [![GitHub Release](https://img.shields.io/github/v/release/singbox-libbox/libbox-apple)](https://github.com/singbox-libbox/libbox-apple/releases) |

### Gradle Migration / Gradle 依赖迁移

Update your dependency coordinates from `com.github.singbox-android:libbox` to `com.github.singbox-libbox:libbox-android`（将 Gradle 依赖坐标迁移至新仓库）：

```diff
- implementation 'com.github.singbox-android:libbox:<version>'
+ implementation 'com.github.singbox-libbox:libbox-android:<version>'
```

## <img src="https://sing-box.sagernet.org/assets/icon.svg" width="24" align="center" /> sing-box

https://github.com/SagerNet/sing-box

## 🔗 Related Projects

**[ClashSingApp](https://github.com/clash-sing/clash_sing_app)**: A high-performance cross-platform proxy client developed with Flutter and powered by sing-box, featuring Clash config support.

**[flutter_sing_box](https://github.com/clash-sing/flutter_sing_box)**: The specialized Flutter plugin for sing-box integration, providing efficient kernel communication.
