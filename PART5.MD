# PART 5 — Chế Độ Offline: Story Mode (21 Màn)

> **Phạm vi:** Trình bày chi tiết chế độ **Story Mode** (trọng tâm phần chơi Offline) gồm **4 slide** nối tiếp nhau bằng hiệu ứng **Morph (`data-auto-animate`)** kèm thanh tiến trình 4 chặng (`01 Cốt truyện → 02 5 Elite → 03 Chiến thuật → 04 Boss cuối`): Tổng quan & Cốt truyện (video), Cấu trúc màn chơi & 5 Elite Boss, Chiến thuật – Tiến trình – Phần thưởng, và Cao trào trận chiến Boss cuối.

---

## Slide 1: Tổng quan & Cốt truyện

- **Layout:** `.split-grid` (Nội dung trái — Video phải)
- **Tag:** `P3 • Story Mode (1/4)` (`amber`)
- **Tiêu đề (`.slide-title`):** `Tổng quan & Cốt truyện`
- **Media (Cột phải — `.art-frame.amber`):**
  - *Video giới thiệu cốt truyện:* `slides_assets/5_story_intro.mp4` (`data-autoplay autoplay loop muted playsinline controls`).
  - *Mô tả:* Video mở đầu dẫn dắt biến cố Đêm Trăng Máu và hành trình minh oan trong Story Mode.
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`amber`) **Bối cảnh:** Hóa thân **đệ tử thân truyền** của môn phái cổ xưa canh giữ bảo vật quý giá.
  2. (`crimson`) **Biến cố Đêm Trăng Máu:** Mắc bẫy rời vị trí → **Sư phụ bị sát hại**, mất bảo vật, bị vu oan phản bội.
  3. (`cyan`) **Hành trình minh oan:** Trốn chạy truy đuổi, buộc đối đầu **Đại Sư Huynh** và ngăn chặn **âm mưu đen tối**.

---

## Slide 2: Cấu trúc màn chơi & 5 Elite Boss

- **Layout:** `.story-stack-wrap` (Tiêu đề trên — Lưới 5 ảnh Elite ở giữa — 2 thẻ tóm tắt bên dưới)
- **Tag:** `P3 • Story Mode (2/4)` (`amber`)
- **Tiêu đề (`.slide-title`):** `Cấu trúc màn chơi & 5 Elite Boss`
- **Media (Giữa — 5 ảnh các màn Elite):**
  - `slides_assets/5_elite1_man4.png` — *Màn 4: Đại Sư Huynh (Elite 1 — Truyền Nhân Thái Cổ Môn).*
  - `slides_assets/5_elite2_man8.png` — *Màn 8: Thủ Lĩnh Huyết Nguyệt (Elite 2 — Chủ Nhân Cổ Đền).*
  - `slides_assets/5_elite3_man12.png` — *Màn 12: Tổng Quản Lò Rèn (Elite 3 — Đại Sư Xương Đúc Hoàng Gia).*
  - `slides_assets/5_elite4_man16.png` — *Màn 16: Thống Lĩnh Cận Vệ Cyber (Elite 4 — Chỉ Huy Thành Trì Công Nghệ).*
  - `slides_assets/5_elite5_man20.png` — *Màn 20: Hộ Vệ Tinh Tú (Elite 5 — Kẻ Canh Giữ Ngưỡng Cửa Thần Giới).*
- **Nội dung (Bên dưới — 2 ý trọng tâm):**
  1. (`amber`) **5 chương chính (20 màn):** Mỗi chương gồm **3 màn lính thường** và **1 màn Elite lớn**.
  2. (`crimson`) **Thiết kế Elite riêng biệt:** Mỗi Elite sở hữu **vũ khí, kỹ năng và cơ chế chiến đấu** riêng.

---

## Slide 3: Chiến thuật, Tiến trình & Phần thưởng

- **Layout:** `.split-grid.reverse` (Ảnh trái — Nội dung phải)
- **Tag:** `P3 • Story Mode (3/4)` (`cyan`)
- **Tiêu đề (`.slide-title`):** `Chiến thuật, Tiến trình & Phần thưởng`
- **Media (Cột trái — `.art-frame.amber`):**
  - `slides_assets/5_story_hub.png` — *Giao diện chọn chương cốt truyện, xem tóm tắt đã giải mã và danh sách màn chơi.*
- **Nội dung (Cột phải — `.points-stack`):**
  1. (`amber`) **Tùy biến & Thử thách:** Đổi tự do **vũ khí, kỹ năng** trước mỗi màn; độ khó cao buộc tối ưu trang bị.
  2. (`crimson`) **Độ khó & Manh mối:** **Chỉ số & AI** tăng dần theo chương; thắng mỗi màn/chương mở thêm manh mối mới.
  3. (`emerald`) **Phần thưởng Elite → PvP:** Hạ Elite mở khóa **vũ khí & kỹ năng riêng** (đã cân bằng), dùng tự do ở cả **PvP**.

---

## Slide 4: Cao trào — Trận chiến Boss cuối

- **Layout:** `.split-grid` (Nội dung trái — Ảnh lớn phải)
- **Tag:** `P3 • Story Mode (4/4)` (`crimson`)
- **Tiêu đề (`.slide-title`):** `Cao trào — Trận chiến Boss cuối`
- **Media (Cột phải — `.art-frame.crimson`):**
  - `slides_assets/5_final_boss_man21.png` — *Màn 21: Hoàng Đế Phán Quyết — Boss cuối — Vị Vua Hắc Hóa tại Đại Điện Hoàng Kim.*
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`crimson`) **Vị Vua Hắc Hóa (Màn 21):** Xuất hiện sau khi vượt qua trọn vẹn **5 chương (20 màn chính truyện)**.
  2. (`amber`) **Bộ chiêu độc quyền:** Sở hữu **vũ khí và tuyệt kỹ riêng** chỉ dành cho Boss cuối tại Đại Điện Hoàng Kim.
  3. (`emerald`) **Mở khóa toàn bộ cốt truyện:** Hạ Boss cuối giúp xâu chuỗi tình tiết và **thấu hiểu tận gốc mọi mâu thuẫn**.

---

## Ghi chú lời thuyết trình (Bản đầy đủ)

> Đây là trọng tâm trong phần Offline của game. Người chơi sẽ điều khiển nhân vật chính — đệ tử thân truyền của một môn phái cổ xưa đang canh giữ một món bảo vật quý giá. Vào một đêm trăng máu định mệnh, nhân vật chính khi đang canh giữ bảo vật cùng sư phụ đã tự ý bỏ vị trí để đi làm một nhiệm vụ giả; khi quay về thì sư phụ đã bị sát hại còn bảo vật đã bị đánh cắp. Nhân vật chính bị gán cho danh xưng kẻ phản bội, phải liên tục trốn chạy khỏi sự truy đuổi và thậm chí phải tiêu diệt chính anh ruột cũng là đại sư huynh của mình. Qua mỗi cuộc phiêu lưu, nhân vật chính càng khám phá ra chân tướng của sự việc và những bí mật khổng lồ bị chôn giấu. Cuộc hành trình ban đầu là quá trình đi tìm lại công lý rồi báo thù kẻ vu oan bản thân, nhưng càng về sau nhân vật chính càng dấn thân sâu vào công cuộc ngăn chặn một âm mưu khủng khiếp nhằm bảo vệ nhân loại.
>
> Phần cốt truyện gồm có 5 chương chính, mỗi chương gồm 3 màn đánh lính nhỏ và 1 màn đánh Elite lớn, mỗi Elite sẽ có một vũ khí riêng, một skill riêng và một cơ chế đặc biệt. Trước mỗi màn, ta đều có thể chọn lại skill, vũ khí như trong chế độ PvP; độ khó của mỗi màn — đặc biệt là màn cuối chương — đều ở mức khó nên ta có thể chơi lại nhiều lần từ đó rút ra một bộ trang bị hợp lý.
>
> Mỗi khi đánh thắng 1 màn, nhân vật chính sẽ mở khóa thêm những thông tin quan trọng và nếu vượt qua 1 chương, chúng ta sẽ biết được 1 manh mối quan trọng dẫn đến chương tiếp theo; độ khó của mỗi chương là tăng dần, không chỉ là tăng dần chỉ số của Elite mà còn có sự tăng tiến trong trí tuệ của AI. Để cân bằng lại sức mạnh thì nhân vật chính cũng sẽ mở khóa vũ khí và skill sau khi đánh bại 1 Elite tương ứng; các vũ khí hay skill này sẽ được cân bằng lại chỉ số cho phù hợp nhưng chúng vẫn có những điểm mạnh so với những tùy chọn mặc định. Những vũ khí và skill của Elite cũng được mở khóa hoàn toàn trong các chế độ PvP để người chơi tự do trải nghiệm.
>
> Sau khi kết thúc 5 chương và 20 màn chính truyện, nhân vật chính sẽ chạm trán Boss cuối — Vị Vua Hắc Hóa có vũ khí và chiêu thức độc quyền. Nếu có thể vượt qua được Boss cuối, ta sẽ mở khóa hoàn toàn cốt truyện, khi đó ta có thể nhìn lại và xâu chuỗi các tình tiết để hiểu được tận gốc những mâu thuẫn đã xảy ra.
