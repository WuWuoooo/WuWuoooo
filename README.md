你好，GitHub。——来自一个小型开发者的问候。

---

## Ripple 涟漪

一个第三方网易云音乐客户端。液态玻璃观感，封面自动取色，歌词按**当前这一句**实时染色。

一份前端，三个落地：**Android · 浏览器 / PWA · Windows / Linux 桌面端**。

| | |
| --- | --- |
| **APK 体积** | **0.84 MB**，包内无 `.so`，单包通吃所有 CPU 架构 |
| **构建方式** | 无 Gradle、无 AndroidX、无 npm、无打包器 —— clone 下来就能改、就能打包 |
| **歌词** | 状态栏浮层 / 展开整篇 / 收起三行 / 桌面小窗，四个表面各自跟随当前句 |
| **听歌识曲** | 录 6 秒 → WASM 算音频指纹 → 直接问网易云识别接口 |
| **协议** | 真实 weapi（AES-128-CBC 双层 + RSA），不是抓公开接口凑合 |
| **许可** | MIT |

[源码](https://github.com/WuWuoooo/ripple) · [下载](https://github.com/WuWuoooo/ripple/releases) · [更新记录](https://github.com/WuWuoooo/ripple/blob/main/CHANGELOG.md)

## 技术栈

```text
app/         共用前端     原生 JavaScript · 无框架 · 无打包器
android/     Android      Java + WebView · 手写界面 · 10.7k 行
desktop/     桌面端       Tauri 2 + Rust · 4.6k 行
server.js    本地代理      Node.js · 零第三方依赖
```

`Android` · `Java` · `WebView` · `Rust` · `Tauri` · `Node.js` · `PWA` · `GitHub Actions`

---

<sub>MIT Licensed · 目前专注于 Ripple</sub><br>
<sub>简洁即可，不需要太复杂</sub>
