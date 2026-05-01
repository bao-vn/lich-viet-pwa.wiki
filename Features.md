# Tính năng

Tài liệu chi tiết tất cả tính năng của Lịch Việt PWA, có ảnh minh hoạ.

---

## 1. Lịch âm dương

### Hiển thị đồng thời
- Dương lịch (ngày/tháng/năm Tây)
- Âm lịch (ngày/tháng âm, có đánh dấu tháng nhuận `⁺`)
- **Can Chi ngày** (Giáp Tý, Ất Sửu, …) và **Can Chi năm** (Bính Tuất 🐶)
- **Hoàng Đạo / Hắc Đạo** — chấm xanh/đỏ nhỏ trên mỗi ngày

### Ngày lễ

**Âm lịch:**
Tết Nguyên Đán (Mồng 1–3), Rằm Tháng Giêng (Nguyên Tiêu), Giỗ Tổ Hùng Vương, Phật Đản, Tết Đoan Ngọ, Thất Tịch, Lễ Vu Lan, Tết Trung Thu, Tết Trùng Cửu, Tết Trùng Thập, Ông Táo về Trời, Giao Thừa.

**Dương lịch:**
Tết Dương, Ngày Giải Phóng 30/4, Quốc tế Lao động 1/5, Quốc Khánh 2/9, Giáng Sinh 25/12.

### Tháng nhuận

Tháng nhuận (leap month) được đánh dấu rõ ràng:
- Label `⁺` trên lưới lịch
- Từ "Nhuận" trong sheet chi tiết
- Algorithm đã test với chu kỳ Meton: **52 tháng nhuận trong 140 năm (1960–2099)** ✅

---

## 2. View modes

### 📅 Month view

<img src="images/mobile-month.png" alt="Month view" width="320"/>

Lưới 7 cột truyền thống:
- Mỗi ô ngày show: số dương (trên), số âm (dưới), can chi, chấm Hoàng/Hắc Đạo
- Ngày có sự kiện: chấm accent bên dưới
- Ngày lễ: icon + tên lễ
- Quote Thứ Hai: icon 💡 nhỏ trên ô Thứ Hai

### 📆 Week view

<img src="images/mobile-week.png" alt="Week view" width="320"/>

Editorial row-per-day layout, tối ưu cho phone:
- Số ngày lớn (Playfair Display)
- Lunar date viết thành chữ ("Hai Tư" thay vì "24")
- Can Chi đầy đủ
- Hoàng Đạo / Hắc Đạo badge
- Events hiển thị dạng list có time

### 🔄 Toggle

Nút **THÁNG / TUẦN** ở header, chuyển instant. Lựa chọn được lưu trong `lichviet_settings_v1.viewMode` → lần mở sau giữ nguyên view.

---

## 3. Events management

<img src="images/mobile-day-sheet.png" alt="Day sheet with event form" width="320"/>

Click vào ô ngày bất kỳ → mở **bottom sheet** hiển thị:
- Chi tiết ngày dương/âm/can chi/hoàng đạo
- Danh sách events trong ngày
- Form thêm event mới
- **Quote Thứ Hai** (nếu là Thứ Hai) — 50 danh ngôn xoay vòng deterministic

### Tạo event

| Trường | Bắt buộc? | Ví dụ |
|---|---|---|
| Tên | ✅ | "Họp team", "Sinh nhật mẹ" |
| Giờ | ❌ | `08:30` hoặc để trống (all-day) |
| Ghi chú | ❌ | "Phòng họp 3A" |
| Lặp lại | ❌ | Không lặp / Tuần / Năm dương / Năm âm |

### Repeat events — 3 loại

| Loại | Dùng cho | Ví dụ |
|---|---|---|
| **Hàng tuần** | Họp định kỳ, lớp học, tập gym | Yoga 6h sáng Thứ Tư |
| **Hàng năm (dương)** | Sinh nhật, kỷ niệm | 20/10, 8/3. Case 29/2 xử lý đúng (chuyển sang 28/2 ở năm thường) |
| **Hàng năm (âm)** ⭐ | Giỗ, Tết, rằm, Phật Đản | Giỗ ngoại 15/3 âm → hàng năm tính ra ngày dương đúng |

> 💡 **Yearly âm lịch** là USP của app. Google Calendar và Apple Calendar không làm được native — phải import từng sự kiện riêng lẻ qua ICS.

### Sửa / xoá event

Khi edit/xoá event thuộc chuỗi lặp, app hỏi:
- **Chỉ ngày này** — exception cho occurrence cụ thể
- **Cả chuỗi lặp** — áp dụng cho tất cả

---

## 4. Notifications (local scheduled)

2-tier architecture:

### Tier 1 — Open-trigger (khi mở app)
- 🔔 **Tổng hợp events sắp tới** — khi bạn mở app, notification summarize events ngày mai hoặc 3 ngày tới
- 📅 **All-day events** — nhắc lúc 20:00 hôm trước
- 🎉 **Ngày lễ lớn** — toggle riêng (Tết, Rằm, Giỗ Tổ…)

### Tier 2 — In-session (khi app đang mở)
- ⏰ **Event có giờ** — cấu hình nhắc trước `1h / 15m / 5m / 0m`
- 💤 **Snooze 10 phút** — action button trong notification

### Cấu hình

<img src="images/mobile-settings.png" alt="Settings with notifications" width="320"/>

Settings → **Bật thông báo** → cấp permission trình duyệt. Sau đó toggle từng loại notification.

---

## 5. Tìm kiếm (Dương ↔ Âm)

<img src="images/mobile-search.png" alt="Search sheet" width="320"/>

### Dương → Âm
Gõ ngày dương, app show ngày âm tương ứng.
```
1/1/2025        → 2/12/2024 âm (Giáp Thìn)
30/4/2026       → 14/3/2026 âm (Bính Ngọ)
2026-04-30      → 14/3/2026 âm
```

### Âm → Dương
Gõ ngày âm, app show ngày dương.
```
15/7 âm 2025    → 6/9/2025 dương
âm 15/7/2025    → 6/9/2025 dương
15 tháng 7 âm 2025 → 6/9/2025 dương
```

Hỗ trợ các format: `d/m/y`, `d-m-y`, `d/m`, cả tiếng Việt có dấu và không dấu.

---

## 6. Import / Export ICS

<img src="images/mobile-import.png" alt="Import ICS wizard" width="320"/>

### Export

Settings → **📤 Xuất file .ics**:
- Xuất toàn bộ user events + holidays (năm hiện tại ± 1 năm)
- Format: all-day events (`DTSTART;VALUE=DATE:YYYYMMDD`)
- Description: kèm ngày âm lịch tương ứng
- File: `lich-viet-<timestamp>.ics`

Import file này vào **Google Calendar / Apple Calendar / Outlook** để sync ngược lại.

### Import — 5-step wizard

Settings → **📥 Import từ Google Calendar (.ics)**:
1. Hướng dẫn export từ Google Calendar (5 bước)
2. File picker (hoặc kéo thả)
3. Preview danh sách events sẽ import
4. Confirm
5. Success / error summary

### Parser hỗ trợ

| Pattern RFC 5545 | Ví dụ | Xử lý |
|---|---|---|
| All-day | `DTSTART;VALUE=DATE:20260430` | Giữ nguyên ngày |
| UTC datetime | `DTSTART:20260501T020000Z` | Convert +7h → UTC+7 |
| TZID | `DTSTART;TZID=Asia/Ho_Chi_Minh:…` | Giữ nguyên giờ local |
| Recurring | `RRULE:FREQ=WEEKLY;COUNT=3` | Expand tối đa 52 occurrences |
| Line folding | Dòng tiếp nối bắt đầu bằng space | Unfold trước khi parse |
| Dedup | UID hoặc name + gcal flag | Bỏ qua nếu trùng |

---

## 7. Quote Thứ Hai

- **50 câu** — mix danh ngôn quốc tế + tục ngữ/ca dao Việt Nam
- **Deterministic seed:** `(year * 31 + dayOfYear) % 50` → cùng ngày Thứ Hai luôn ra cùng câu
- **Refresh button:** ↻ với animation fade, random offset 1–5 câu
- **Indicator:** icon 💡 nhỏ trên ô Thứ Hai trong lưới lịch

---

## 8. Responsive design (Material Design 3)

Ba breakpoints:

| Class | Width | Target | Layout |
|---|---|---|---|
| **Compact** | < 600px | Phone portrait | Header 2 rows, today-bar icon-only, row-per-day week view |
| **Medium** | ≥ 600px | Tablet / phone landscape | Single-row header, generous spacing |
| **Expanded** | ≥ 905px | Tablet landscape / laptop | App center 1080px, sheets modal center |

### Desktop view (Expanded)

![Desktop month view](images/desktop-month.png)

### Desktop week view

![Desktop week view](images/desktop-week.png)

---

## 9. Privacy & offline

- ❌ Không có tracking, không analytics, không cookies
- 📴 Offline hoàn toàn sau lần load đầu (Service Worker cache strategy: cache-first)
- 💾 100% dữ liệu trong `localStorage` của bạn
- 🚫 Không có backend, không gửi request ra ngoài (ngoài Google Fonts lần đầu)

Xem thêm: [Architecture](Architecture) · [FAQ](FAQ)
