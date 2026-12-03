> **Repo công khai (web + tài liệu):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Chỉ chứa trang web, `update.json` và README.  
> **Không** chứa mã nguồn Android, keystore hay API key thật (chỉ `...`).  
> Mã nguồn Android: **private** — [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

<p align="center">
  <img width="192" height="192" alt="Challenge Alarm icon" src="https://github.com/user-attachments/assets/8e175952-a392-4b58-a41a-54bbd809a50a" />
</p>

<h1 align="center">Báo thức Challenge</h1>

<p align="center">
  App đồng hồ báo thức cho Android<br/>
  <b>Package:</b> <code>com.alarmclock.dongho</code> · <b>Version:</b> <b>4.52.10</b> (45210)
</p>

<p align="center">
  <a href="https://github.com/3hbin/Alarm-Challenge-App-Web/releases">Tải APK (Releases)</a> ·
  <a href="https://apkpure.com/p/com.alarmclock.dongho">APKPure</a> ·
  <a href="https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html">Chính sách quyền riêng tư</a>
</p>

## Ngôn ngữ / Languages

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

---

## App làm được gì (ngắn)

- Đặt báo thức, lặp theo ngày, báo lại (snooze), ghi chú, màu.
- Chuông kêu đúng giờ kể cả khi **khóa màn hình** (service giữ âm thanh).
- Chuông máy hoặc chuông trong app; chỉnh âm lượng (Material 3).
- Hẹn giờ, bấm giờ, nhạc ru ngủ, giờ đi ngủ.
- Thử thách khi tắt chuông (QR, mặt, toán, lắc…) nếu bạn bật.
- Widget, đa ngôn ngữ, cập nhật trong app.
- **ADB Control** (điều khiển bằng máy tính / Termux) — bật trong Cài đặt.

---

## Cách cài app (từng bước)

1. Tải file **`.apk`** từ [Releases](https://github.com/3hbin/Alarm-Challenge-App-Web/releases) hoặc [APKPure](https://apkpure.com/p/com.alarmclock.dongho).
2. Mở file APK trên điện thoại → **Cài đặt**.
3. Nếu máy hỏi “Nguồn không xác định” → cho phép cài từ trình duyệt / File.
4. Mở app → cho phép **Thông báo** và quyền **báo thức đúng giờ**.
5. Vào **Cài đặt pin** của máy → tìm app → **Không tối ưu hóa** (để chuông không bị tắt nền).

Cài đè bản cũ (cùng package + cùng chữ ký) **không mất** danh sách báo thức.

---

## Cập nhật trong app hoạt động thế nào?

App **không** cần repo Android public. Nó đọc file **`update.json`** công khai:

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

Trong app: menu **⋮ → phiên bản (v…)** để kiểm tra cập nhật.

### Dev phát hành bản mới phải làm gì?

1. Build APK **Release** (ký bằng keystore **cũ**).
2. Tạo **Release** trên repo **web này**, upload file `.apk` (ví dụ `AlarmClockApp-Release.apk`).
3. Sửa file **`update.json`** trên nhánh `main` cho **khớp** version và link APK:

```json
{
  "versionName": "4.52.10",
  "versionCode": 45210,
  "versionTitle": "Challenge Alarm 4.52.10",
  "releaseDate": "2026-12-03",
  "tag": "v4.52.10",
  "changelog": ["Sửa cập nhật trong app", "ADB Control", "…"],
  "apkUrl": "https://github.com/3hbin/Alarm-Challenge-App-Web/releases/download/v4.52.10/AlarmClockApp-Release.apk",
  "apkSize": 69224928,
  "sha256": "",
  "mandatory": false
}
```

**Quan trọng**

- `apkUrl` phải là link **tải thẳng file `.apk`**, **không** dùng trang APKPure.
- `versionName` + `versionCode` phải **trùng** APK đã upload.
- Không ghi tên version cao hơn trong khi `versionCode` không tăng (app sẽ báo “bản ảo”).

---

## Hướng dẫn ADB Control

### Bật trong app

1. Mở **Báo thức Challenge**.
2. Vào **Cài đặt**.
3. **Kéo xuống cuối** danh sách.
4. Bật **ADB Control (Termux / máy tính)**.

(Bản release mặc định **tắt**; phải bật tay. Bản debug thường luôn cho phép.)

### Chuẩn bị máy tính

1. Bật **Tùy chọn nhà phát triển** + **USB debugging** trên điện thoại.
2. Cài [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) (có lệnh `adb`).
3. Cắm USB → chấp nhận debug → kiểm tra:

```bash
adb devices
```

Phải thấy thiết bị `device` (không phải `unauthorized`).

### Cách ghi một lệnh (mẫu)

**Windows CMD — phải viết hết trên MỘT dòng** (dấu `\` **không** nối dòng trên CMD):

```bat
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

**Linux / macOS / Git Bash** (có thể xuống dòng bằng `\`):

```bash
adb shell am broadcast \
  -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

Trên **Termux** (đủ quyền): bỏ `adb shell`, chỉ còn `am broadcast ...`.

> Đừng copy nguyên chữ `<TÊN_LỆNH>` — phải thay bằng `STATUS`, `SET_ALARM`, `LIST_ALARMS`, …

### Lệnh ví dụ (một dòng — dùng được trên Windows CMD)

**Xem trạng thái**
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

**Đặt báo 7:30 — nhãn "Di hoc"**
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.SET_ALARM -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei hour 7 --ei minute 30 --es label "Di hoc"
```

**Danh sách báo thức**
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.LIST_ALARMS -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

**Tắt / xóa theo id** (đổi `1` thành id từ LIST_ALARMS)
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.DISABLE_ALARM -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei id 1
```
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.DELETE_ALARM -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei id 1
```

**Hẹn giờ 10 phút**
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.START_TIMER -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --el duration_ms 600000
```

**Hủy hẹn giờ**
```bat
adb shell am broadcast -a com.alarmclock.dongho.action.CANCEL_TIMER -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

### Ý nghĩa tham số

| Cờ | Nghĩa |
|----|--------|
| `--ei tên 123` | Số nguyên (hour, minute, id, repeat) |
| `--el tên 600000` | Số long (duration_ms) |
| `--es tên "chữ"` | Chuỗi (label) |

### Kết quả trên terminal

```text
Broadcast completed: result=0, data="{...}"
```

| result | Ý nghĩa |
|--------|---------|
| 0 | Thành công |
| 1 | Thiếu / sai tham số |
| 2 | ADB Control đang **tắt** trong Cài đặt |

Sau khi xong, có thể tắt USB debugging.

---

## What’s New 4.52.10

- Sửa tải và xác minh APK khi cập nhật trong app.
- Từ chối trang HTML giả làm file APK.
- `update.json` công khai + link APK trên GitHub Releases.
- Chuông ổn định hơn; ADB Control; trang privacy đa ngôn ngữ.
- Material 3 âm lượng; i18n.

---

## Bảo mật (dev)

- **Không** đưa API key / mật khẩu keystore vào Git công khai.
- Máy dev dùng `local.properties` (đã gitignore):

```text
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=...
```

- GitHub Actions: Secrets cùng tên.
- **Giữ** keystore / chữ ký cũ để user cập nhật đè được.

---

## Liên hệ

- vn812013@gmail.com  
- vn797077@gmail.com  

## Chính sách quyền riêng tư

https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html  

(Trang tự theo ngôn ngữ trình duyệt.)
