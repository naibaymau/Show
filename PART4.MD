# PART 4 — Chế Độ Boss Raid (1v4 Online)

> **Phạm vi:** Thuộc **Part 3 — Các chế độ chơi & Tiện ích** trong `CONTENT.MD`. Trình bày chế độ Săn Boss Co-op (Solo 1P & Co-op 4P: 1–3 Chiến binh + Khán giả, 0 Bot AI) qua **8 slide** (1 slide giới thiệu 2 phần + 7 slide chi tiết).

---

## Slide 1: Giới thiệu Chế độ Boss Raid (1v4 Online)

- **Layout:** `.split-grid` (2 thẻ cấu trúc trái — Ảnh minh họa phải)
- **Tag:** `P3 • Chế độ Boss Raid` (`crimson`)
- **Tiêu đề:** `Chế độ Boss Raid: Solo 1P & Co-op 4P`
- **Media (Cột phải — `.art-frame.crimson`):**
  - `slides_assets/slide7_boss_raid.jpg` — *Toàn cảnh 3 chiến binh Neon hợp lực đối đầu Boss khổng lồ trên đấu trường 50m.*
- **Nội dung (Cột trái — 2 thẻ `.point-card` thể hiện 2 phần của Mode Boss Raid):**
  1. (`crimson`) **Phần 1 — Kết nối & Phòng chờ (Lobby 4P):** Hỗ trợ **3 Slot Preview** real-time, **Steam Mode** (`FizzySteamworks`) và **LAN Mode** (`KcpTransport`) cho tối đa 4 người (1–3 Chiến binh + Khán giả, 0 Bot AI).
  2. (`amber`) **Phần 2 — Chi tiết cơ chế trong game:** Đầy đủ hệ thống **Multi-Bar HP & Enrage**, **Dynamic Aggro (`2.8s`)**, **Revive (`3.0s` / 3 lượt)** và bảng **Victory** vinh danh 4 chỉ số.

---

## Slide 2: 3 Slot Preview — Tùy Biến Real-Time

- **Layout:** Bố cục 2 cột (Ảnh trái — Tiêu đề & mô tả phải)
- **Tag:** `P3 • Boss Raid — Kết nối (1/3)` (`crimson`)
- **Tiêu đề:** `3 Slot Preview`
- **Media (Cột trái — 1 ảnh):**
  - `slides_assets/4_2.png` — *Cận cảnh 3 khung preview nhân vật (`Slot 1 / 2 / 3`) hiển thị song song Skin, Màu sắc, Vũ khí và trạng thái `Ready`.*
- **Nội dung (Cột phải — Mô tả ngắn):**
  > Ba khung preview nhân vật (`_p1PreviewCam`, `_p2PreviewCam`, `_p3PreviewCam`) hoạt động song song trong Lobby. Mọi thay đổi về **Skin, Màu sắc, 9 Vũ khí & 11 Tuyệt kỹ** (khóa trang bị Boss Cuối) được đồng bộ real-time lên toàn bộ màn hình trong phòng.

---

## Slide 3: Steam Mode — Kết Nối Co-op 4 Người

- **Layout:** Bố cục dọc (Tiêu đề trên — 2 ảnh ở giữa — Mô tả dưới)
- **Tag:** `P3 • Boss Raid — Kết nối (2/3)` (`crimson`)
- **Tiêu đề:** `Steam Mode`
- **Media (Giữa — 2 ảnh):**
  - `slides_assets/4_1.png` — *Giao diện Lobby Boss Raid tab **Steam 4P** (Tạo phòng / Nhập Steam ID / Mời bạn bè).*
  - `slides_assets/4_3.png` — *Danh sách thành viên phòng 4 người gồm tối đa 3 Chiến binh + Khán giả và bảng chọn Raid Boss.*
- **Nội dung (Bên dưới — Mô tả ngắn):**
  > Vận hành trên nền **Mirror + FizzySteamworks**, hỗ trợ tạo phòng tối đa **4 người chơi thật** (**1–3 Chiến binh** đánh chính + **Khán giả**, **0 Bot AI**). Thành viên có thể đổi vai Chiến binh ↔ Khán giả và xem trước thông số Boss theo số người ngay tại Lobby.

---

## Slide 4: LAN Mode — Mạng Nội Bộ & Đồng Bộ Zero-Desync

- **Layout:** Bố cục 2 cột (2 ảnh trái — Tiêu đề & mô tả phải)
- **Tag:** `P3 • Boss Raid — Kết nối (3/3)` (`crimson`)
- **Tiêu đề:** `LAN Mode`
- **Media (Cột trái — 2 ảnh):**
  - `slides_assets/4_4.png` — *Giao diện Lobby tab **LAN 4P** với ô nhập IP và nút Host / Join.*
  - `slides_assets/4_5.png` — *Khung cảnh vào trận Boss Raid trên đấu trường `RaidArena 50m` với Camera bám theo Local Player + Boss.*
- **Nội dung (Cột phải — Mô tả ngắn):**
  > Kết nối nội bộ qua **KcpTransport** dùng chung lõi `ShadowNetworkManager` với độ trễ thấp. Kiến trúc **Host-Authoritative** (`RaidFighterSyncMsg` 30Hz, `RaidVfxEventMsg`) đồng bộ toàn bộ sát thương, Telegraph, Laser và thực thể sân lên Client & Khán giả.

---

## Slide 5: Multi-Bar — Thanh Máu Nhiều Tầng & Enrage

- **Layout:** Bố cục dọc (Tiêu đề trên — 1 ảnh ở giữa — Mô tả dưới)
- **Tag:** `P3 • Boss Raid — Chi tiết game (1/4)` (`crimson`)
- **Tiêu đề:** `Multi-Bar`
- **Media (Giữa — 1 ảnh):**
  - `slides_assets/4_6.png` — *Thanh máu Boss nhiều tầng (`×1 / ×2 / ×3`) ở đỉnh màn hình cùng hiệu ứng sóng chấn động **Enrage Burst**.*
- **Nội dung (Bên dưới — Mô tả ngắn):**
  > Số tầng máu Boss tự động co giãn theo số người (`×1 / ×2 / ×3`). Mỗi khi vỡ 1 tầng, Boss kích hoạt **Enrage Burst** đẩy lùi, tăng `+8%` tốc độ đánh và hồi `+100 HP` cho cả đội, kết hợp **Kháng Choáng** (`3.0s–3.8s`) từ 2P+ để tránh stun-lock.

---

## Slide 6: Aggro — Điều Hướng Mục Tiêu Động

- **Layout:** Bố cục 2 cột (3 ảnh xếp lưới trái — Tiêu đề & mô tả phải)
- **Tag:** `P3 • Boss Raid — Chi tiết game (2/4)` (`crimson`)
- **Tiêu đề:** `Aggro`
- **Media (Cột trái — 3 ảnh):**
  - `slides_assets/4_7.png` — *Biểu tượng **`🎯`** xuất hiện trên đầu chiến binh đang giữ Aggro của Boss.*
  - `slides_assets/4_8.png` — *Boss chuyển hướng tấn công sang đồng đội có điểm đe dọa cao hơn sau chu kỳ `2.8s`.*
  - `slides_assets/4_9.png` — *Đội hình 3 người chia vị trí trên đấu trường `50m` (tắt Friendly Fire).*
- **Nội dung (Cột phải — Mô tả ngắn):**
  > Hệ thống **Dynamic Aggro** tính điểm đe dọa và đổi mục tiêu mỗi **`2.8s`**, đánh dấu bằng vòng **`🎯`** trực quan. Cơ chế **Friendly Fire = OFF** cho phép cả đội thoải mái tung chiêu diện rộng trên đấu trường **`50m`**.

---

## Slide 7: Revive — Gục Ngã & Cứu Đồng Đội

- **Layout:** Bố cục dọc (Tiêu đề trên — 2 ảnh ở giữa — Mô tả dưới)
- **Tag:** `P3 • Boss Raid — Chi tiết game (3/4)` (`crimson`)
- **Tiêu đề:** `Revive`
- **Media (Giữa — 2 ảnh):**
  - `slides_assets/4_10.png` — *Chiến binh về `0 HP` chuyển sang trạng thái **Gục Ngã (`isDowned`)** kèm vòng sáng vàng cứu hộ.*
  - `slides_assets/4_11.png` — *Đồng đội đứng trong vòng vàng **`3.0s`** để hoàn tất hồi sinh (`+45% HP`) và cập nhật bộ đếm lượt cứu.*
- **Nội dung (Bên dưới — Mô tả ngắn):**
  > Kích hoạt từ chế độ **2P+**: chiến binh hết máu không bị loại ngay mà vào trạng thái **Gục Ngã**. Đồng đội đứng trong vòng cứu **`3.0s`** sẽ hồi sinh người gục với **`45% HP`** từ quỹ **3 lượt cứu chung/trận**.

---

## Slide 8: Victory — Tổng Kết & Bảng Vinh Danh

- **Layout:** Bố cục 2 cột (1 ảnh trái — Tiêu đề & mô tả phải)
- **Tag:** `P3 • Boss Raid — Chi tiết game (4/4)` (`emerald`)
- **Tiêu đề:** `Victory`
- **Media (Cột trái — 1 ảnh):**
  - `slides_assets/4_12.png` — *Màn hình **Victory** hiển thị thời gian hạ Boss và bảng thống kê chỉ số đóng góp của từng người chơi.*
- **Nội dung (Cột phải — Mô tả ngắn):**
  > Kết thúc trận đấu, hệ thống tổng hợp **thời gian hạ Boss** và vinh danh đóng góp của từng chiến binh qua 4 chỉ số: **Tổng sát thương**, **Combo cao nhất**, **Số lần Perfect Parry** và **Số lần Cứu đồng đội**.
