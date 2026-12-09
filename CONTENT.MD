# CONTENT.MD — Cấu Trúc & Nội Dung Toàn Bộ Slide (`2BallsImpact`)

> **Mục đích:** Tài liệu chuẩn để AI đọc và sinh/cập nhật mã nguồn [`index.html`](./index.html).  
> Mọi slide tuân thủ khung **1280×720** của Reveal.js, phong cách **Neon Thủy Mặc** trên nền `#050814`.

---

## Quy Ước Component Cho AI

- **Tag đầu slide:** `<div class="slide-tag [amber|crimson|emerald]">...</div>`
- **Tiêu đề slide:** `<h2 class="slide-title">...</h2>`
- **Bố cục 2 cột:**
  - `.split-grid`: Cột trái = `.points-stack` (chữ), Cột phải = `.art-frame` (ảnh/video).
  - `.split-grid.reverse`: Cột trái = `.art-frame` (ảnh/video), Cột phải = `.points-stack` (chữ).
- **Thẻ nội dung:** `<li class="point-card [amber|crimson|emerald|violet]"><h3>...</h3><p>...</p></li>`
- **Vị trí Media:**
  - **Ảnh:** `<div class="art-frame"><img src="slides_assets/<ten_file>" alt="..."></div>`
  - **Video:** `<div class="art-frame"><video src="slides_assets/<ten_file>.mp4" autoplay loop muted playsinline></video></div>`
  - **Ảnh nền toàn slide:** Thuộc tính `data-background-image="slides_assets/<ten_file>" data-background-opacity="0.25~0.35"` trên thẻ `<section>`.

---

## SLIDE 1 — P1: Giới Thiệu Tổng Quan & Dẫn Dắt

- **Layout:** `.hero-wrap` (căn trái) + Ảnh nền toàn màn hình.
- **Tag:** `P1 • Giới thiệu tổng quan` (mặc định `cyan`)
- **Tiêu đề lớn (`.brand-title`):** `2BallsImpact`
- **Phụ đề (`.hero-sub`):** `SHADOW FIGHT: DUEL OF SPHERES`
- **Media (Ảnh nền toàn slide):**
  - *Vị trí:* `data-background-image="slides_assets/slide1_overview.jpg"` (`opacity: 0.34`) — *Có thể thay bằng video trailer ngắn `data-background-video`.*
  - *Mô tả:* Key art / cảnh đối đầu đặc trưng phong cách Neon Thủy Mặc.
- **Nội dung chính (`.hero-hook`):**
  > Điều gì xảy ra khi nhịp đánh chiến thuật của **Shadow Fight** kết hợp với tạo hình chiến binh hình cầu tối giản, đồ họa **Neon Thủy Mặc** và chế độ **Săn Boss Co-op**?
- **KPI Pills (`.kpi-row`):**
  1. (`cyan`) **Unity 6** — URP 2D HDR Bloom
  2. (`amber`) **9 Vũ khí** — 11 Tuyệt kỹ tự chọn
  3. (`crimson`) **21 Màn** — Cốt truyện 6 Chương
  4. (`emerald`) **1–4P** — PvP & Co-op Boss Raid

---

## SLIDE 2 — P2: Lý Do Chọn Xây Dựng Tựa Game

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P2 • Động lực phát triển` (`cyan`)
- **Tiêu đề:** `Vì sao chọn xây dựng 2BallsImpact?`
- **Media (Cột phải — `.art-frame`):**
  - *File hiện tại:* `slides_assets/slide2_vision.jpg` *(khuyến khích nâng cấp thành video gameplay ngắn quay cảnh Dash 8 hướng + combo Katana/Thương)*.
  - *Mô tả:* Chiến binh hình cầu lướt 8 hướng, chém Katana và đâm Thương.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`cyan`) **Chiến đấu tối giản, đọc chiêu chuẩn xác:** Tạo hình **chiến binh hình cầu** loại bỏ chi tiết thừa, làm nổi bật **hitbox, đường kiếm & nhịp Dash 360°**.
  2. (`amber`) **Tự do phối ghép lối chơi:** Kết hợp **9 hệ vũ khí** và **11 tuyệt kỹ** để tạo phong cách riêng: áp sát, phản đòn hay cấu rỉa tầm xa.
  3. (`emerald`) **Trải nghiệm trọn vẹn Solo lẫn Co-op:** Không chỉ dừng ở đối kháng 1v1, game mở rộng sang **Cốt truyện minh oan** và **Boss Raid 4 người**.

---

## SLIDE 3 — P2: Những Vấn Đề Thực Tế & Giải Pháp

- **Layout:** `.split-grid.reverse` (Media trái — Chữ phải)
- **Tag:** `P2 • Thách thức & Kiến trúc` (`crimson`)
- **Tiêu đề:** `Những vấn đề thực tế & Giải pháp`
- **Media (Cột trái — `.art-frame.crimson`):**
  - *File hiện tại:* `slides_assets/slide3_solutions.jpg` *(có thể thay bằng video clip khoảnh khắc Perfect Parry làm choáng đối thủ)*.
  - *Mô tả:* Va chạm Perfect Parry với khiên lục giác vàng xanh giữa hai chiến binh.
- **Nội dung (Cột phải — `.points-stack` với badge `Vấn đề` / `Giải pháp`):**
  1. (`crimson`) **Vấn đề:** Spam đòn đánh thiếu chiều sâu → **Giải pháp:** Hệ thống **Thể lực (Stamina)**, Đỡ thường & **Perfect Parry (0.18s)** làm choáng + hồi Mana.
  2. (`amber`) **Vấn đề:** Hiệu ứng & Sprite ban đầu thô, rối mắt → **Giải pháp:** **URP 2D HDR Bloom**, bộ VFX 512px tách lớp & Sprite Boss/Vũ khí nguyên khối sắc nét.
  3. (`cyan`) **Vấn đề:** Độ trễ Online & loạn khung hình map 50m → **Giải pháp:** **Mirror Host-Authoritative (30Hz)**, Client Visual Proxy & **Camera Raid** bám mục tiêu.

---

## SLIDE 4 — P3.1: Các Tiện Ích Trong Game

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P3 • Chế độ & Tiện ích` (`cyan`)
- **Tiêu đề:** `Tiện ích hỗ trợ: Sổ tay, Luyện tập & Đấu máy`
- **Media (Cột phải — `.art-frame`):**
  - *File hiện tại:* `slides_assets/slide4_utilities.jpg` *(có thể thay bằng video thao tác mở Sổ tay `[F1]` và test combo trong Training)*.
  - *Mô tả:* Võ đường luyện tập với hình nộm hologram và biểu tượng vũ khí, sổ tay.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`cyan`) **Sổ Tay Võ Học [F1]:** Tra cứu trực tiếp cơ chế chiến đấu, thông số **9 vũ khí, 11 kỹ năng & 5 map** mọi lúc kể cả trong trận. *(Lưu ý sửa lỗi lặp chữ trong `index.html` dòng 397 nếu có).*
  2. (`emerald`) **Chế Độ Luyện Tập (Training):** Chuyển nhanh **Bot 3 trạng thái** (Đứng yên / Tự đỡ / Đánh trả) và hồi đầy HP/Mana để test combo.
  3. (`amber`) **Đấu Với Máy & 2P Chung Máy:** **AI Bot 3 cấp độ** (Dễ – Vừa – Khó), hỗ trợ 2 người chung bàn phím & **Vote Map 50/50** công bằng.
  4. (`violet`) **Demo Mod [F2] tách biệt:** Công cụ hỗ trợ trình diễn/QA nhanh (Mở màn, God Mode, One-Shot), tự động khóa cứng ở Online PvP.

---

## SLIDE 5 — P3.2: Chế Độ Online & PvP 1v1

- **Layout:** `.split-grid.reverse` (Media trái — Chữ phải)
- **Tag:** `P3 • Chế độ chơi` (`cyan`)
- **Tiêu đề:** `Chế độ Online & PvP 1v1`
- **Media (Cột trái — `.art-frame`):**
  - *File hiện tại:* `slides_assets/slide5_online_pvp.jpg` *(có thể dùng video highlight 1 round đấu Bo3 trên map Cyber City)*.
  - *Mô tả:* Đấu trường Cyber City 1v1 giữa chiến binh song đao và cung thủ năng lượng.
- **Nội dung (Cột phải — `.points-stack`):**
  1. (`cyan`) **Kết nối Steam P2P & LAN/IP:** Tạo phòng hoặc tìm Lobby qua **Mirror + FizzySteamworks / KCP**, hỗ trợ cả Host-Client và Dedicated Server.
  2. (`crimson`) **Đối kháng Best of 3 kịch tính:** Chiến đấu trên **5 đấu trường 34m** có sàn 1 chiều, ống phóng phản trọng lực & lõi năng lượng.
  3. (`amber`) **Tùy biến & Công bằng:** Xem trước nhân vật real-time, chống trùng màu Neon và khóa toàn bộ trang bị độc quyền của Boss Cuối.

---

## SLIDE 6 — P3.3: Chế Độ Offline — Story Mode (21 Màn)

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P3 • Chế độ chơi` (`amber`)
- **Tiêu đề:** `Chế độ Offline: Story Mode (21 Màn)`
- **Media (Cột phải — `.art-frame.amber`):**
  - *File hiện tại:* `slides_assets/slide6_story_mode.jpg` *(có thể dùng video montage cutscene Ken Burns + đối đầu Elite Boss)*.
  - *Mô tả:* Hành trình 6 chương từ Thác Bích Thủy, Huyết Đền, Lò Rèn, Thành phố Cyber tới Đại Điện Hoàng Kim.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`amber`) **Hành trình minh oan Thái Cổ Môn:** Hóa thân đệ tử bị gài bẫy sát sư, lần theo tà khí đỏ sẫm để đoạt lại bảo vật **Ảnh Tâm Ngọc**.
  2. (`crimson`) **6 Chương – 5 Elite Boss bản sắc riêng:** Vượt qua *Bích Thủy Thác, Huyết Đền, Lò Rèn, Thành Trì Cyber, Hành Lang Tinh Tú* tới **Đại Điện Hoàng Kim**.
  3. (`cyan`) **Di sản Elite & Dẫn truyện Thủy Mặc:** Mở khóa **5 Vũ khí & 5 Tuyệt kỹ Elite**, kèm Cutscene Ken Burns và hộp thoại chân dung tách biệt.

---

## SLIDE 7 — P3.4: Chế Độ Boss Raid (1/2) — Tổng Quan & Lobby 1v4 Online

> *Tích hợp từ `longLe.md` (Slide 1): Tập trung giới thiệu mô hình phòng 4 người, Lobby Real-Time 3 màn hình và Đấu trường 50m.*

- **Layout:** `.split-grid.reverse` (Media trái — Chữ phải)
- **Tag:** `P3 • Boss Raid (1v4 Online)` (`crimson`)
- **Tiêu đề:** `Chế độ Boss Raid: Phòng 4P & Lobby Real-Time`
- **Media (Cột trái — `.art-frame.crimson`):**
  - *File nền sẵn có:* `slides_assets/slide7_boss_raid.jpg` *(nên thay/bổ sung bằng **ảnh ghép hoặc video quay Lobby 3 màn hình + cảnh vào trận 50m**)*.
  - *Chi tiết ảnh/video cần chụp (theo `longLe.md`):*
    - **Ảnh/Video #1 (Lobby):** Màn hình Lobby Boss Raid hiển thị thanh chọn `Solo 1P / Steam 4P / LAN 4P`, danh sách phòng (3 slot Chiến binh + Khán giả) và bảng chọn Boss.
    - **Ảnh/Video #2 (3 Slot Preview):** Cận cảnh 3 thẻ nhân vật `Slot 1 / 2 / 3` live preview song song với vũ khí, màu sắc khác nhau và trạng thái `Ready`.
    - **Ảnh/Video #3 (Toàn cảnh 50m):** 3 chiến binh dàn đội hình đối đầu 1 Boss khổng lồ trên đấu trường `50m` có 4 bệ nhảy và hiệu ứng Neon Thủy Mặc.
- **Nội dung (Cột phải — `.points-stack`):**
  1. (`crimson`) **Phòng 4 Người (Không Bot AI):** Tối đa **4 người chơi thật** (**1–3 Chiến binh** đánh chính + **Khán giả** theo dõi), hỗ trợ **Solo 1P / Steam / LAN** và đổi vai trực tiếp trong Lobby.
  2. (`amber`) **Lobby Trang Bị Real-Time 3 Màn Hình:** 3 khung preview chạy song song; đổi **Skin, Màu sắc, 9 Vũ khí & 11 Tuyệt kỹ** cập nhật tức thì lên mọi màn hình (khóa trang bị Boss Cuối).
  3. (`cyan`) **Đấu Trường 50m & Camera Co-op:** Mở rộng lên **`RaidArena 50m`** (5 chủ đề màu theo 5 Elite + 4 bệ nhảy); mỗi máy tự bám khung hình **(Local Player + Boss)**.

---

## SLIDE 8 — P3.4: Chế Độ Boss Raid (2/2) — Cơ Chế Chiến Đấu & Vinh Danh

> *Tích hợp từ `longLe.md` (Slide 2): Đi sâu vào cơ chế phối hợp trong trận, đồng bộ mạng và bảng tổng kết.*

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P3 • Boss Raid (Combat & Sync)` (`crimson`)
- **Tiêu đề:** `Cơ chế Chiến đấu Co-op & Vinh danh Đội hình`
- **Media (Cột phải — `.art-frame.crimson`):**
  - *File gợi ý:* `slides_assets/slide8_boss_raid_combat.mp4` *(khuyến khích dùng **video gameplay 10–15s** thể hiện đủ 3 khoảnh khắc dưới đây, hoặc ghép 3 ảnh chụp màn hình)*.
  - *Chi tiết ảnh/video cần chụp (theo `longLe.md`):*
    - **Ảnh/Video #4 (Multi-Bar & Enrage):** Thanh **HP Boss nhiều tầng (`×3`)** ở đỉnh màn hình cùng khoảnh khắc Boss gầm phóng sóng chấn động **Enrage Burst**.
    - **Ảnh/Video #5 (Aggro & Revive):** Một chiến binh có biểu tượng **`🎯` (mục tiêu Aggro)** đang giữ Boss, trong khi đồng đội đứng trong **vòng sáng vàng cứu hộ (`✚`)** hồi sinh người bị gục.
    - **Ảnh/Video #6 (Victory Screen):** Màn hình **Kết Quả Raid** hiển thị thời gian hạ Boss và bảng thống kê đóng góp từng người chơi.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`crimson`) **Boss Tiến Hóa Theo Số Người:** Thanh máu **Multi-Bar (`×1/×2/×3`)** kèm **Enrage Burst** (+8% tốc đánh Boss, hồi +100 HP cả đội); tăng scale/sát thương và bật **Kháng Choáng** từ 2P+.
  2. (`amber`) **Dynamic Aggro & Cứu Đồng Đội:** Boss chuyển mục tiêu mỗi **`2.8s`** (`🎯`), tắt **Friendly Fire**; khi về `0 HP` sẽ **Gục Ngã**, đồng đội đứng trong vòng vàng **`3.0s`** để hồi sinh **`45% HP`** (**3 lượt chung/trận**).
  3. (`emerald`) **Đồng Bộ Zero-Desync & Bảng Vinh Danh:** **Host-Authoritative** đồng bộ tức thì Telegraph, Laser, Cột Đá, Vũng Dung Nham; cuối trận vinh danh **Tổng sát thương, Combo cao nhất, Parry & Số lần cứu đồng đội**.

---

## SLIDE 9 — Kết Thúc & Live Demo

- **Layout:** `.hero-wrap` (căn giữa) + Ảnh nền toàn màn hình.
- **Tag:** `Sẵn sàng trải nghiệm` (`emerald`)
- **Tiêu đề lớn (`.brand-title`):** `Live Demo & Q&A`
- **Phụ đề (`.hero-sub`):** `Cảm ơn thầy cô và các bạn đã lắng nghe!`
- **Media (Ảnh nền toàn slide):**
  - *Vị trí:* `data-background-image="slides_assets/slide1_overview.jpg"` (`opacity: 0.25`)
- **KPI Pills (`.kpi-row`):**
  1. (`cyan`) **Training & [F1]** — Test Parry & Combo
  2. (`amber`) **Story Mode** — Cutscene & Elite Boss
  3. (`crimson`) **PvP / Boss Raid** — Co-op Steam & LAN
