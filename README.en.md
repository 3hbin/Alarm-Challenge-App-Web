> **Public repo (web + docs):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — HTML/README only; **no** Android source or real API key values (placeholders `...` only).
> Private Android source: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Challenge Alarm

Android alarm clock app.

Package: `com.alarmclock.dongho`  
Version: **4.52.06** (versionCode 45206)

Download: https://apkpure.com/p/com.alarmclock.dongho  
Source (private): https://github.com/3hbin/AlarmClockApp

## Languages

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


## Features

- Alarms with repeat, snooze, notes, and colors
- Rings on time with the screen locked
- System or in-app ringtones
- Sleep sounds, bedtime, and countdown timer
- Optional dismiss challenges (QR, face, math, shake)
- Optional Google sign-in for backup and AI chat
- AI chat can create alarms from natural time phrases

## Install

1. Download the APK  
2. Install and allow notifications / exact alarms  
3. Disable battery optimization for this app  

## Contact

- vn812013@gmail.com  
- vn797077@gmail.com  

## Privacy

See [privacy.html](privacy.html) or  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## Security & GitHub Secrets

Do **not** hard-code API keys or signing passwords in public source.

1. Local `local.properties` (gitignored):
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

2. GitHub → Settings → Secrets and variables → Actions:
- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS


3. Keep the existing `app/release.keystore` so updates can overwrite the published APK. Do not create a new keystore casually.

## In-app updates

The app checks **GitHub Releases** and can download the APK inside the app.

Optional `update.json` on a release:

```json
{
  "versionName": "4.52.06",
  "versionCode": 45206,
  "changelog": ["..."],
  "apkUrl": "https://github.com/3hbin/AlarmClockApp/releases/download/v4.52.06/app-release.apk",
  "sha256": "...",
  "mandatory": false
}
```

## ADB Control

Debug builds allow ADB commands; release builds deny them unless ADB Control is enabled.

Component:

```text
com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

Status:
```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

Set alarm 07:30:
```bash
adb shell am broadcast -a com.alarmclock.dongho.action.SET_ALARM \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver \
  --ei hour 7 --ei minute 30 --es label "Study" --ei repeat 1
```

Result form: `Broadcast completed: result=<code>, data="<json>"`  
(`0` = OK, `1` = bad args, `2` = control disabled, `3` = not found, `4` = error)

Full command table: see [README.md](README.md) (Vietnamese) section **ADB Control**.
