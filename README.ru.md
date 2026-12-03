> **Публичный репозиторий (web + docs):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Только сайт (`privacy.html` / `index.html`), `update.json` и README.  
> **Без** исходников Android, keystore и реальных API-ключей (плейсхолдеры `...`).  
> Исходники Android **private:** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Будильник Challenge (Challenge Alarm)

## Языки / Languages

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

Будильник для Android.

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **Версия** | **4.52.10** (versionCode **45210**) |
| **Скачать** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **Конфиденциальность** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## Возможности

- Будильники, повтор по дням, отложить, заметки, цвета
- Надёжный звонок через **service** (поворот / блокировка экрана)
- Системные и встроенные мелодии, crescendo, громкость Material 3
- Звуки сна, отход ко сну, таймер, секундомер
- Опциональные испытания при отключении (QR, лицо, арифметика, встряхивание…)
- Опциональный вход Google для резервных копий
- ИИ-чат, естественное указание времени
- Виджеты; погода / TTS по желанию
- Языки: VI, EN, HI, RU, ZH, KO, JA, FR
- **ADB Control** (в release включить в Настройках)

## Установка

1. APK с [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) или APKPure  
2. Разрешить источник → Установить  
3. Уведомления и точные будильники  
4. Исключить из оптимизации батареи  

Тот же package и подпись — можно ставить поверх старой версии.

## Обновления в приложении

Репозиторий Android закрыт; приложение читает публичный `update.json`:

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

На каждый релиз: загрузите `.apk` в Release **этого** web-репозитория и согласуйте `versionName` / `versionCode` / **прямую ссылку на `.apk`**.

## What’s New 4.52.10

- Улучшена загрузка и проверка APK  
- Отклонение HTML вместо APK  
- Публичный `update.json` + ссылки Releases  
- Стабильный service будильника, ADB Control, многоязычная политика  

## Безопасность

Не коммитьте реальные API-ключи и пароли keystore. Используйте `local.properties` и секреты CI (`...`). Сохраняйте существующую подпись релиза.

## Контакты

- vn812013@gmail.com  
- vn797077@gmail.com  

## Политика конфиденциальности

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
