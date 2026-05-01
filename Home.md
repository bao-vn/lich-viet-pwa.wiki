# Lịch Việt PWA — Wiki

> Lịch âm dương Việt Nam dạng Progressive Web App. Chạy 100% trên trình duyệt, cài như app, không cần backend.

**🔗 Live app:** https://bao-vn.github.io/lich-viet-pwa/
**📦 Source:** https://github.com/bao-vn/lich-viet-pwa

---

<p align="center">
  <img src="images/mobile-month.png" alt="Month view on mobile" width="320"/>
  &nbsp;&nbsp;
  <img src="images/mobile-week.png" alt="Week view on mobile" width="320"/>
</p>

---

## Điểm khác biệt

| | |
|---|---|
| 🇻🇳 **Múi giờ UTC+7** | Tính âm lịch theo kinh tuyến 105°Đ (Hà Nội) — không phải UTC+8 như phần lớn thư viện online. Kết quả khớp tuyệt đối với lịch blốc in ấn tại Việt Nam. |
| 📐 **Thuật toán thiên văn chuẩn** | Hồ Ngọc Đức / Jean Meeus (*Astronomical Algorithms*, 1998). Đã validate 1960–2099 (**51,135 ngày, 0 lỗi**). |
| 📦 **Single-file HTML (~110 KB)** | Không build step, không framework, không dependencies. Clone về mở là chạy. |
| 🔒 **100% client-side** | Tất cả dữ liệu sự kiện lưu trong `localStorage`. Không tracking, không analytics, không gửi data ra ngoài. |
| 📱 **Cài như app thật** | PWA installable trên Android (Add to Home screen) và iOS 16.4+ (Share → Add to Home Screen). |

---

## Bắt đầu nhanh

- 👉 **[Hướng dẫn cài đặt](Installation)** — Cài trên Android, iOS, hoặc self-host
- 🧭 **[Các tính năng](Features)** — Month/Week view, events, notifications, ICS
- 🏗️ **[Kiến trúc](Architecture)** — 10 JS modules, data schema, thuật toán
- ❓ **[FAQ](FAQ)** — Giới hạn đã biết, privacy, troubleshooting
- 🗺️ **[Roadmap](Roadmap)** — Đã có gì, sắp có gì

---

## Tại sao dự án này tồn tại

Hầu hết các ứng dụng lịch quốc tế (Google Calendar, Apple Calendar, Outlook) không hỗ trợ âm lịch Việt Nam đúng chuẩn. Các thư viện âm lịch phổ biến thường tính theo múi giờ Trung Quốc (UTC+8), dẫn đến lệch 1 ngày ở các ngày ranh giới tháng — sai với lịch blốc in ấn mà người Việt dùng hàng ngày.

Lịch Việt PWA giải quyết bài toán này bằng cách port thuật toán của **Hồ Ngọc Đức** (dựa trên nền tảng Jean Meeus) sang JavaScript thuần, tính toàn bộ lịch âm theo **UTC+7**. Kết quả: ngày Tết, ngày Rằm, ngày giỗ hiển thị chính xác — không sai lệch với lịch truyền thống.

Ngoài ra, app hỗ trợ **sự kiện lặp lại theo âm lịch** (giỗ ông bà, Tết, rằm, Phật Đản, Vu Lan…) — điều mà Google Calendar và Apple Calendar không làm được native.

---

## Ảnh chụp màn hình

### Điện thoại (Compact · iPhone 14)

| Month view | Week view | Chi tiết ngày |
|---|---|---|
| ![Month view](images/mobile-month.png) | ![Week view](images/mobile-week.png) | ![Day sheet](images/mobile-day-sheet.png) |
| Lưới 7 cột, số âm + can chi + chấm màu Hoàng/Hắc Đạo | Editorial row-per-day layout, số ngày Playfair | Bottom sheet chi tiết, thêm/sửa sự kiện |

| Tìm kiếm | Cài đặt | Import ICS |
|---|---|---|
| ![Search](images/mobile-search.png) | ![Settings](images/mobile-settings.png) | ![Import](images/mobile-import.png) |
| Dương ↔ âm hai chiều | Toggle hiển thị, notifications, data | Wizard 5 bước, hỗ trợ RRULE |

### Desktop (Expanded · 1280×800)

![Desktop month view](images/desktop-month.png)

App tự động mở rộng ở viewport ≥ 905px: center layout 1080px, spacing rộng hơn, sheets dạng modal center.

---

## Credits

- **Thuật toán âm lịch:** [Hồ Ngọc Đức](https://honguyenviet.com/amlich/calrules.html) — port từ code JavaScript gốc
- **Nền tảng khoa học:** Jean Meeus, *Astronomical Algorithms*, Willmann-Bell, 1998
- **Phát triển:** [Bao Vo](https://github.com/bao-vn)
- **License:** MIT

---

*Lịch Việt PWA — một nỗ lực giữ gìn lịch truyền thống Việt Nam trong thời đại số. 🇻🇳*
