> **Repo công khai (web + tài liệu):** [Alarm-Challenge-App-Web](https://github.com/3hbin/Alarm-Challenge-App-Web)  
> Chỉ chứa trang web (`privacy.html` / `index.html`) và README. **Không** chứa mã nguồn Android, keystore hay giá trị API key thật (chỉ tên biến với `...`).  
> Mã nguồn Android: private tại [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp).

# Báo thức Challenge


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

App đồng hồ báo thức cho điện thoại Android.

Package: `com.alarmclock.dongho`  
Phiên bản: **4.52.06** (versionCode 45206)

Tải app: https://apkpure.com/p/com.alarmclock.dongho  
Mã nguồn: https://github.com/3hbin/AlarmClockApp

## App làm được gì

- Đặt báo thức, lặp lại, báo lại, ghi chú và chọn màu.
- Kêu đúng giờ khi khóa màn hình.
- Chọn chuông của máy, hoặc chọn chuông yêu thích trong app.
- Có nhạc ru ngủ, giờ đi ngủ và đếm ngược.
- Có thử thách khi tắt chuông, nếu bạn bật.
- Có thể đăng nhập Google để lưu bản sao báo thức, khóa API Gemini và lịch sử chat.
- Chat AI: hiệu ứng gõ chữ, nút Dừng, tin nhắn bo góc, sao chép / thích / chia sẻ, định dạng đậm-nghiêng-công thức.
- Đặt báo thức bằng chat nhận nhiều kiểu giờ (6:07, 6h07, 6 giờ 7…) và luôn thêm báo mới, không đè báo cũ.

## Cách cài

1. Tải file APK.
2. Mở file và bấm cài.
3. Cho phép thông báo và báo thức đúng giờ.
4. Vào cài đặt pin, chọn không tối ưu hóa app này.

## Liên hệ

Nếu cần hỗ trợ hoặc muốn hỏi về quyền riêng tư, gửi email:

- vn812013@gmail.com
- vn797077@gmail.com

## Chính sách quyền riêng tư

Xem file `privacy.html` hoặc trang: https://3hbin.github.io/Alarm-Challenge-App-Web/privacy.html

## Bảo mật & GitHub Secrets (bắt buộc khi public)

API key và mật khẩu ký APK **không** được hard-code trong source công khai.

1. Tạo file `local.properties` (đã gitignore) trên máy dev:
```
SPOTIFY_CLIENT_ID=...
YOUTUBE_API_KEY=...
WEATHER_API_KEY=...
KEYSTORE_PASSWORD=...
KEY_PASSWORD=...
KEY_ALIAS=alarmclock
sdk.dir=/path/to/Android/sdk
```

2. GitHub → Settings → Secrets and variables → Actions, thêm cùng tên:
- SPOTIFY_CLIENT_ID
- YOUTUBE_API_KEY
- WEATHER_API_KEY
- KEYSTORE_PASSWORD
- KEY_PASSWORD
- KEY_ALIAS (thường là alarmclock)

3. File `app/release.keystore` giữ nguyên chữ ký để cập nhật APK đã phát hành. Không tạo keystore mới.


## Cập nhật trong app khi repo Android private

Repo mã nguồn Android **private** nên `api.github.com/repos/3hbin/AlarmClockApp/releases` **không** còn dùng được cho máy người dùng.

App đọc file công khai:

- https://3hbin.github.io/Alarm-Challenge-App-Web/update.json  
- hoặc https://raw.githubusercontent.com/3hbin/Alarm-Challenge-App-Web/main/update.json  

Mỗi lần phát hành APK mới, sửa `update.json` trên repo **web** này:

```json
{
  "versionName": "4.52.07",
  "versionCode": 45207,
  "versionTitle": "...",
  "releaseDate": "2026-12-02",
  "changelog": ["..."],
  "apkUrl": "https://…link-tải-APK-công-khai…",
  "sha256": "...",
  "mandatory": false
}
```

`apkUrl` phải là link **công khai** (APKPure, GitHub Releases của repo web, CDN…). Không trỏ vào asset private của repo Android.


## Cập nhật trong ứng dụng

Ứng dụng kiểm tra **GitHub Releases** (`3hbin/AlarmClockApp`) và tải APK **trực tiếp trong app** (không mở APKPure / trình duyệt).

Có thể đính kèm file `update.json` vào release:

```json
{
  "versionName": "4.52.06",
  "versionCode": 45206,
  "versionTitle": "Challenge Evolution",
  "releaseDate": "2026-11-29",
  "changelog": ["Cải thiện thử thách", "Sửa QR Challenge"],
  "apkUrl": "https://github.com/3hbin/AlarmClockApp/releases/download/v4.52.06/app-release.apk",
  "sha256": "…",
  "mandatory": false
}
```

Nếu không có `update.json`, app lấy APK asset (`.apk`) và changelog từ body của release.

## Giao diện ngang (Landscape)

Ứng dụng có `res/layout-land/` cho các màn hình chính:

- Màn hình chính (2 cột)
- Báo thức đang reo (nội dung | nút)
- Face / QR Challenge (camera | điều khiển)
- Thêm/sửa báo thức, Hẹn giờ, Đồng hồ thế giới, Cài đặt, Ngủ, Bấm giờ

Xoay máy sẽ tải layout phù hợp; portrait giữ nguyên thiết kế cũ.

## Thời tiết TTS + Smart Battery

- **Thông báo thời tiết bằng giọng nói**: bật bằng long-press nút Thời tiết trong Tính năng, hoặc long-press dòng “Đang ở nhà” trong Cài đặt. Dùng WorkManager (~mỗi giờ), ưu tiên tiếng Việt, chỉ trong khung giờ 7h–22h (mặc định).
- **Smart Battery**: `BatteryStateManager` — khi không có báo thức/timer thì dừng KeepAlive FGS; khi có báo thức dùng AlarmManager + KeepAlive. Không giữ WakeLock 24/7.


## ADB Control

Điều khiển báo thức / hẹn giờ / bấm giờ qua **Android Debug Bridge** (máy tính + USB hoặc Wi‑Fi debugging).

### Điều kiện

- Cài app `com.alarmclock.dongho`
- Bật **USB debugging** (hoặc Wireless debugging) trên điện thoại
- Cài [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) trên máy tính
- **Bản debug:** ADB Control luôn bật  
- **Bản release:** mặc định **tắt**. Chỉ xử lý lệnh khi đã bật cờ `adb_control_enabled` trong app (không tự bật từ ADB trên release vì lý do bảo mật)

### Bật USB debugging

1. Cài đặt → Giới thiệu điện thoại → bấm **Số bản dựng** 7 lần  
2. Cài đặt → Tùy chọn nhà phát triển → bật **USB debugging**

### Cài Platform Tools

- **Windows:** tải zip Platform Tools, giải nén, mở CMD trong thư mục đó (hoặc thêm vào PATH)  
- **macOS / Linux:** tải zip hoặc `brew install android-platform-tools` / gói distro tương đương

### Kết nối & kiểm tra

```bash
adb devices
```

Máy phải hiện `device` (không phải `unauthorized` — chấp nhận hộp thoại trên điện thoại).

### Component (bắt buộc trong lệnh)

```text
com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

### Kết quả

Mỗi lệnh trả về trong terminal dạng:

```text
Broadcast completed: result=<mã>, data="<JSON>"
```

| result | Ý nghĩa |
|--------|---------|
| 0 | Thành công |
| 1 | Tham số sai / thiếu |
| 2 | ADB Control bị tắt |
| 3 | Không tìm thấy báo thức |
| 4 | Lỗi nội bộ |

### Bảng lệnh

| Action | Tham số | Mô tả |
|--------|---------|--------|
| `…action.STATUS` | — | Phiên bản, số báo thức, trạng thái ADB Control |
| `…action.SET_ALARM` | `hour`, `minute`, optional `label`, `repeat`, `snooze_minutes`, `enabled` | Đặt báo thức |
| `…action.LIST_ALARMS` | — | Liệt kê báo thức (JSON) |
| `…action.ENABLE_ALARM` | `id` | Bật báo thức |
| `…action.DISABLE_ALARM` | `id` | Tắt báo thức |
| `…action.DELETE_ALARM` | `id` | Xóa báo thức |
| `…action.EDIT_ALARM` | `id` + field cần sửa | Sửa giờ / nhãn / lặp / snooze |
| `…action.SET_SNOOZE` | `id`, `snooze_minutes` | Đặt phút báo lại |
| `…action.START_TIMER` | `duration_ms` hoặc `duration_sec` | Bắt đầu đếm ngược |
| `…action.PAUSE_TIMER` | — | Tạm dừng hẹn giờ |
| `…action.RESUME_TIMER` | — | Tiếp tục hẹn giờ |
| `…action.CANCEL_TIMER` | — | Hủy hẹn giờ |
| `…action.TIMER_STATUS` | — | Gửi query tick (xem notification) |
| `…action.START_STOPWATCH` | — | Bắt đầu bấm giờ |
| `…action.PAUSE_STOPWATCH` | — | Tạm dừng bấm giờ |
| `…action.RESET_STOPWATCH` | — | Đặt lại bấm giờ |
| `…action.OPEN_SETTINGS` | — | Mở Cài đặt |
| `…action.OPEN_LANGUAGE` | — | Mở Cài đặt (chọn ngôn ngữ) |
| `…action.DISABLE_CONTROL` | — | Tắt ADB Control (release) |

`repeat`: `0` = một lần, `1` = hàng ngày, `2` = T2–T6, `3` = hàng năm.

### Ví dụ

**Trạng thái**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.STATUS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

**Đặt báo 7:30**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.SET_ALARM \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver \
  --ei hour 7 --ei minute 30 --es label "Di hoc" --ei repeat 1
```

**Danh sách**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.LIST_ALARMS \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

**Tắt / xóa theo id**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.DISABLE_ALARM \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei id 1

adb shell am broadcast -a com.alarmclock.dongho.action.DELETE_ALARM \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver --ei id 1
```

**Hẹn giờ 10 phút**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.START_TIMER \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver \
  --el duration_ms 600000
```

**Hủy hẹn giờ**

```bash
adb shell am broadcast -a com.alarmclock.dongho.action.CANCEL_TIMER \
  -n com.alarmclock.dongho/com.example.alarmclock.AdbCommandReceiver
```

### Lỗi thường gặp

- `ADB_CONTROL_DISABLED` → dùng bản debug, hoặc bật cờ control trên bản có UI / debug  
- `MISSING_ID` / `INVALID_TIME` → kiểm tra `--ei`  
- `NOT_FOUND` → `LIST_ALARMS` lấy đúng `id`

### Ngắt kết nối

```bash
adb kill-server
```

Rút USB hoặc tắt Wireless debugging trên điện thoại khi không dùng.

### Bảo mật

- Receiver có `exported=true` để shell gọi được nhưng **từ chối** lệnh nếu không phải debug và chưa bật control.  
- Không trả PIN / token / mật khẩu trong `resultData`.  
- Không dùng ADB Control để bỏ qua thử thách QR/Face khi chuông đang reo (không có action dismiss ring).

