# PART 4 — Chế Độ Boss Raid (1v4 Online)

> **Phạm vi:** Trình bày toàn bộ chế độ Săn Boss Co-op (Solo 1P & Co-op 4P: 1–3 Chiến binh + Khán giả, 0 Bot AI).

---

## Slide 1: Chế độ Boss Raid — Phòng 4P & Lobby Real-Time

- **Layout:** `.split-grid.reverse` (Media trái — Chữ phải)
- **Tag:** `P3 • Boss Raid (1v4 Online)` (`crimson`)
- **Tiêu đề (`.slide-title`):** `Chế độ Boss Raid: Phòng 4P & Lobby Real-Time`
- **Media (Cột trái — `.art-frame.crimson`):**
  - *File nền sẵn có:* `slides_assets/slide7_boss_raid.jpg` *(nên thay/bổ sung bằng ảnh ghép hoặc video quay Lobby 3 màn hình + cảnh vào trận 50m)*.
  - *Chi tiết ảnh/video cần chụp:*
    - **Ảnh/Video #1 (Lobby):** Màn hình Lobby Boss Raid hiển thị thanh chọn `Solo 1P / Steam 4P / LAN 4P`, danh sách phòng (3 slot Chiến binh + Khán giả) và bảng chọn Boss.
    - **Ảnh/Video #2 (3 Slot Preview):** Cận cảnh 3 thẻ nhân vật `Slot 1 / 2 / 3` live preview song song với vũ khí, màu sắc khác nhau và trạng thái `Ready`.
    - **Ảnh/Video #3 (Toàn cảnh 50m):** 3 chiến binh dàn đội hình đối đầu 1 Boss khổng lồ trên đấu trường `50m` có 4 bệ nhảy và hiệu ứng Neon Thủy Mặc.
- **Nội dung (Cột phải — `.points-stack`):**
  1. (`crimson`) **Phòng 4 Người (Không Bot AI):** Tối đa **4 người chơi thật** (**1–3 Chiến binh** đánh chính + **Khán giả**), hỗ trợ **Solo 1P / Steam / LAN** và đổi vai trực tiếp trong Lobby.
  2. (`amber`) **Lobby Trang Bị Real-Time 3 Màn Hình:** 3 khung preview chạy song song; đổi **Skin, Màu sắc, 9 Vũ khí & 11 Tuyệt kỹ** cập nhật tức thì lên mọi màn hình (khóa trang bị Boss Cuối).
  3. (`cyan`) **Đấu Trường 50m & Camera Co-op:** Mở rộng lên **`RaidArena 50m`** (5 chủ đề màu theo 5 Elite + 4 bệ nhảy); mỗi máy tự bám khung hình **(Local Player + Boss)**.

---

## Slide 2: Cơ chế Chiến đấu Co-op & Vinh danh Đội hình

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P3 • Boss Raid (Combat & Sync)` (`crimson`)
- **Tiêu đề (`.slide-title`):** `Cơ chế Chiến đấu Co-op & Vinh danh Đội hình`
- **Media (Cột phải — `.art-frame.crimson`):**
  - *File gợi ý:* `slides_assets/slide8_boss_raid_combat.mp4` *(khuyến khích dùng video gameplay 10–15s thể hiện đủ 3 khoảnh khắc dưới đây, hoặc ghép 3 ảnh chụp màn hình)*.
  - *Chi tiết ảnh/video cần chụp:*
    - **Ảnh/Video #4 (Multi-Bar & Enrage):** Thanh **HP Boss nhiều tầng (`×3`)** ở đỉnh màn hình cùng khoảnh khắc Boss gầm phóng sóng chấn động **Enrage Burst**.
    - **Ảnh/Video #5 (Aggro & Revive):** Một chiến binh có biểu tượng **`🎯` (mục tiêu Aggro)** đang giữ Boss, trong khi đồng đội đứng trong **vòng sáng vàng cứu hộ (`✚`)** hồi sinh người bị gục.
    - **Ảnh/Video #6 (Victory Screen):** Màn hình **Kết Quả Raid** hiển thị thời gian hạ Boss và bảng thống kê đóng góp từng người chơi.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`crimson`) **Boss Tiến Hóa Theo Số Người:** Thanh máu **Multi-Bar (`×1/×2/×3`)** kèm **Enrage Burst** (+8% tốc đánh Boss, hồi +100 HP cả đội); tăng scale/sát thương và bật **Kháng Choáng** từ 2P+.
  2. (`amber`) **Dynamic Aggro & Cứu Đồng Đội:** Boss chuyển mục tiêu mỗi **`2.8s`** (`🎯`), tắt **Friendly Fire**; khi về `0 HP` sẽ **Gục Ngã**, đồng đội đứng trong vòng vàng **`3.0s`** để hồi sinh **`45% HP`** (**3 lượt chung/trận**).
  3. (`emerald`) **Đồng Bộ Zero-Desync & Bảng Vinh Danh:** **Host-Authoritative** đồng bộ tức thì Telegraph, Laser, Cột Đá, Vũng Dung Nham; cuối trận vinh danh **Tổng sát thương, Combo cao nhất, Parry & Số lần cứu đồng đội**.
