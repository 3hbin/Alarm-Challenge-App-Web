# AlarmClockApp — Web (giao diện & tài liệu)

Repository **chỉ chứa giao diện web** (trang chính sách quyền riêng tư / landing) cho ứng dụng **Báo thức Challenge**.

- **Không** chứa mã nguồn Android  
- **Không** chứa backend  
- **Không** chứa API key, token, mật khẩu hay keystore  

Ứng dụng Android (private): [3hbin/AlarmClockApp](https://github.com/3hbin/AlarmClockApp) — chỉ chủ repo mới truy cập.

## Xem trước

Mở file `index.html` hoặc `privacy.html` bằng trình duyệt (double-click hoặc Live Server).

## GitHub Pages

1. Settings → Pages  
2. Source: **Deploy from a branch**  
3. Branch: `main`, folder: `/ (root)`  
4. Sau vài phút trang sẽ có dạng:  
   `https://<user>.github.io/AlarmClockApp-Web/`

Hoặc gắn custom domain trong Settings → Pages nếu cần.

## Cập nhật giao diện

1. Sửa `index.html` / `privacy.html` (CSS/JS đang nhúng trong HTML).  
2. Commit & push lên `main`.  
3. GitHub Pages tự cập nhật.

Không thêm file `.env`, keystore, APK, hay chuỗi bí mật vào repo này.

## Liên hệ

- vn812013@gmail.com  
- vn797077@gmail.com  

## Lưu ý bảo mật

Mọi gọi API có xác thực (thời tiết, nhạc, AI…) phải thực hiện **trên app Android hoặc backend riêng**, không nhúng key vào HTML/JavaScript công khai.
