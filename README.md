# 知识图谱 · 安卓壳（思路一）

一个**纯 WebView 壳**，全屏加载在线站点 <https://math.pansgo.com>，不定制任何 UI，网页长什么样 App 里就是什么样。网站更新后，App 打开即是新版，无需重新打包。

- 方案：思路一（内置浏览器直接访问）
- 技术：Java + Android 原生 WebView，零第三方依赖
- 许可：CC BY-NC 4.0（与原数据项目保持一致，非商业免费使用并署名）

## 功能

- 全屏加载 `math.pansgo.com`，启用 JavaScript 与 localStorage
- `pansgo.com` 域内链接在壳内打开；其他外链转系统浏览器
- 返回键优先回退网页历史
- 屏幕旋转/深色模式切换时保留网页状态

## 自行构建

需要 JDK 17 与 Android SDK（compileSdk 34）。

```bash
./gradlew assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

用 Android Studio 打开本项目点运行亦可。

## 自动构建（GitHub Actions）

推送到 `main`/`master` 分支即自动构建，APK 在 Actions 的 Artifacts 中下载（保留 90 天）。打 tag（如 `v1.0`）推送时，APK 会同时发布到 Releases 的 `dist/`，含 SHA256 校验文件。

```bash
git tag v1.0 && git push origin v1.0
```

## 安装

下载 APK 后在安卓手机上安装（需允许"安装未知来源应用"）。debug 版使用默认调试签名，仅供个人使用。

## 说明

本 App 只是访问公开网站的客户端，不含任何网站内容数据。网站何时可用、内容如何，取决于站点本身。请确保对 `math.pansgo.com` 的访问符合其服务条款与授权约定。
