# PART 3 — Chế Độ Online & PvP

> **Phạm vi:** Trình bày tổng quan chế độ Online & PvP, kiến trúc mạng 3 lớp và 2 chế độ kết nối linh hoạt (**Steam P2P** vs. **LAN**).

---

## Slide 1: Tổng quan Part 3 — Chế độ Online & PvP

- **Layout:** Bố cục tổng quan 3 thẻ `.point-card` (1 cột hoặc 3 thẻ song song)
- **Tag:** `P3 • Online & PvP (1/3)` (`cyan`)
- **Tiêu đề (`.slide-title`):** `Tổng quan Part 3 — Chế độ Online & PvP`
- **Nội dung (3 điểm chính — `.points-stack`):**
  1. (`cyan`) **Kiến trúc mạng 3 lớp (3-Layer Networking Stack):** Kết hợp **Mirror**, **Steamworks.NET** và **FizzySteamworks**.
  2. (`amber`) **Kết nối xuyên mạng (Cross-Network Connectivity):** Cho phép kết nối **P2P** qua Internet mượt mà nhờ **Steam** mà **không cần port forwarding**.
  3. (`emerald`) **Chế độ PvP linh hoạt (Flexible PvP Modes):** Hỗ trợ chuyển đổi linh hoạt giữa chơi **Online (Steam)** và **Nội bộ (LAN)**.

---

## Slide 2: Kiến trúc mạng Online (3-Layer Tech Stack)

- **Layout:** Bố cục 3 thẻ trực quan xếp 3 cột hoặc 3 hàng (`.points-stack` / 3 visual cards), ghép cặp từng ảnh asset với vai trò tương ứng
- **Tag:** `P3 • Online & PvP (2/3)` (`cyan`)
- **Tiêu đề (`.slide-title`):** `Kiến trúc mạng Online (3-Layer Tech Stack)`
- **Media & Nội dung (3 thẻ `.point-card` kèm ảnh):**
  1. (`cyan`) **Mirror Networking — Multiplayer Core** (`slides_assets/3_2.png`)
     - *Ảnh:* `slides_assets/3_2.png` — *Banner Unity + Mirror Networking.*
     - Quản lý phiên **Host/Client**, spawn **network object** và đồng bộ trạng thái. Khắc phục giới hạn mặc định chỉ chạy **LAN** của Mirror bằng cách kết hợp với **Steam**.
  2. (`amber`) **Steamworks.NET — Steam API Integration** (`slides_assets/3_1.png`)
     - *Ảnh:* `slides_assets/3_1.png` — *Banner Steamworks.*
     - Kết nối **Unity** với dịch vụ **Steam** để lấy `SteamID`, hồ sơ người chơi và các tiện ích mạng của Steam.
  3. (`emerald`) **FizzySteamworks — P2P Transport Bridge** (`slides_assets/3_3.png`)
     - *Ảnh:* `slides_assets/3_3.png` — *Card repository GitHub FizzySteamworks.*
     - Đóng vai trò cầu nối truyền tải mạng giữa **Mirror** và **Steamworks.NET**, cho phép truyền dữ liệu **Peer-to-Peer (P2P)** qua Internet mượt mà **không cần port forwarding**.

---

## Slide 3: Chế độ kết nối linh hoạt (Steam vs. LAN)

- **Layout:** `.split-grid` (Chữ trái — Media phải)
- **Tag:** `P3 • Online & PvP (3/3)` (`cyan`)
- **Tiêu đề (`.slide-title`):** `Chế độ kết nối linh hoạt (Steam vs. LAN)`
- **Nội dung (Cột trái — `.points-stack`):**
  1. (`cyan`) **Steam Mode (Online / Cross-Network):**
     - Kết nối người chơi mọi nơi qua **Internet**, không cần cấu hình IP thủ công hay **port forwarding**.
     - Tận dụng hạ tầng **Steam P2P relay** cho các trận PvP ổn định, độ trễ thấp.
  2. (`emerald`) **LAN Mode (Local Network):**
     - Kết nối trực tiếp trong cùng mạng **Wi-Fi / Router** nội bộ.
     - **Không phụ thuộc Internet** hay tài khoản Steam, mang lại độ phản hồi gần như tức thì.
- **Media (Cột phải — `.art-frame`):**
  - *Visual Placeholder:* `[Chèn ảnh chụp màn hình UI trong game (in-game UI screenshot)]` — Menu chọn chế độ kết nối PvP hiển thị trực quan 2 tùy chọn: **Host/Join via Steam** vs. **Host/Join via LAN**.
