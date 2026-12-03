> **Public repo (web + docs):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Website, `update.json`, and READMEs only. No Android source, keystore, or real API keys (`...` placeholders).  
> Android source is **private:** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

<p align="center">
  <img width="192" height="192" alt="Challenge Alarm icon" src="https://github.com/user-attachments/assets/8e175952-a392-4b58-a41a-54bbd809a50a" />
</p>

<h1 align="center">Challenge Alarm</h1>

<p align="center">
  Android alarm clock<br/>
  <b>Package:</b> <code>com.alarmclock.dongho</code> · <b>Version:</b> <b>4.52.10</b> (45210)
</p>

<p align="center">
  <a href="https://github.com/3hbin/Alarm-Challenge-App-Web/releases">Download APK</a> ·
  <a href="https://apkpure.com/p/com.alarmclock.dongho">APKPure</a> ·
  <a href="https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html">Privacy policy</a>
</p>

## Languages

[VI](README.md) · [EN](README.en.md) · [JA](README.ja.md) · [ZH](README.zh.md) · [KO](README.ko.md) · [FR](README.fr.md) · [RU](README.ru.md) · [HI](README.hi.md)

## Features (short)

Alarms, snooze, challenges, reliable ring via service, timer/stopwatch, widgets, in-app update, optional **ADB Control**.

## Install

1. Download the `.apk` from [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) or APKPure.  
2. Install and allow the source if asked.  
3. Grant notifications / exact alarm permissions.  
4. Disable battery optimization for this app.

## In-app updates

The app reads public `update.json` (not a private Android repo):

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  

`apkUrl` must be a **direct `.apk` link**. Keep `versionName` / `versionCode` in sync with the uploaded APK.

## ADB Control

**Windows CMD:** write the whole command on **one line** (do not use `\\` line breaks).

1. In the app: **Settings → scroll to bottom → enable ADB Control**.  
2. On PC: USB debugging + `adb devices`.  
3. Example:

```bat
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.SET_ALARM -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei hour 7 --ei minute 30 --es label "School"
```

`result=0` OK · `result=2` ADB Control is off in Settings.

## What’s New 4.52.10

In-app update download/verify fixes, public `update.json`, stable alarm service, ADB Control, multilingual privacy page.

## Contact

vn812013@gmail.com · vn797077@gmail.com

## Privacy

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html
