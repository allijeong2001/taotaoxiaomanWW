# 维维（taotaoxiaoman）

AI 虚拟角色陪伴应用。本仓库以**网页原型为唯一源码**，通过 Android WebView 壳打包成 APK，保证 **APK 功能与网页版 100% 一致**——不存在"网页有、APK 没有"的功能缺失。

## 目录结构

- `www/index.html` — 唯一的网页源码（聊天 / 好友 / 朋友圈 / 世界书 / 角色设置 / 定位等全部功能都在这里）
- `www/manifest.json`、`www/icon.svg`、`www/intro.html` — 网页附带资源
- `app/` — Android WebView 壳工程，直接把 `www/` 打进 assets（单一来源）
- `.github/workflows/build-apk.yml` — 云端自动构建并发布 APK

## 为什么这样设计

网页版本身没有外部网络依赖（不 fetch CDN、不引外部脚本），所有数据存 localStorage。因此把同一份 `index.html` 放进 WebView 即可完整运行，功能不会打折。用户数据全部留在本机 App 沙盒，不同设备互不干扰。

## 如何更新版本（只改网页）

1. 修改 `www/index.html`（网页源码，唯一真实来源）。
2. 提交并推送到 `main`。
3. GitHub Actions 自动构建 APK，并发布到 Releases（下载即可安装）。

> 不需要手动改 Android 代码：`app/` 的 assets 直接指向 `www/`，网页改一处，APK 自动同步。

## 手动本地构建（可选，需要本机装 Android SDK + JDK17）

```bash
gradle wrapper --gradle-version 8.7
./gradlew assembleRelease
```

产物：`app/build/outputs/apk/release/`

## 下载 APK

打开本仓库的 [Releases](../../releases) 页面下载最新版 `taotaoxiaoman-vX.apk`，直接安装即可。
