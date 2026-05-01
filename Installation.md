# Cài đặt

Lịch Việt PWA chạy hoàn toàn trên trình duyệt — bạn có thể dùng online ngay, hoặc cài như app native lên điện thoại.

---

## 1. Dùng online (nhanh nhất)

Mở link này trên bất kỳ trình duyệt modern nào:

**https://bao-vn.github.io/lich-viet-pwa/**

App hoạt động đầy đủ ngay lập tức. Tất cả sự kiện bạn tạo sẽ được lưu trong `localStorage` của trình duyệt đó.

> ⚠️ Nếu bạn xoá browser data hoặc chuyển thiết bị, sự kiện sẽ mất. Dùng tính năng **Export `.ics`** trong Settings để backup định kỳ.

---

## 2. Cài như app trên Android

1. Mở https://bao-vn.github.io/lich-viet-pwa/ trong **Chrome** (hoặc Edge)
2. Tap menu ⋮ ở góc trên bên phải
3. Chọn **Add to Home screen** (hoặc **Install app**)
4. Xác nhận tên app → app xuất hiện trên home screen

Khi mở từ home screen:
- App chạy **fullscreen** không có thanh địa chỉ
- Hoạt động **offline** sau lần load đầu (nhờ Service Worker cache)
- Có thể bật **notifications** để nhắc sự kiện

---

## 3. Cài như app trên iPhone / iPad (iOS 16.4+)

1. Mở link trên trong **Safari** (phải Safari — không phải Chrome iOS)
2. Tap nút **Share** ở thanh dưới (hình vuông có mũi tên lên)
3. Scroll xuống → chọn **Add to Home Screen**
4. Tap **Add** → icon xuất hiện trên home screen

> ℹ️ **Bắt buộc phải Add to Home Screen** nếu bạn muốn dùng **notifications** trên iOS. Safari trong tab thường không cấp permission cho Web Notifications.

### Yêu cầu:
- iOS 16.4 trở lên (để có Web Push Notifications)
- Mở app từ icon trên home screen (không phải từ Safari)

---

## 4. Self-host / chạy local

Vì app là single-file HTML, không có build step:

```bash
# Clone repo
git clone https://github.com/bao-vn/lich-viet-pwa.git
cd lich-viet-pwa

# Cách 1: mở trực tiếp trong browser
open index.html

# Cách 2: serve qua HTTP local (recommended — để Service Worker hoạt động)
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

### Deploy lên hosting tĩnh

Upload 1 file `index.html` lên bất kỳ static hosting nào:

- **GitHub Pages** — push vào branch `gh-pages`, bật trong Settings → Pages
- **Netlify** — drag-drop file `index.html` vào dashboard
- **Cloudflare Pages** — connect repo → deploy command để trống
- **Vercel** — `vercel deploy` trong thư mục chứa `index.html`

Không cần cấu hình build, không cần env variables, không cần backend.

---

## 5. Yêu cầu trình duyệt

| Trình duyệt | Phiên bản tối thiểu | Ghi chú |
|---|---|---|
| Chrome / Edge | 90+ | Hỗ trợ đầy đủ (PWA + Notifications) |
| Safari (macOS) | 15+ | Hỗ trợ đầy đủ |
| Safari (iOS) | 16.4+ | Notifications cần Add to Home Screen |
| Firefox | 90+ | Hỗ trợ tốt; Web Push hoạt động |
| Samsung Internet | 14+ | Hỗ trợ đầy đủ |

> ⚠️ Không chạy được trên Internet Explorer — app dùng ES2020+ features (optional chaining, nullish coalescing).

---

## 6. Migration từ bản cũ

Nếu bạn đã dùng phiên bản cũ (schema `_v1`), **không cần làm gì** — lần load đầu tiên sau upgrade, app tự động migrate `lichviet_events_v1` → `lichviet_events_v2`.

Dead data `lichviet_gcal_v1` (từ bản cũ có Google Calendar sync) có thể xoá thủ công trong DevTools → Application → Local Storage nếu bạn muốn dọn sạch.

---

## Bước tiếp theo

- 🧭 **[Các tính năng](Features)** — khám phá đầy đủ tính năng
- ❓ **[FAQ](FAQ)** — gặp vấn đề? Check FAQ
