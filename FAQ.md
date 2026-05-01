# FAQ

Câu hỏi thường gặp về Lịch Việt PWA.

---

## Âm lịch & thuật toán

### Tại sao ngày âm trong app khớp chính xác với lịch blốc in ấn?

Vì app tính âm lịch theo **múi giờ UTC+7 (kinh tuyến 105°Đ — Hà Nội)**, đúng chuẩn lịch truyền thống Việt Nam.

Nhiều thư viện online dùng **UTC+8** (múi giờ Trung Quốc) và cho kết quả sai ở ngày ranh giới tháng. Ví dụ: ngày Sóc (mồng 1 âm) có thể rơi vào lúc 23:30 UTC+7 = 00:30 UTC+8 ngày hôm sau → hai hệ cho ra hai ngày khác nhau.

### Thuật toán có chính xác 100% không?

Đã validate toàn bộ **1960–2099** (51,135 ngày) với reference data từ trang Hồ Ngọc Đức — **0 lỗi**.

Ngoài phạm vi này (trước 1960 hoặc sau 2099) kết quả **có thể sai** vì thuật toán dựa vào công thức xấp xỉ của Jean Meeus, sai số tích luỹ khi ra ngoài range.

### App có hiển thị tiết khí (24 solar terms) không?

Chưa. Có trong roadmap. Thuật toán `sunLong()` đã sẵn — chỉ cần thêm lookup table là xong. Xem [Roadmap](Roadmap).

### App có giờ Hoàng Đạo (12 giờ trong ngày) không?

Chưa. Có trong roadmap.

---

## Notifications

### Notifications không bắn trên iPhone

Check list:
1. iOS phải **16.4 trở lên** (Web Push chỉ có từ 16.4)
2. Phải **Add to Home Screen** — mở từ Safari tab thường không có permission
3. Mở app từ **icon trên home screen** (không phải từ Safari)
4. Settings → bật thông báo → cấp permission khi Safari hỏi
5. iOS Settings → Notifications → Lịch Việt → bật

### Notifications không bắn trên Android

Check list:
1. Chrome phải cho phép notifications cho app
2. Settings → Apps → Lịch Việt → Notifications → enabled
3. Battery optimization có thể kill Service Worker — disable battery optimization cho Chrome/PWA
4. Nếu dùng browser tab thường: phải để tab mở, nếu không Service Worker idle

### Tại sao notifications chỉ bắn khi mở app?

Vì app dùng **local notifications** (không qua push server). Khi browser đóng lâu → Service Worker bị OS kill → timer mất.

Giải pháp hiện tại: **open-trigger catch-up** — mở app thấy có events gần → show notification tổng hợp ngay. Acceptable cho use case calendar cá nhân.

Giải pháp chuẩn (roadmap phase 2): cần **Web Push server** + backend → đi kèm auth, persistence, tăng độ phức tạp đáng kể.

### Notifications có bị duplicate không?

Không. In-session scheduler check `notifiedEventIds` set trước khi fire → mỗi event chỉ fire 1 lần per session.

Nếu bạn thấy duplicate: có thể do reload app trong session. Tạm thời chấp nhận — ưu tiên "được bắn" hơn "không miss".

---

## Data & Privacy

### Data của tôi lưu ở đâu?

Trong `localStorage` của trình duyệt, trên thiết bị của bạn. **Không** gửi đi đâu cả.

```
localStorage key               Nội dung
─────────────────────────      ────────────────────────────────
lichviet_events_v2             Events + recurring rules
lichviet_settings_v1           Display toggles + notif config + viewMode
lichviet_gcal_v1               ⚠️ Deprecated, không đọc (clear được)
```

### Mất data khi nào?

- Xoá browser data / site data
- Uninstall PWA (Android)
- Clear Safari data (iOS)
- Chuyển sang thiết bị khác (data KHÔNG sync)

**Backup:** Dùng Settings → **📤 Xuất file .ics** định kỳ. File `.ics` import lại được vào app (hoặc vào Google/Apple Calendar).

### Có analytics / tracking không?

**Không.** Zero tracking, zero analytics, zero cookies, zero third-party scripts (ngoài Google Fonts CSS cho Playfair Display + Quicksand).

Nếu bạn paranoid về Google Fonts: tải font về serve local → sửa 1 `@import` trong `<style>`.

### App có cần internet không?

Lần đầu mở: **có** (để load HTML + Service Worker + Google Fonts).
Sau đó: **không** — app chạy offline hoàn toàn nhờ Service Worker cache.

---

## ICS Import / Export

### Import ICS bị lỗi "Không parse được"

Các nguyên nhân phổ biến:
1. File không phải `.ics` chuẩn (corrupt, hoặc file khác rename)
2. File quá lớn (>5MB) → parser treo. Split bớt hoặc dùng sub-calendar.
3. Encoding không phải UTF-8 → convert sang UTF-8 trước (Google Calendar export mặc định UTF-8)
4. File zip từ Google Calendar chưa giải nén → unzip rồi chọn file `.ics` bên trong

### Event lặp trong ICS chỉ import 1 ngày?

Check event có `RRULE` không. Nếu chưa có RRULE → đó là single event trong nguồn export. Parser chỉ expand khi có RRULE.

Ngoài ra parser giới hạn **52 occurrences** để tránh infinite loop với `FREQ=DAILY` không có UNTIL.

### Export ICS không có ngày âm?

Check lại — description của event có kèm dòng "Âm lịch: …". Nếu import vào Google Calendar mà không thấy → GCal có thể strip description. Mở event detail để xem.

### Event âm lịch có import đúng sang Google Calendar không?

**Không** theo nghĩa "tự lặp lại theo âm lịch" — vì Google Calendar không hiểu âm lịch.

Trick: app expand sẵn các occurrence ra ngày dương cụ thể khi export. GCal nhận được ~20 occurrence ngày dương → hiển thị đúng nhưng không "recurring" trong UI GCal.

---

## Responsive & UI

### App trên iPad bị stretched?

Ở viewport ≥ 905px (Expanded), app center với max-width 1080px — khoảng trống hai bên là intentional (đọc dài 100% width trên iPad landscape không comfortable).

### Modal quá to trên màn hình nhỏ?

Known issue — xem `screenshot issues/Modal too large.png` trong repo. Sẽ fix trong bản update kế tiếp.

### Dark mode?

Chưa có. Có trong roadmap — cần redefine CSS variables theo `@media (prefers-color-scheme: dark)`.

---

## Contributing

### Làm sao để fork và sửa?

```bash
git clone https://github.com/bao-vn/lich-viet-pwa.git
cd lich-viet-pwa
# Edit index.html bằng editor bất kỳ
open index.html   # test luôn trong browser
```

Không có build step → save file là test được.

### PR nên nhắm vào file nào?

`index.html` (= `lich-viet-pwa.html` trong dev). Tất cả code trong đó.

### Có convention gì không?

- Giữ file size dưới **150 KB** uncompressed (hiện ~110 KB)
- Không add dependencies (giữ zero-dep policy)
- Module boundaries rõ ràng bằng comment `// MODULE N: TÊN`
- CSS variables cho màu, không hardcode hex trong class rules

---

## Known limitations

| Limitation | Workaround |
|---|---|
| Phạm vi năm 1960–2099 | Không — đây là limit của thuật toán |
| Notifications chỉ fire khi app còn active | Open-trigger catch-up khi mở app |
| Không sync multi-device | Export `.ics` → import lại trên device khác (manual) |
| iOS notifications cần PWA install | Add to Home Screen là prerequisite cho iOS 16.4+ |
| Modal có thể quá to trên phone nhỏ (iPhone SE) | Đang fix |
| Google Calendar không hiểu recurring âm lịch | App expand sẵn ra ngày dương khi export |

---

## Còn câu hỏi?

Mở issue trên GitHub: https://github.com/bao-vn/lich-viet-pwa/issues
