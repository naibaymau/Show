# CONTENT.MD — Master Index & Global Slide Specifications (`2BallsImpact`)

> **NỘI QUY ƯU TIÊN SỐ 1:** Nội dung slide thực tế trong [`index.html`](./index.html) là **ưu tiên số 1**. Nếu có thay đổi hoặc sai khác, **`index.html` là trên hết**; `CONTENT.MD` và [`PART1.MD`](./PART1.MD)–[`PART6.MD`](./PART6.MD) chỉ đóng vai trò tài liệu tham chiếu/mục lục đồng bộ theo `index.html`.

---

## 1. Global Slide Specifications (Quy Chuẩn Chung)

### Cấu hình Reveal.js
- **Phiên bản:** Reveal.js `5.1.0` (theme `black.css`).
- **Kích thước khung hình:** `1280 × 720`, `margin: 0.04`, `center: true`.
- **Điều hướng & Hiệu ứng:** `hash: true`, `slideNumber: 'c/t'`, `transition: 'fade'`, `backgroundTransition: 'fade'`.

### Bảng màu & Typography (Neon Thủy Mặc)
- **Nền chủ đạo:** `#050814` (`radial-gradient(circle at 20% 20%, #0d1636 0%, #050814 70%)`).
- **Màu nhấn chuẩn:**
  - `cyan` (`#00e6ff`) — Mặc định / Hệ thống / Online
  - `amber` (`#ffb038`) — Story Mode / Cảnh báo nhẹ / Tùy biến
  - `crimson` (`#ff3b5c`) — Boss Raid / Vấn đề / Thử thách
  - `emerald` (`#2ee89a`) — Giải pháp / Vinh danh / Trải nghiệm
  - `violet` (`#9d5cff`) — Công cụ phụ trợ (Demo Mod)
- **Font chữ:** `Be Vietnam Pro` (nội dung & tiêu đề slide), `Orbitron` (`.brand-title`).

### Quy chuẩn Layout & Component
- **Tag đầu slide:** `<div class="slide-tag [amber|crimson|emerald]">...</div>`
- **Tiêu đề slide:** `<h2 class="slide-title">...</h2>`
- **Bố cục 2 cột:**
  - `.split-grid`: Cột trái = `.points-stack`, Cột phải = `.art-frame`.
  - `.split-grid.reverse`: Cột trái = `.art-frame`, Cột phải = `.points-stack`.
  - Luân phiên `.split-grid` và `.split-grid.reverse` giữa các slide liền kề.
- **Thẻ nội dung:** Tối đa `3–4` thẻ `.point-card` mỗi slide, văn phong ngắn gọn, nhấn mạnh từ khóa bằng `<strong>`.
- **Media (`slides_assets/`):**
  - Ảnh tĩnh: `<div class="art-frame"><img src="slides_assets/..." alt="..."></div>`
  - Video demo: `<div class="art-frame"><video src="slides_assets/..." autoplay loop muted playsinline></video></div>`
  - Ảnh nền toàn slide: `data-background-image="slides_assets/..." data-background-opacity="0.25~0.35"` trên `<section>`.

---

## 2. Master Slide Index (Thứ Tự Trình Chiếu)

### Part 1 — Giới thiệu tổng quan & Dẫn dắt
1. **Trang bìa — 2BallsImpact** → [`PART1.MD`](./PART1.MD#slide-1-trang-bìa--2ballsimpact)
2. **Thành viên nhóm thực hiện** → [`PART1.MD`](./PART1.MD#slide-2-thành-viên-nhóm-thực-hiện)
3. **Sơ lược các Part & Dàn ý nội dung** → [`PART1.MD`](./PART1.MD#slide-3-sơ-lược-các-part--dàn-ý-nội-dung)
4. **Gameplay** → [`PART1.MD`](./PART1.MD#slide-4-gameplay)
5. **Guiding Question** → [`PART1.MD`](./PART1.MD#slide-5-guiding-question)
6. **Core Fusion** → [`PART1.MD`](./PART1.MD#slide-6-core-fusion)
7. **2BallsImpact — Tổng quan dự án (Product Reveal)** → [`PART1.MD`](./PART1.MD#slide-7-2ballsimpact--tổng-quan-dự-án-product-reveal)

### Part 2 — Động lực phát triển, Vấn đề & Giải pháp
7. **Vì sao chọn xây dựng 2BallsImpact?** → [`PART2.MD`](./PART2.MD#slide-1-vì-sao-chọn-xây-dựng-2ballsimpact)
8. **Những vấn đề thực tế & Giải pháp** → [`PART2.MD`](./PART2.MD#slide-2-những-vấn-đề-thực-tế--giải-pháp)

### Part 3 — Các chế độ chơi & Tiện ích
9. **Tổng quan Part 3 — Chế độ Online & PvP** → [`PART3.MD`](./PART3.MD#slide-1-tổng-quan-part-3--chế-độ-online--pvp)
10. **Kiến trúc mạng Online (3-Layer Tech Stack)** → [`PART3.MD`](./PART3.MD#slide-2-kiến-trúc-mạng-online-3-layer-tech-stack)
11. **Chế độ kết nối linh hoạt (Steam vs. LAN)** → [`PART3.MD`](./PART3.MD#slide-3-chế-độ-kết-nối-linh-hoạt-steam-vs-lan)
12. **Giới thiệu Chế độ Boss Raid (1v4 Online)** → [`PART4.MD`](./PART4.MD#slide-1-giới-thiệu-chế-độ-boss-raid-1v4-online)
13. **Boss Raid — 3 Slot Preview** → [`PART4.MD`](./PART4.MD#slide-2-3-slot-preview--tùy-biến-real-time)
14. **Boss Raid — Steam Mode** → [`PART4.MD`](./PART4.MD#slide-3-steam-mode--kết-nối-co-op-4-người)
15. **Boss Raid — LAN Mode** → [`PART4.MD`](./PART4.MD#slide-4-lan-mode--mạng-nội-bộ--đồng-bộ-zero-desync)
16. **Boss Raid — Multi-Bar** → [`PART4.MD`](./PART4.MD#slide-5-multi-bar--thanh-máu-nhiều-tầng--enrage)
17. **Boss Raid — Aggro** → [`PART4.MD`](./PART4.MD#slide-6-aggro--điều-hướng-mục-tiêu-động)
18. **Boss Raid — Revive** → [`PART4.MD`](./PART4.MD#slide-7-revive--gục-ngã--cứu-đồng-đội)
19. **Boss Raid — Victory** → [`PART4.MD`](./PART4.MD#slide-8-victory--tổng-kết--bảng-vinh-danh)
20. **Story Mode — Tổng quan & Cốt truyện (kèm Video)** → [`PART5.MD`](./PART5.MD#slide-1-tổng-quan--cốt-truyện)
21. **Story Mode — Cấu trúc màn chơi & 5 Elite Boss** → [`PART5.MD`](./PART5.MD#slide-2-cấu-trúc-màn-chơi--5-elite-boss)
22. **Story Mode — Chiến thuật, Tiến trình & Phần thưởng** → [`PART5.MD`](./PART5.MD#slide-3-chiến-thuật-tiến-trình--phần-thưởng)
23. **Story Mode — Cao trào: Trận chiến Boss cuối** → [`PART5.MD`](./PART5.MD#slide-4-cao-trào--trận-chiến-boss-cuối)
24. **Tiện ích hỗ trợ: Sổ tay, Luyện tập & Đấu máy** → [`PART6.MD`](./PART6.MD#slide-1-tiện-ích-hỗ-trợ--sổ-tay-luyện-tập--đấu-máy)
25. **Live Demo & Q&A** → [`PART6.MD`](./PART6.MD#slide-2-live-demo--qa)
