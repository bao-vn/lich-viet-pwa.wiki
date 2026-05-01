# Roadmap

Trạng thái phát triển Lịch Việt PWA.

**Cập nhật lần cuối:** 2026-05-01

---

## ✅ Đã hoàn thành (MVP)

- [x] Thuật toán Hồ Ngọc Đức (UTC+7) — validated 1960–2099, 0 lỗi
- [x] Month view (lưới 7 cột với số âm + can chi)
- [x] Week view (editorial row-per-day layout)
- [x] Can Chi ngày / năm
- [x] Hoàng Đạo / Hắc Đạo
- [x] Ngày lễ âm lịch (13 lễ) + dương lịch (5 lễ)
- [x] Tháng nhuận với label `⁺`
- [x] Events management (tạo / sửa / xoá)
- [x] Repeat events — **Weekly / Yearly dương / Yearly âm** ⭐
- [x] Exception cho event trong chuỗi lặp
- [x] Local notifications — 2-tier (open-trigger + in-session)
- [x] Snooze 10 phút
- [x] Import `.ics` với RRULE expansion + dedup
- [x] Export `.ics` kèm ngày âm lịch
- [x] Tìm kiếm Dương ↔ Âm hai chiều
- [x] Quote Thứ Hai (50 câu, deterministic)
- [x] Responsive Material Design 3 (Compact / Medium / Expanded)
- [x] PWA installable (Android + iOS 16.4+)
- [x] Offline support (Service Worker cache-first)
- [x] 100% client-side, zero backend

---

## 🚧 Ưu tiên cao (đang cân nhắc cho release kế tiếp)

### 🌙 Dark mode
Toggle sáng/tối qua `@media (prefers-color-scheme)` + manual override trong settings.
Effort: ~1 ngày. Cần re-tune color tokens cho contrast AA.

### 🌾 Tiết khí (24 solar terms)
Lập xuân, Lập hạ, Đông chí, Hạ chí, … tính từ `sunLong()` đã có sẵn.
Effort: ~0.5 ngày. Chỉ thêm lookup table + render trong day sheet.

### 🕐 Giờ Hoàng Đạo (12 giờ)
Hiển thị 12 giờ trong ngày, mark giờ tốt/xấu. Thêm vào day sheet.
Effort: ~1 ngày.

### 🐛 Fix modal too large trên phone nhỏ
Xem `screenshot issues/Modal too large.png` + `test_modal_iphone_se.png`.
Effort: ~2h. Cần rework constraints cho viewport < 375px.

---

## 📅 Ưu tiên trung bình

### 🔁 Smarter notifications
- Grouping notifications theo ngày (thay vì fire riêng lẻ)
- Quiet hours (không fire 22:00–07:00)
- Rich notifications với event preview

### 🎨 Theming
- Custom accent color trong settings
- Font size toggle (S / M / L)

### 📊 Year view
- 12 tháng thu nhỏ trên 1 màn hình
- Click tháng → mở Month view

### 📆 Agenda view
- List events sắp tới, group theo ngày
- Swipe để xoá

---

## 🔮 Dài hạn / cần thiết kế kỹ

### ☁️ Multi-device sync
**Requires backend.** Options:
- Supabase (PostgreSQL + Auth) — dễ setup, free tier đủ
- Firebase — cũng đủ, nhưng vendor lock-in mạnh hơn
- Self-hosted CouchDB — nếu user muốn zero-trust

Trade-off: mất tính chất "100% offline, 100% client-side" của MVP. Cần flag toggle: dùng cloud hay ở local.

### 🔔 Web Push server
Để fix limitation "notifications chỉ fire khi app còn mở".
**Requires backend** — VAPID keys + push endpoint.
Sẽ đi kèm với Multi-device sync.

### 📦 Android APK via Capacitor
Đóng gói HTML → APK → upload Play Store.
- Capacitor shell + GitHub Actions build
- Cần signing key cho Play Store
- Giải quyết được limitation "iOS notifications cần add-to-home-screen" một phần (Android side)

### 🍎 iOS App Store
Tương tự Capacitor. Cần Apple Developer account ($99/year).

---

## ❌ Không làm (và tại sao)

### Framework rewrite (React / Vue / Svelte)
**Không.** Zero-dep policy + single-file distribution là feature, không phải bug. Thêm framework = build step = không còn "clone về mở là chạy".

### TypeScript
**Không.** Cùng lý do trên — cần compile step. File hiện tại ~3,200 dòng JS vẫn maintain được dễ.

### Server-side rendering
**Không.** App 100% interactive calendar — SSR không có lợi ích gì, chỉ thêm complexity.

### AI chatbot trong app
**Không.** Out of scope. Có người muốn "hỏi AI về ngày tốt" nhưng đó là feature app khác.

---

## Cách contribute

Thấy feature nào muốn làm?

1. Mở issue trên https://github.com/bao-vn/lich-viet-pwa/issues để thảo luận trước
2. Fork repo, edit `index.html`
3. Test manual trên Chrome + Safari iOS
4. Mở PR

Không có framework, không có build → barrier to entry rất thấp. Chỉ cần đọc được JavaScript là đủ.

---

Xem thêm: [Features](Features) · [Architecture](Architecture) · [FAQ](FAQ)
