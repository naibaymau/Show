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

## 2. Cấu trúc thư mục

```text
Show/
├── index.html          # File trình chiếu chính (Reveal.js + CSS + toàn bộ <section>)
├── CONTENT.MD          # Nguồn chuẩn (Single Source of Truth) về cấu trúc, nội dung & vị trí ảnh/video từng slide
├── README.md           # Tài liệu hướng dẫn tech stack & quy trình AI vibe slide
└── slides_assets/      # Ảnh và video minh họa cho từng slide
```

---

## 3. Cách thức thực hiện khi AI Vibe Slide

### Nguồn dữ liệu để AI đọc
1. **Cấu trúc & Nội dung Slide:** Đọc file [`CONTENT.MD`](./CONTENT.MD) đầu tiên. Đây là bản thiết kế chuẩn quy định thứ tự slide, layout, nội dung từng thẻ điểm và vị trí chèn ảnh/video.
2. **Mẫu HTML/CSS chuẩn:** Đọc [`index.html`](./index.html) để tái sử dụng đúng các class CSS sẵn có (`.slide-tag`, `.slide-title`, `.split-grid`, `.point-card`, `.art-frame`, `.kpi-pill`...).
3. **Thông số kỹ thuật / Tính năng game (khi cần kiểm chứng):** Đối chiếu trực tiếp trong codebase `../2BallsImpact/` (ví dụ `Assets/Scripts/`, các file `KE_HOACH_*.md`).

### Quy tắc hướng dẫn cho AI khi tạo / chỉnh sửa slide
- **Ngắn gọn, dễ quét mắt:** Mỗi slide chỉ giữ tối đa **3–4 `.point-card`**, mỗi card gồm 1 tiêu đề ngắn + 1–2 dòng mô tả súc tích, làm nổi bật từ khóa bằng `<strong>`.
- **Xen kẽ bố cục:** Luân phiên giữa `.split-grid` (chữ trái – ảnh/video phải) và `.split-grid.reverse` (ảnh/video trái – chữ phải) để tránh nhàm chán.
- **Nhất quán màu nhấn:** Dùng đúng modifier màu (mặc định `cyan`, `.amber`, `.crimson`, `.emerald`, `.violet`) đồng bộ giữa `.slide-tag`, `.point-card` và `.art-frame`.
- **Chèn Ảnh & Video đúng chuẩn:**
  - Mọi file media phải đặt trong `slides_assets/`.
  - **Ảnh tĩnh:** Đặt trong `<div class="art-frame"><img src="slides_assets/..." alt="..."></div>` hoặc làm nền qua `data-background-image="..."`.
  - **Video demo gameplay:** Đặt trong `.art-frame` với `<video src="slides_assets/..." autoplay loop muted playsinline style="width:100%; display:block; max-height:520px; object-fit:cover;"></video>` (hoặc `data-background-video`).
- **Đồng bộ 2 chiều:** Khi thêm, tách hoặc sửa nội dung slide trong `index.html`, luôn cập nhật tương ứng vào `CONTENT.MD`.

---

## 4. Cách chạy xem thử (Local Preview)

- Mở trực tiếp `index.html` bằng trình duyệt, hoặc dùng extension **Live Server** trong VS Code để tự reload khi AI chỉnh sửa.
- Phím tắt Reveal.js: `←` / `→` chuyển slide, `F` bật toàn màn hình, `Esc` / `O` xem tổng quan toàn bộ deck.
