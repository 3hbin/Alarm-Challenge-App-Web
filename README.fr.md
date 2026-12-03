> **Dépôt public (web + docs) :** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Contient uniquement le site (`privacy.html` / `index.html`), `update.json` et les README.  
> **Pas** de code Android, keystore ni vraies clés API (placeholders `...`).  
> Code Android **privé :** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Réveil Challenge (Challenge Alarm)

## Langues / Languages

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

Application de réveil pour Android.

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **Version** | **4.52.10** (versionCode **45210**) |
| **Téléchargement** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **Confidentialité** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## Fonctions

- Alarmes, répétition hebdomadaire, report, notes, couleurs
- Sonnerie fiable via un **service** (rotation / écran verrouillé)
- Sons système ou in-app, crescendo, volume Material 3
- Sons de sommeil, coucher, minuteur, chronomètre
- Défis de désactivation optionnels (QR, visage, calcul, secousse…)
- Connexion Google optionnelle pour sauvegarde
- Chat IA, horaires en langage naturel
- Widgets ; météo / TTS optionnels
- Langues : VI, EN, HI, RU, ZH, KO, JA, FR
- **ADB Control** (à activer dans Réglages en version release)

## Installation

1. APK via [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) ou APKPure  
2. Autoriser la source → Installer  
3. Notifications et alarmes exactes  
4. Désactiver l’optimisation batterie pour l’app  

Même package + même signature = mise à jour par-dessus l’ancienne version.

## Mises à jour in-app

Le dépôt Android est privé ; l’app lit le manifeste public `update.json` :

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

À chaque version : publier le `.apk` sur une Release de **ce** dépôt web, puis aligner `versionName` / `versionCode` / **URL directe `.apk`**.

## What’s New 4.52.10

- Téléchargement et vérification APK améliorés  
- Rejet des réponses HTML prises pour un APK  
- `update.json` public + liens Releases  
- Service d’alarme stable, ADB Control, page confidentialité multilingue  

## Sécurité

Ne pas committer de vraies clés API ni mots de passe keystore. Utiliser `local.properties` et les secrets CI (`...`). Conserver la signature de publication existante.

## Contact

- vn812013@gmail.com  
- vn797077@gmail.com  

## Politique de confidentialité

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
