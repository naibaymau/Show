# PART 1 — Giới Thiệu Tổng Quan & Dẫn Dắt

> **Phạm vi:** Mở đầu bài thuyết trình, giới thiệu tên dự án, phong cách đồ họa và các chỉ số nổi bật.

---

## Slide 1: Trang bìa — 2BallsImpact

- **Layout:** `.cover-wrap` (căn giữa tối giản, đậm chất trang bìa game showcase) + Ảnh nền toàn màn hình
- **Badge:** `Đồ án Game 2D Đối Kháng • Unity 6`
- **Tiêu đề lớn (`.cover-title`):** `2BallsImpact`
- **Phụ đề (`.cover-sub`):** `SHADOW FIGHT: DUEL OF SPHERES`
- **Media (Ảnh nền toàn slide):**
  - *Vị trí:* `data-background-image="slides_assets/slide1_overview.jpg"` (`opacity: 0.38`)
- **Tagline 1 dòng:** `Chiến binh hình cầu tối giản • Phản xạ tốc độ cao • Cốt truyện 21 Màn & Co-op Boss Raid`

---

## Slide 2: Thành viên nhóm thực hiện

- **Layout:** Lưới 6 thẻ thành viên (3×2)
- **Tiêu đề (`.slide-title`):** `Thành viên nhóm thực hiện`
- **Nội dung (6 thành viên):**
  1. **Long**
  2. **Thái**
  3. **Vương**
  4. **Trí**
  5. **Đạt**
  6. **Phúc**

---

## Slide 3: Sơ lược các Part & Dàn ý nội dung

- **Layout:** `.outline-grid` (Lưới 3 thẻ theo đúng 3 Part trong `CONTENT.MD`)
- **Tiêu đề (`.slide-title`):** `Sơ lược các Part & Dàn ý nội dung`
- **Nội dung (3 thẻ tổng quan theo thứ tự `Part 1` → `Part 3`):**
  1. (`cyan`) **Part 1 — Giới thiệu tổng quan & Dẫn dắt:** Giới thiệu **2BallsImpact**, phong cách và các thông số cốt lõi.
  2. (`amber`) **Part 2 — Động lực, Vấn đề & Giải pháp:** Lý do xây dựng game, giải quyết bài toán spam chiêu, đồ họa VFX và đồng bộ mạng.
  3. (`crimson`) **Part 3 — Các chế độ chơi & Tiện ích:** **Online & PvP 1v1**, **Boss Raid (1v4 Online)**, **Offline Story Mode (21 Màn)**, **Tiện ích [F1]/[F2]** & **Live Demo**.
- **Banner ảnh (`.outline-banner`):** `slides_assets/1_1.png`, `slides_assets/1_2.png`, `slides_assets/1_3.png` (lưới 3 cột phía dưới các thẻ Part).

---

## Slide 4: Gameplay

- **Layout:** Bố cục 2 cột video đối xứng (`.media-row-2`, 2 khung kích thước bằng nhau, căn đối xứng, giữ nguyên tỷ lệ khung hình gốc của video, không cắt/kéo giãn).
- **Quy tắc hiển thị:** Không thêm tiêu đề slide, không mô tả phụ hay chi tiết trang trí.
- **Cột trái:**
  - *Video:* `slides_assets/vid_cut.mp4`
  - *Caption bên dưới:* `osu!mania`
- **Cột phải:**
  - *Video:* `slides_assets/chess_cut.mp4`
  - *Caption bên dưới:* `Chess (GothamChess)`

---

## Slide 5: Guiding Question

- **Layout:** Căn giữa tuyệt đối cả chiều ngang và chiều dọc trên canvas slide, nhiều khoảng trống âm, không ảnh, không icon, không phụ đề.
- **Typography:** Font hiển thị cỡ lớn, in đậm, nổi bật.
- **Nội dung (duy nhất):**
  > “Điều gì tạo nên sự thú vị của từng trò chơi?”

---

## Slide 6: Core Fusion

- **Layout:** Sơ đồ luồng hội tụ (Converging Diagram) gồm 3 nút và 2 đường nối chéo hướng xuống:
  - **Nút trên-trái:** `Phản xạ`
  - **Nút trên-phải:** `Khó đoán`
  - **Nút dưới-giữa:** `Đối kháng` *(nhấn mạnh bằng cỡ chữ lớn hơn và màu nhấn riêng biệt)*
- **Kết nối trực quan:** Hai đường thẳng / mũi tên chéo xuất phát từ `Phản xạ` (trên-trái) và `Khó đoán` (trên-phải) hội tụ xuống `Đối kháng` (dưới-giữa).
- **Thứ tự animation xuất hiện (`fragment`):**
  1. `Phản xạ`
  2. `Khó đoán`
  3. Cả hai đường nối chéo
  4. `Đối kháng`

---

## Slide 7: 2BallsImpact — Tổng quan dự án (Product Reveal)

- **Layout:** `.overview-wrap` — Câu hook + Lưới 4 thẻ KPI 1 hàng ngang (`.kpi-grid-4`) + 3 thẻ trụ cột (`.overview-pillars`) trên nền nhẹ `slide1_overview.jpg` (`opacity: 0.16`)
- **Tag:** `P1 • Giới thiệu tổng quan dự án` (`cyan`)
- **Tiêu đề (`.slide-title`):** `2BallsImpact — Tổng quan dự án`
- **Câu dẫn (`.hero-hook`):**
  > Điều gì xảy ra khi nhịp đánh chiến thuật của **Shadow Fight** kết hợp cùng tạo hình chiến binh hình cầu tối giản, đồ họa **2D Neon** và chế độ **Săn Boss Co-op**?
- **4 KPI Cards (`.kpi-grid-4`, 4 cột bằng nhau):**
  1. (`cyan`) **Unity 6** — URP 2D HDR Bloom
  2. (`amber`) **9 Vũ khí** — 11 Tuyệt kỹ tự chọn
  3. (`crimson`) **21 Màn** — Cốt truyện 5 Chương + Boss
  4. (`emerald`) **1–4P** — PvP & Co-op Boss Raid
- **3 Trụ cột (`.overview-pillars`):** Phản xạ & Chiến thuật • Tiện ích trọn vẹn • Liên thông tiến trình
