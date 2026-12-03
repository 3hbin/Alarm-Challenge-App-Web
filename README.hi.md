> **सार्वजनिक रिपॉ (वेब + दस्तावेज़):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> केवल वेबपेज (`privacy.html` / `index.html`), `update.json` और README।  
> Android सोर्स, keystore या असली API key **नहीं** (`...` प्लेसहोल्डर)।  
> Android सोर्स **private:** [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp)।

# अलार्म चैलेंज (Challenge Alarm)

## भाषाएँ / Languages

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

Android अलार्म ऐप।

| | |
|--|--|
| **Package** | `com.alarmclock.dongho` |
| **संस्करण** | **4.52.10** (versionCode **45210**) |
| **डाउनलोड** | [APKPure](https://apkpure.com/p/com.alarmclock.dongho) · [GitHub Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) |
| **गोपनीयता** | [privacy.html](https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html) |

## सुविधाएँ

- अलार्म, साप्ताहिक दोहराव, स्नूज़, नोट, रंग  
- लॉक स्क्रीन पर भी सही समय पर बजना (Service)  
- सिस्टम/इन-ऐप टोन, crescendo, Material 3 वॉल्यूम  
- स्लीप साउंड, सोने का समय, टाइमर, स्टॉपवॉच  
- वैकल्पिक चुनौतियाँ (QR, चेहरा, गणित, हिलाना…)  
- वैकल्पिक Google साइन-इन बैकअप  
- AI चैट, प्राकृतिक समय लिखना  
- विजेट; मौसम/TTS वैकल्पिक  
- भाषाएँ: VI, EN, HI, RU, ZH, KO, JA, FR  
- **ADB Control** (रिलीज़ में सेटिंग से चालू करें)  

## इंस्टॉल

1. [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) या APKPure से APK  
2. स्रोत अनुमति → इंस्टॉल  
3. सूचना और सटीक अलार्म अनुमति  
4. बैटरी ऑप्टिमाइज़ेशन से बाहर रखें  

समान package और हस्ताक्षर से पुराने संस्करण पर अपडेट संभव है।

## इन-ऐप अपडेट

Android रिपॉ private है; ऐप सार्वजनिक `update.json` पढ़ता है:

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

हर रिलीज़ पर इस वेब रिपॉ के Release पर `.apk` अपलोड करें और `versionName` / `versionCode` / **सीधा `.apk` URL** मिलाएँ।

## What’s New 4.52.10

- बेहतर APK डाउनलोड और सत्यापन  
- HTML को APK समझने से रोकना  
- सार्वजनिक `update.json` + Releases लिंक  
- स्थिर अलार्म service, ADB Control, बहुभाषी गोपनीयता पृष्ठ  

## सुरक्षा

असली API key या keystore पासवर्ड सोर्स में न रखें। `local.properties` और CI Secrets (`...`) उपयोग करें। मौजूदा रिलीज़ हस्ताक्षर बनाए रखें।

## संपर्क

- vn812013@gmail.com  
- vn797077@gmail.com  

## गोपनीयता नीति

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  
