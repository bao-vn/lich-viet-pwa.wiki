# Kiến trúc

Tài liệu kỹ thuật cho developer muốn đọc, sửa, hoặc fork dự án.

---

## Tổng quan

Lịch Việt PWA là **single-file HTML** (~110 KB, ~3,200 dòng). Không có build step, không có dependencies, không có package manager.

```
lich-viet-pwa.html (= index.html trên GitHub Pages)
├── <meta> PWA tags (theme-color, apple-mobile-web-app)
├── <script> Manifest inline (blob URL)
├── <style> CSS — biến CSS, Google Fonts (Playfair Display + Quicksand)
├── HTML structure
│   ├── .header (gradient xanh dương)
│   ├── .lunar-strip (tháng âm lịch hiện tại)
│   ├── .weekdays (CN–T7)
│   ├── .scroll-area > .cal-grid (7 cột)
│   ├── .today-bar (editorial summary)
│   └── 5 bottom sheets (overlay pattern)
└── <script> JS — 10 modules
```

---

## Module map

Line numbers refer to `lich-viet-pwa.html` (hoặc `lich-viet-pwa-2.html` trong dev).

| Module | Line | Chức năng |
|---|---|---|
| **1** | 1521 | Thuật toán Hồ Ngọc Đức (Jean Meeus, UTC+7) |
| **2** | 1596 | Can Chi & Hoàng Đạo / Hắc Đạo |
| **3** | 1615 | Ngày lễ (`LE_AM`, `LE_DUONG`) |
| **4** | 1633 | Event store + recurring rules + migration v1→v2 |
| **5** | 1803 | Settings (display toggles, notification config) |
| **5b** | 1892 | Notifications scheduler (2-tier) |
| **6** | 2138 | State & Render (Month + Week views) |
| **7** | 2371 | 5 bottom sheets (day, search, picker, settings, import) |
| **— Quote** | 2386 | Danh ngôn Thứ Hai (50 câu, deterministic seed) |
| **8** | 2748 | Export ICS |
| **8b** | 2807 | Import ICS (parser RFC 5545) |
| **10** | 3124 | Service Worker + notification click handler |

---

## MODULE 1 — Thuật toán âm lịch

**Nguồn gốc:** [Hồ Ngọc Đức](https://honguyenviet.com/amlich/calrules.html)
**Nền tảng:** Jean Meeus, *Astronomical Algorithms*, 1998
**Múi giờ:** UTC+7 — kinh tuyến 105°Đ (Hà Nội)
**Đã validate:** 1960–2099 (**51,135 ngày, 0 lỗi**)

### Hàm core

```javascript
// Julian Day conversions
jdFromDate(d, m, y)  → int
jdToDate(jd)         → {d, m, y}

// Thiên văn học
newMoonDay(k)        → JD của ngày Sóc thứ k từ 1/1/1900
sunLong(jdn)         → cung hoàng đạo 0–11

// Lịch âm
lunarMonth11(y)      → JD tháng 11 âm chứa Đông Chí
leapOffset(a11)      → vị trí tháng nhuận
solar2lunar(d, m, y) → {ld, lm, ly, leap}
lunar2solar(ld, lm, ly, isLeap) → {d, m, y}
```

### Edge cases đã fix

| Ngày | Vấn đề | Fix |
|---|---|---|
| 2054-05-07 | `lunarDay = 0` (off-by-one tại ranh giới tháng) | Extra guard: `if (ms > jd) ms = newMoonDay(k-1)` |
| 2062-04-09 | Cùng pattern | Same fix |

---

## MODULE 4 — Event store

### Schema v2 (current)

```javascript
// localStorage key: 'lichviet_events_v2'
{
  events: {
    "YYYY-MM-DD": [
      {
        id:        number,    // Date.now() — unique
        name:      string,    // required
        time:      string,    // "HH:MM" hoặc ""
        note:      string,
        uid:       string,    // for ICS dedup
        gcal:      boolean,   // legacy flag — imported from ICS
        gcalId:    string,    // legacy — GCal event ID
        recurring: boolean,   // from RRULE expand hoặc ruleId reference
        ruleId:    string,    // reference to recurringRules
        exception: boolean,   // exception override cho occurrence
      }
    ]
  },
  recurringRules: [
    {
      id:        string,
      name:      string,
      startDate: "YYYY-MM-DD",
      freq:      "WEEKLY" | "YEARLY_SOLAR" | "YEARLY_LUNAR",
      count:     number,      // default 52 (WEEKLY), ~140 (YEARLY)
      time:      string,
      note:      string,
    }
  ]
}
```

### Schema v1 (legacy — auto-migrated)

```javascript
// localStorage key: 'lichviet_events_v1' (đọc 1 lần rồi xoá)
{ "YYYY-MM-DD": [event] }  // flat structure, không có recurringRules
```

Migration chạy tự động lần đầu app load sau upgrade.

### Dead data

```javascript
// localStorage key: 'lichviet_gcal_v1'  ⚠️ deprecated
```
Từ bản cũ có Google Calendar sync. Không code nào đọc. User có thể tự clear trong DevTools.

### Day key format

```javascript
dayKey(d, m, y) → "YYYY-MM-DD"  // VD: "2026-05-01"
```

---

## MODULE 5b — Notifications (2-tier)

Không dùng Web Push server. Cả hai tier đều chạy local.

### Tier 1 — Open-trigger

Khi app được mở (cả `DOMContentLoaded` và `visibilitychange`):
1. Đọc events tomorrow + 3 days ahead
2. Gom thành 1 notification (hoặc vài cái nếu có ngày lễ lớn)
3. Call `ServiceWorker.showNotification()`

Bù cho trường hợp user đóng app nhiều ngày: lần mở lại sẽ "catch up" notifications bị miss.

### Tier 2 — In-session

Khi app đang mở:
1. Scan events có `time` trong 24h tới
2. Set `setTimeout()` cho mỗi event với offset theo config (1h / 15m / 5m / 0m)
3. Trigger `ServiceWorker.showNotification()`

Snooze 10m = re-schedule notification với delay 600_000ms.

> ⚠️ **Limitation:** notifications chỉ fire khi app hoặc Service Worker còn active. Trên iOS không có background fetch → phải add-to-home-screen + mở app định kỳ.

---

## MODULE 7 — Bottom sheets

5 sheets dùng chung pattern:

```html
<div class="sheet-overlay" id="overlay"></div>
<div class="sheet" id="daySheet">...</div>
<div class="sheet" id="searchSheet">...</div>
<div class="sheet" id="pickerSheet">...</div>
<div class="sheet" id="settingsSheet">...</div>
<div class="sheet" id="importSheet">...</div>
```

CSS: `.sheet` mặc định `transform: translateY(100%)` (hidden off-screen). Thêm class `.open` → `translateY(0)`.

Tất cả sheets đều có sẵn trong DOM — không lazy mount — nên transition mở sheet là instant.

---

## MODULE 8b — ICS Import parser

Xử lý RFC 5545 patterns:

```javascript
parseICS(text) → [
  {
    uid: string,
    summary: string,
    dtstart: Date,
    allDay: boolean,
    rrule: string | null,
    tzid: string | null,
  }
]

expandRRule(event) → [event occurrence 1, occurrence 2, ...]
// Expand tối đa 52 lần để tránh OOM với rule infinite
```

### Dedup logic

Trước khi insert, check:
1. Có UID giống event đã có? → skip
2. Không có UID → check `name` giống và `gcal: true`? → skip
3. Fresh event? → insert

---

## MODULE 10 — Service Worker

Inline blob URL, không phải file riêng:

```javascript
// Strategy: cache-first
// Cache name: 'lichviet-v1'
self.addEventListener('fetch', (e) => {
  e.respondWith(
    caches.match(e.request).then(r => r || fetch(e.request))
  );
});
```

Notification click handler:
```javascript
self.addEventListener('notificationclick', (e) => {
  e.notification.close();
  clients.openWindow('/');
});
```

---

## CSS architecture

### Color tokens

```css
--primary:       #1565c0  /* Xanh dương Việt Nam */
--primary-light: #1e88e5
--primary-pale:  #e3f2fd
--accent:        #e53935  /* Đỏ son (màu cờ) */
--gold:          #f9a825  /* Vàng ngôi sao */
--gold-pale:     #fff8e1  /* Nền hôm nay */
--green:         #2e7d32  /* Hoàng Đạo */
--bg:            #f0f7ff
--surface:       #ffffff
--text:          #1a237e
--text-body:     #263238
```

### Typography

- **Playfair Display** (600, 700) — số ngày lớn, headings
- **Quicksand** (400, 500, 600, 700) — body, UI

### Breakpoints (MD3)

```css
@media (min-width: 600px)  { /* Medium */ }
@media (min-width: 905px)  { /* Expanded */ }
```

---

## Testing

Không có test framework (vì không có build step). Validation thủ công:

1. **Lunar algorithm** — đã validate offline 1960–2099 bằng Python port (`hnd_lunar.py`) với reference data từ trang HND
2. **Cross-browser** — test manual trên Chrome, Safari iOS, Firefox
3. **PWA install** — test trên Android Chrome và iOS Safari 16.4+
4. **ICS round-trip** — export → import lại → diff phải empty

---

## Build & deploy

**Không có build step.**

Deploy = copy `lich-viet-pwa.html` → rename thành `index.html` → upload lên static host.

```bash
# GitHub Pages auto-deploy
git push origin main
# → https://bao-vn.github.io/lich-viet-pwa/ cập nhật sau ~1 phút
```

---

Xem thêm: [Features](Features) · [FAQ](FAQ) · [Roadmap](Roadmap)
