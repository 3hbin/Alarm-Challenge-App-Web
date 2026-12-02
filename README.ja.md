> **公開リポジトリ（Web + ドキュメント）:** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — HTML/README のみ。Android ソースや実 API キーは含みません（`...` のみ）。
> Android ソース（private）: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# チャレンジアラーム

Android 目覚まし時計アプリ。

Package: `com.alarmclock.dongho`  
バージョン: **4.52.06** (versionCode 45206)

ダウンロード: https://apkpure.com/p/com.alarmclock.dongho  
ソース（private）: https://github.com/3hbin/AlarmClockApp

## 言語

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


## できること

- アラーム、繰り返し、スヌーズ、メモ、色
- 画面ロック中でも定刻に鳴る
- システム音 / アプリ内着信音
- 睡眠サウンド、就寝時刻、タイマー
- 解除チャレンジ（QR・顔・計算・シェイク）任意
- Google ログイン（バックアップ / AI チャット）任意

## インストール

1. APK を入手  
2. 通知・正確なアラームを許可  
3. バッテリー最適化の対象外にする  

## お問い合わせ

- vn812013@gmail.com  
- vn797077@gmail.com  

## プライバシー

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## セキュリティ

API キーや署名パスワードを公開リポジトリに直書きしないでください。

`local.properties` と GitHub Secrets では値を `...` として管理します:
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

Secrets 名:
- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS


既存の `release.keystore` を維持し、公開済み APK を上書き更新できるようにします。

## ADB Control

デバッグ版は利用可。リリース版は既定で拒否（制御フラグが必要）。

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

詳細は [README.md](README.md) の ADB 節を参照。
