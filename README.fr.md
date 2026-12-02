> **Dépôt public (web + docs) :** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — HTML/README uniquement ; **pas** de code Android ni de vraies clés API (seulement `...`).
> Source Android privée : [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Réveil Challenge

Application de réveil Android.

Package: `com.alarmclock.dongho`  
Version: **4.52.06** (versionCode 45206)

Téléchargement: https://apkpure.com/p/com.alarmclock.dongho  
Source (privée): https://github.com/3hbin/AlarmClockApp

## Langues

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


## Fonctions

- Alarmes, répétition, report, notes, couleurs  
- Sonne à l’heure même écran verrouillé  
- Sonneries système ou in-app  
- Sons de sommeil, coucher, minuteur  
- Défis optionnels (QR, visage, maths, secouer)  
- Connexion Google optionnelle (sauvegarde, chat IA)  

## Installation

1. Installer l’APK  
2. Autoriser notifications / alarmes exactes  
3. Désactiver l’optimisation batterie pour l’app  

## Contact

- vn812013@gmail.com  
- vn797077@gmail.com  

## Confidentialité

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## Sécurité

Ne jamais publier de vraies clés API ou mots de passe de signature — uniquement `...` :
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

Secrets GitHub :
- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS


Conserver le `release.keystore` existant pour les mises à jour.

## ADB Control

Autorisé en debug ; refusé par défaut en release.

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```
