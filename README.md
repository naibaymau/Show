# 2BallsImpact — Presentation Deck (`Show`)

Repository chứa bộ slide thuyết trình tương tác cho tựa game **2BallsImpact** (*Shadow Fight: Duel of Spheres*).

---

## 1. Tech Stack khi Vibe Slide

| Thành phần | Công nghệ / Cấu hình sử dụng | Ghi chú |
| :--- | :--- | :--- |
| **Slide Framework** | **Reveal.js `5.1.0`** (CDN) | `reset.css`, `reveal.css`, theme `black.css`, `1280×720`, `hash: true`, `transition: 'fade'` |
| **Typography** | **Google Fonts** | `Be Vietnam Pro` (400/600/700/800) cho nội dung tiếng Việt; `Orbitron` (700/800) cho tiêu đề thương hiệu |
| **Styling & UI** | **HTML5 + CSS3 Custom Variables** | Bảng màu Neon Thủy Mặc (`#050814`, `--cyan`, `--crimson`, `--amber`, `--violet`, `--emerald`), `backdrop-filter: blur()` |
| **Layout Components** | **CSS Grid & Flexbox** | `.hero-wrap`, `.split-grid`, `.split-grid.reverse`, `.points-stack`, `.point-card`, `.art-frame`, `.kpi-row` |
| **Media Assets** | Thư mục `slides_assets/` | Chứa ảnh minh họa (`.jpg` / `.png`) và video gameplay (`.mp4` / `.webm`) |

---

## 2. Cấu trúc thư mục & Master Presentation Outline

```text
Show/
├── index.html          # File trình chiếu chính (Reveal.js + CSS + toàn bộ <section>)
├── CONTENT.MD          # Master Index & Global Slide Specifications (quy chuẩn chung + mục lục slide)
├── PART1.MD            # Part 1: Giới thiệu tổng quan & Dẫn dắt
├── PART2.MD            # Part 2: Động lực phát triển, Vấn đề thực tế & Giải pháp
├── PART3.MD            # Part 3: Chế độ Online & PvP 1v1
├── PART4.MD            # Part 3: Chế độ Boss Raid (1v4 Online / Solo 1P & Co-op 4P)
├── PART5.MD            # Part 3: Chế độ Offline (Story Mode 21 Màn)
├── PART6.MD            # Part 3: Tiện ích trong game (Sổ tay, Training, Đấu máy) & Live Demo
├── README.md           # Tài liệu hướng dẫn tech stack & quy trình AI vibe slide
└── slides_assets/      # Ảnh và video minh họa cho từng slide
```

### Master Presentation Outline
- **Part 1 ([`PART1.MD`](./PART1.MD)):** Giới thiệu tổng quan dự án & Câu hỏi dẫn dắt (Hook).
- **Part 2 ([`PART2.MD`](./PART2.MD)):** Lý do xây dựng tựa game, Các vấn đề thực tế & Giải pháp kiến trúc.
- **Part 3 — Các chế độ chơi & Tiện ích:**
  - **Online & PvP Mode ([`PART3.MD`](./PART3.MD)):** Đấu trường Online Steam P2P / LAN, Bo3 & Hệ thống map `34m`.
  - **Boss Raid Mode ([`PART4.MD`](./PART4.MD)):** Phòng 4P (`1–3` Chiến binh + Khán giả), Lobby Real-Time 3 màn hình, Multi-Bar HP, Dynamic Aggro, Revive & Host-Authoritative Sync.
  - **Offline Story Mode ([`PART5.MD`](./PART5.MD)):** Hành trình 21 Màn (6 Chương, 5 Elite Boss) & Cutscene Thủy Mặc.
  - **In-Game Utilities & Closing ([`PART6.MD`](./PART6.MD)):** Sổ tay `[F1]`, Training Mode, AI Bot / 2P chung máy, Demo Mod `[F2]` & Slide Kết thúc.

---

## 3. Quy trình AI Vibe-Coding Slide (`CONTENT.MD` + `PARTX.MD`)

### Bước 1: Đọc cấu trúc & quy chuẩn
> **NỘI QUY ƯU TIÊN SỐ 1:** Nội dung slide thực tế trong [`index.html`](./index.html) là **ưu tiên số 1 (Source of Truth)**. Nếu có bất kỳ thay đổi hoặc sai khác nào giữa các file, **`index.html` luôn là trên hết**; `CONTENT.MD` và `PARTX.MD` phải cập nhật đồng bộ theo `index.html`.

1. Đọc [`index.html`](./index.html) trước để nắm chính xác nội dung, layout và media đang hiển thị.
2. Đọc [`CONTENT.MD`](./CONTENT.MD) và tệp **`PARTX.MD`** tương ứng để tham chiếu dàn ý và quy chuẩn thiết kế.
3. Khi cần kiểm chứng thông số/tính năng game mới, đối chiếu trực tiếp trong codebase `../2BallsImpact/` (ví dụ `Assets/Scripts/`, các file `KE_HOACH_*.md`).

### Bước 2: Quy tắc sinh/cập nhật HTML trong `index.html`
- **Giữ thứ tự chuẩn:** Render các `<section>` trong `index.html` đúng theo thứ tự từ `PART1.MD` → `PART6.MD` trong `CONTENT.MD`.
- **Ngắn gọn, dễ quét mắt:** Mỗi slide giữ tối đa `3–4` `.point-card`, làm nổi bật từ khóa bằng `<strong>`.
- **Xen kẽ bố cục:** Luân phiên `.split-grid` và `.split-grid.reverse` giữa các slide liên tiếp.
- **Chèn Ảnh & Video đúng chuẩn:**
  - Mọi file media đặt trong `slides_assets/`.
  - **Ảnh tĩnh:** `<div class="art-frame"><img src="slides_assets/..." alt="..."></div>` hoặc `data-background-image="..."`.
  - **Video demo gameplay:** `<div class="art-frame"><video src="slides_assets/..." autoplay loop muted playsinline style="width:100%; display:block; max-height:520px; object-fit:cover;"></video></div>`.
- **Đồng bộ 3 chiều:** Khi sửa nội dung slide, luôn giữ đồng bộ giữa `PARTX.MD` ↔ `CONTENT.MD` (Master Index) ↔ `index.html`.

---

## 4. Cách chạy xem thử (Local Preview)

- Mở trực tiếp [`index.html`](./index.html) bằng trình duyệt, hoặc dùng extension **Live Server** trong VS Code để tự reload khi AI chỉnh sửa.
- Phím tắt Reveal.js: `←` / `→` chuyển slide, `F` bật toàn màn hình, `Esc` / `O` xem tổng quan toàn bộ deck.
