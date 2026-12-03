> **公开仓库（网页 + 文档）:** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> 仅包含网页（`privacy.html` / `index.html`）、`update.json` 与 README。  
> **不**包含 Android 源码、keystore 或真实 API key（占位符为 `...`）。  
> Android 源码为 **private：** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp)。

# 挑战闹钟（Challenge Alarm）

## 语言 / Languages

| Language | File |
|----------|------|
| Tiếng Việt | [README.md](README.md) |
| English | [README.en.md](README.en.md) |
| 日本語 | [README.ja.md](README.ja.md) |
| 中文 | [README.zh.md](README.zh.md) |
| 한국어 | [README.ko.md](README.ko.md) |
| Français | [README.fr.md](README.fr.md) |
| Русский | [README.ru.md](README.ru.md) |
| हिन्दी | [README.hi.md](README.hi.md) |

Android 闹钟应用。

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **版本** | **4.52.10**（versionCode **45210**） |
| **下载** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **隐私** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## 功能

- 闹钟、按星期重复、贪睡、备注、颜色
- 锁屏也能准时响铃（由 Service 保持播放）
- 系统铃声 / 应用内铃声、渐强、Material 3 音量
- 助眠、就寝提醒、倒计时、秒表
- 可选关闭挑战（二维码、人脸、算术、摇一摇等）
- 可选 Google 登录备份
- AI 聊天、自然语言设闹钟
- 桌面小部件；可选天气与语音播报
- 多语言：VI, EN, HI, RU, ZH, KO, JA, FR
- **ADB Control**（正式版需在设置中开启）

## 安装

1. 从 [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) 或 APKPure 获取 APK  
2. 允许未知来源并安装  
3. 授予通知与精确闹钟相关权限  
4. 关闭对该应用的电池优化  

相同 package 与签名可覆盖安装旧版。

## 应用内更新

Android 仓库为私有，应用读取公开的 `update.json`：

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

每次发版：在本 Web 仓库 Release 上传 `.apk`，并更新 `update.json` 中的版本号与**直接 `.apk` 链接**。

## What’s New 4.52.10

- 改进应用内下载与 APK 校验  
- 拒绝被误认为 APK 的 HTML  
- 公开 `update.json` + Releases 链接  
- 闹钟 Service 更稳、ADB Control、多语言隐私页  

## 安全

请勿在公开源码中写入真实 API key 或签名密码。使用 `local.properties` 与 CI Secrets（`...`）。保留现有发布签名。

## 联系

- vn812013@gmail.com  
- vn797077@gmail.com  

## 隐私政策

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
