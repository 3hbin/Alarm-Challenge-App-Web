> **सार्वजनिक रेपो (वेब + दस्तावेज़):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web) — केवल HTML/README; Android सोर्स या असली API कुंजी नहीं (`...` ही)।
> निजी Android: [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# अलार्म चैलेंज

Android अलार्म घड़ी ऐप।

Package: `com.alarmclock.dongho`  
संस्करण: **4.52.06** (versionCode 45206)

डाउनलोड: https://apkpure.com/p/com.alarmclock.dongho  
सोर्स (निजी): https://github.com/3hbin/AlarmClockApp

## भाषाएँ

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


## सुविधाएँ

- अलार्म, दोहराव, स्नूज़, नोट, रंग  
- लॉक स्क्रीन पर भी समय पर बजना  
- सिस्टम या ऐप रिंगटोन  
- नींद ध्वनि, सोने का समय, टाइमर  
- वैकल्पिक चुनौतियाँ (QR, चेहरा, गणित, शेक)  
- वैकल्पिक Google साइन-इन (बैकअप, AI चैट)  

## इंस्टॉल

1. APK इंस्टॉल करें  
2. नोटिफिकेशन / सटीक अलार्म अनुमति दें  
3. बैटरी ऑप्टिमाइज़ेशन बंद करें  

## संपर्क

- vn812013@gmail.com  
- vn797077@gmail.com  

## गोपनीयता

[privacy.html](privacy.html)  
https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## सुरक्षा

असली API कुंजी/पासवर्ड सार्वजनिक स्रोत में न लिखें — केवल `...`:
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


मौजूदा `release.keystore` बनाए रखें।

## ADB Control

डिबग में उपलब्ध; रिलीज़ में डिफ़ॉल्ट रूप से बंद।

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```
