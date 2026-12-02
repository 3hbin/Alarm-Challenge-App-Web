> **公开仓库（网页 + 文档）:** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — 仅 HTML/README，**不含** Android 源码或真实 API 密钥（仅 `...`）。
> Android 私有源码: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# 挑战闹钟

Android 闹钟应用。

Package: `com.alarmclock.dongho`  
版本: **4.52.06** (versionCode 45206)

下载: https://apkpure.com/p/com.alarmclock.dongho  
源码（私有）: https://github.com/3hbin/AlarmClockApp

## 语言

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


## 功能

- 闹钟、重复、贪睡、备注与颜色  
- 锁屏也能准时响铃  
- 系统铃声或应用内铃声  
- 助眠音、就寝时间、倒计时  
- 可选关闭挑战（二维码 / 人脸 / 算术 / 摇一摇）  
- 可选 Google 登录备份与 AI 聊天  

## 安装

1. 下载 APK  
2. 允许通知与精确闹钟  
3. 关闭对该应用的电池优化  

## 联系

- vn812013@gmail.com  
- vn797077@gmail.com  

## 隐私

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## 安全

请勿在公开源码中写入真实 API 密钥或签名密码，仅使用占位符 `...`：
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

GitHub Secrets 名称：
- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS


保留现有 `release.keystore`，以便覆盖安装已发布版本。

## ADB Control

调试包可用；正式包默认拒绝（需开启控制开关）。

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

完整命令见越南语 [README.md](README.md)。
