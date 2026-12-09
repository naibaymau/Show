# PART 2 — Động Lực Phát Triển, Vấn Đề & Giải Pháp

> **Phạm vi:** Giải thích lý do xây dựng dự án và cách kiến trúc kỹ thuật giải quyết các bài toán thực tế.

---

## Slide 1: Vì sao chọn xây dựng 2BallsImpact?

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P2 • Động lực phát triển` (`cyan`)
- **Tiêu đề (`.slide-title`):** `Vì sao chọn xây dựng 2BallsImpact?`
- **Media (Cột phải — `.art-frame`):**
  - *File hiện tại:* `slides_assets/slide2_vision.jpg` *(khuyến khích nâng cấp thành video gameplay ngắn quay cảnh Dash 8 hướng + combo Katana/Thương)*.
  - *Mô tả:* Chiến binh hình cầu lướt 8 hướng, chém Katana và đâm Thương.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`cyan`) **Chiến đấu tối giản, đọc chiêu chuẩn xác:** Tạo hình **chiến binh hình cầu** loại bỏ chi tiết thừa, làm nổi bật **hitbox, đường kiếm & nhịp Dash 360°**.
  2. (`amber`) **Tự do phối ghép lối chơi:** Kết hợp **9 hệ vũ khí** và **11 tuyệt kỹ** để tạo phong cách riêng: áp sát, phản đòn hay cấu rỉa tầm xa.
  3. (`emerald`) **Trải nghiệm trọn vẹn Solo lẫn Co-op:** Không chỉ dừng ở đối kháng 1v1, game mở rộng sang **Cốt truyện minh oan** và **Boss Raid 4 người**.

---

## Slide 2: Những vấn đề thực tế & Giải pháp

- **Layout:** `.split-grid.reverse` (Media trái — Chữ phải)
- **Tag:** `P2 • Thách thức & Kiến trúc` (`crimson`)
- **Tiêu đề (`.slide-title`):** `Những vấn đề thực tế & Giải pháp`
- **Media (Cột trái — `.art-frame.crimson`):**
  - *File hiện tại:* `slides_assets/slide3_solutions.jpg` *(có thể thay bằng video clip khoảnh khắc Perfect Parry làm choáng đối thủ)*.
  - *Mô tả:* Va chạm Perfect Parry với khiên lục giác vàng xanh giữa hai chiến binh.
- **Nội dung (Cột phải — `.points-stack` với badge `Vấn đề` / `Giải pháp`):**
  1. (`crimson`) **Vấn đề:** Spam đòn đánh thiếu chiều sâu → **Giải pháp:** Hệ thống **Thể lực (Stamina)**, Đỡ thường & **Perfect Parry (0.18s)** làm choáng + hồi Mana.
  2. (`amber`) **Vấn đề:** Hiệu ứng & Sprite ban đầu thô, rối mắt → **Giải pháp:** **URP 2D HDR Bloom**, bộ VFX 512px tách lớp & Sprite Boss/Vũ khí nguyên khối sắc nét.
  3. (`cyan`) **Vấn đề:** Độ trễ Online & loạn khung hình map 50m → **Giải pháp:** **Mirror Host-Authoritative (30Hz)**, Client Visual Proxy & **Camera Raid** bám mục tiêu.
