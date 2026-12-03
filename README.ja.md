> **公開リポジトリ（Web + ドキュメント）:** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Web ページ（`privacy.html` / `index.html`）、`update.json`、README のみ。  
> Android ソース・keystore・本物の API キーは含みません（プレースホルダは `...`）。  
> Android ソースは **private:** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp)。

# チャレンジアラーム（Challenge Alarm）

## 言語 / Languages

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

Android 用アラームアプリ。

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **バージョン** | **4.52.10**（versionCode **45210**） |
| **ダウンロード** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **プライバシー** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## できること

- アラーム、曜日繰り返し、スヌーズ、メモ、色
- 画面オフでも正確に鳴動（Service が再生を保持）
- システム音 / アプリ内音、crescendo、Material 3 音量
- スリープ音、就寝リマインダー、タイマー、ストップウォッチ
- 解除チャレンジ（QR・顔・計算・シェイクなど、任意）
- Google ログイン（任意）でバックアップ
- AI チャット、自然な時刻指定
- ウィジェット、天気 / TTS（任意）
- 多言語：VI, EN, HI, RU, ZH, KO, JA, FR
- **ADB Control**（リリース版は設定で有効化）

## インストール

1. [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) または APKPure から APK を取得
2. 提供元を許可してインストール
3. 通知・正確なアラーム関連の権限を許可
4. バッテリー最適化の対象外に設定

同じ package・同じ署名なら旧版の上に上書きインストール可能です。

## アプリ内更新

Android リポジトリは private のため、公開の `update.json` を読みます。

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

リリースごとに、この Web リポジトリの Release に `.apk` を上げ、`update.json` の `versionName` / `versionCode` / **直接の `.apk` URL** を合わせてください。

## What’s New 4.52.10

- アプリ内 APK ダウンロード・検証の改善
- HTML を APK と誤認しないよう拒否
- 公開 `update.json` + Releases の APK リンク
- アラーム Service の安定化、ADB Control、多言語プライバシーページ

## セキュリティ

API キーや keystore パスワードを公開ソースに書かないでください。`local.properties` と CI Secrets（`...`）を使います。既存のリリース署名を維持してください。

## 連絡先

- vn812013@gmail.com  
- vn797077@gmail.com  

## プライバシーポリシー

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
