> **공개 저장소(웹 + 문서):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — HTML/README만 포함. Android 소스·실제 API 키 없음(`...`만).
> Android 비공개: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# 챌린지 알람

Android 알람 시계 앱.

Package: `com.alarmclock.dongho`  
버전: **4.52.06** (versionCode 45206)

다운로드: https://apkpure.com/p/com.alarmclock.dongho  
소스(비공개): https://github.com/3hbin/AlarmClockApp

## 언어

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


## 기능

- 알람, 반복, 다시 알림, 메모, 색상  
- 화면 잠금 상태에서도 정각에 울림  
- 시스템/앱 벨소리  
- 수면 사운드, 취침 시간, 타이머  
- 해제 챌린지(QR, 얼굴, 수학, 흔들기) 선택  
- Google 로그인 백업 및 AI 채팅 선택  

## 설치

1. APK 설치  
2. 알림·정확한 알람 허용  
3. 배터리 최적화 제외  

## 문의

- vn812013@gmail.com  
- vn797077@gmail.com  

## 개인정보

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## 보안

공개 저장소에 실제 API 키/서명 비밀번호를 넣지 마세요. 값은 `...` 로만 표시합니다.
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS


기존 `release.keystore` 를 유지해 업데이트 덮어쓰기가 가능하게 합니다.

## ADB Control

디버그 빌드에서 사용 가능. 릴리스는 기본 거부.

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```
