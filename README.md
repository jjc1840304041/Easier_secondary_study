[README.md](https://github.com/user-attachments/files/35744338/README.md)
<div align="center">

# 知识图谱 Android 客户端

**一个纯 WebView 壳，全屏加载 [math.pansgo.com](https://math.pansgo.com) —— 中小学 · 高中知识图谱。**

![CI](https://github.com/jjc1840304041/111/actions/workflows/build-apk.yml/badge.svg)

![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)

![Platform](https://img.shields.io/badge/Platform-Android%205.0%2B-green.svg)

![Tech](https://img.shields.io/badge/Tech-Java%2017%20%7C%20WebView-blue.svg)

</div>

## 简介

本项目**不重新实现网站功能**，而是把 [math.pansgo.com](https://math.pansgo.com) 装进一个原生 Android WebView：全屏展示，不定制任何 UI。网页长什么样，App 里就是什么样；网站更新后打开即是新版，无需重新打包安装。

网站本身提供知识图谱查漏补缺：选知识点 → 自适应答题 → 定位薄弱根因与补学顺序，并包含期末补漏计划、错题本等功能。本 App 只是访问它的客户端。

## 功能

- [x] 全屏加载官网，启用 JavaScript 与 localStorage
- [x] `pansgo.com` 域内链接在壳内打开，其他外链转系统浏览器
- [x] 返回键优先回退网页历史
- [x] 屏幕旋转 / 深色模式切换时保留网页状态
- [x] 尊重网页 viewport，UA 附加 `CnMathTaxonomyAndroid/1.0` 标识
- [x] Java + Android 原生 WebView，**零第三方依赖**

## 支持平台与下载

- [x] Android 5.0（API 21）及以上
- [ ] iOS / 桌面端：暂无计划

请到 [Releases](https://github.com/jjc1840304041/111/releases) 下载 APK；若尚未有 Release，可到 [Actions](https://github.com/jjc1840304041/111/actions/workflows/build-apk.yml) 最新一次成功构建的 Artifacts 中下载（`zhishitu-android-apk`，保留 90 天）。

反馈问题与讨论请到 [Issues](https://github.com/jjc1840304041/111/issues)，代码改进欢迎提交 PR。

## 自行构建

环境要求：JDK 17、Android SDK（`compileSdk 34`）、Android Gradle Plugin 8.5.2（由 Gradle Wrapper 自动获取）。

```bash
git clone https://github.com/jjc1840304041/111.git
cd 111
./gradlew assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

用 Android Studio 打开项目直接点击运行亦可。

## 自动构建

`.github/workflows/build-apk.yml` 在推送到 `main` / `master` 分支或手动触发时自动构建，产出：

- `dist/zhishitu-android-v1.0.apk`
- `dist/SHA256SUMS.txt`（校验文件）

两者会一同上传到 Actions Artifacts。

> **注意**：当前工作流只监听分支推送，并未监听 tag 推送。若要打 tag 自动发布到 Releases，需先在 `on.push` 中增加 `tags: ['v*']`，之后执行：
>
> ```bash
> git tag v1.0 && git push origin v1.0
> ```

## 安装

下载 APK 后在安卓手机上安装（需允许“安装未知来源应用”）。debug 版使用默认调试签名，仅供个人使用；如需正式分发，请自行配置正式签名。

## 项目结构

```text
.
├── app/src/main/java/com/pansgo/mathgraph/MainActivity.java  # 全部逻辑：WebView 配置、链接跳转、返回键
├── app/src/main/AndroidManifest.xml                          # 权限与 Activity 配置
├── app/src/main/res/values/                                  # 应用名称与主题
├── .github/workflows/build-apk.yml                           # APK 自动构建
└── build.gradle / settings.gradle                            # Gradle 配置
```

## 常见问题

- **App 里包含题库或知识图谱数据吗？** 不包含。所有内容都来自网站，App 本身只是一个浏览器壳。
- **需要联网吗？** 需要。首次打开和后续使用都需要访问 `math.pansgo.com`。
- **网页打不开或显示异常？** 取决于站点可用性与网络环境，App 不缓存内容，也不会改动页面。
- **为什么不做原生界面？** 设计目标就是零维护成本地跟随网站更新，避免重复开发 UI 与数据同步。

## 声明

- 本项目与 `pansgo.com` 无官方关联，仅用于技术学习与个人使用。
- 网站内所有内容的版权归其著作者或站点所有；本项目不含、也不复制任何网站内容。
- 请遵守目标站点的服务条款与授权约定，合理使用。
- 严禁将本项目用于任何商业用途。

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) —— 非商业使用，请署名。
