> **Публичный репозиторий (web + docs):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — только HTML/README; **без** исходников Android и реальных API-ключей (только `...`).
> Приватный Android: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Будильник Challenge

Приложение-будильник для Android.

Package: `com.alarmclock.dongho`  
Версия: **4.52.06** (versionCode 45206)

Скачать: https://apkpure.com/p/com.alarmclock.dongho  
Исходники (private): https://github.com/3hbin/AlarmClockApp

## Языки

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


## Возможности

- Будильники, повтор, отложить, заметки, цвета  
- Звонок вовремя при заблокированном экране  
- Системные и встроенные мелодии  
- Звуки сна, режим сна, таймер  
- Опциональные испытания (QR, лицо, математика, тряска)  
- Опциональный вход Google (резервная копия, ИИ-чат)  

## Установка

1. Установите APK  
2. Разрешите уведомления и точные будильники  
3. Отключите оптимизацию батареи для приложения  

## Контакты

- vn812013@gmail.com  
- vn797077@gmail.com  

## Конфиденциальность

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## Безопасность

Не публикуйте реальные API-ключи и пароли подписи — только `...`:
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


Сохраняйте существующий `release.keystore` для обновлений поверх установленной версии.

## ADB Control

Доступно в debug; в release по умолчанию запрещено.

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```
