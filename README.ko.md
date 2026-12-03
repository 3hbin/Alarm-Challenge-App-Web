> **공개 저장소(웹 + 문서):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> 웹 페이지(`privacy.html` / `index.html`), `update.json`, README만 포함합니다.  
> Android 소스, keystore, 실제 API 키는 포함하지 **않습니다**(자리 표시는 `...`).  
> Android 소스: **private** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# 챌린지 알람 (Challenge Alarm)

## 언어 / Languages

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

Android 알람 앱입니다.

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **버전** | **4.52.10** (versionCode **45210**) |
| **다운로드** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **개인정보** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## 기능

- 알람, 요일 반복, 다시 알림, 메모, 색상
- 화면 잠금 상태에서도 정각 울림(Service 유지)
- 시스템/앱 벨소리, crescendo, Material 3 볼륨
- 수면 사운드, 취침 알림, 타이머, 스톱워치
- 선택적 해제 챌린지(QR, 얼굴, 연산, 흔들기 등)
- 선택적 Google 로그인 백업
- AI 채팅, 자연어 알람 시간
- 위젯, 날씨/TTS(선택)
- 다국어: VI, EN, HI, RU, ZH, KO, JA, FR
- **ADB Control** (릴리스는 설정에서 켜기)

## 설치

1. [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) 또는 APKPure에서 APK 받기  
2. 출처 허용 후 설치  
3. 알림 및 정확한 알람 권한 허용  
4. 배터리 최적화 제외  

같은 package·서명이면 이전 버전 위에 덮어쓰기 가능합니다.

## 인앱 업데이트

Android 저장소가 private이므로 공개 `update.json`을 사용합니다.

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

릴리스마다 이 웹 저장소 Release에 `.apk`를 올리고 `update.json`의 버전과 **직접 `.apk` URL**을 맞추세요.

## What’s New 4.52.10

- 인앱 APK 다운로드·검증 개선  
- HTML을 APK로 오인하지 않도록 거부  
- 공개 `update.json` + Releases 링크  
- 알람 Service 안정화, ADB Control, 다국어 개인정보 페이지  

## 보안

공개 소스에 실제 API 키/키스토어 비밀번호를 넣지 마세요. `local.properties`와 CI Secrets(`...`)를 사용하고 기존 릴리스 서명을 유지하세요.

## 연락처

- vn812013@gmail.com  
- vn797077@gmail.com  

## 개인정보 처리방침

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
