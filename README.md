# DEEPCORE — Thợ Đào Vực Thẳm ⛏️

Game 2D thể loại **đào mỏ (mining / idle-RPG nhẹ)** kiểu *Motherload*, side-scroll, chạy **ngay trên trình duyệt** bằng **Phaser 3 + React + Vite + TypeScript + Tailwind CSS**. Không cần cài engine hay plugin — chỉ cần `npm install && npm run build`.

---

## 1. Chạy nhanh

```bash
npm install        # cài phụ thuộc (đã gồm phaser)
npm run dev        # chạy dev server (http://localhost:5173)
# hoặc build production
npm run build      # xuất ra dist/index.html (single-file, chạy được ngay)
npm run preview    # xem thử bản build
```

Sau khi build, mở `dist/index.html` (bản build gộp toàn bộ vào một file) là chơi được ngay.

---

## 2. Điều khiển

| Phím | Hành động |
|------|-----------|
| **WASD / Mũi tên** | Di chuyển & đào ô liền kề theo hướng |
| **Space** | Đào ô theo hướng đang bấm (mặc định đào xuống) |
| **Chuột trái** | Click vào ô liền kề để đào |
| **E** | Khi ở hàng mặt đất → lên trạm bán hàng |
| Nút **🏠 Về mặt đất** | Lên mặt đất bất cứ lúc nào (giữ nguyên túi đồ) |

Trọng lực nhẹ: nhân vật tự rơi xuống ô trống bên dưới.

---

## 3. Vòng lặp gameplay

Đào khoáng sản dưới hầm → mang lên **bán tại Shop** → mua **nâng cấp** (cuốc, sách enchant, đèn pin, bình oxy, thức ăn, thuốc) → đào **sâu hơn**, kiếm nhiều hơn, độ khó tăng dần.

- **Oxy** hao dần theo thời gian, càng sâu càng nhanh. Hết oxy → **máu** giảm. Máu = 0 → **chết, mất toàn bộ túi đồ** (không mất tiền/nâng cấp).
- **Năng lượng đào** tốn mỗi nhát cuốc, hồi dần theo thời gian.
- **Vật phẩm ẩn**: bạn KHÔNG biết ô chứa gì cho tới khi đào trúng — trừ khi dùng thuốc **Kính thần** (peek độ hiếm ô sắp đào).
- Tự động **lưu tiến trình** (localStorage) mỗi 8 giây và khi lên/xuống hầm.

---

## 4. Nội dung

- **50 vật phẩm / 7 bậc độ hiếm**: Common → Uncommon → Rare → Epic → Legendary → Mythical → **Prismatic** (hiệu ứng cầu vồng lấp lánh khi rơi ra).
- Mỗi vật phẩm có **1–5 sao** ngẫu nhiên nhân hệ số giá: 1★×1 · 2★×1.5 · 3★×2.2 · 4★×3.5 · 5★×6.
- **7 cấp cuốc**, **4 loại sách enchant** (May Mắn / Bền Bỉ / Tốc Độ / Tiết Kiệm Năng Lượng), **3 đèn pin**, **5 bình oxy**, **3 loại thức ăn**, **10 loại thuốc boost** (tốc độ, oxy, may mắn, hồi máu, Kính thần).
- **4 tầng độ sâu**: Tầng nông (0–10) · Tầng trung (11–30) · Tầng sâu (31–60) · **Vực thẳm** (61+) — càng sâu càng cứng, hao oxy nhanh, ra đồ hiếm nhiều.
- **Sổ khoáng (Codex)** + thống kê đã đào theo độ hiếm (achievement nhẹ).

---

## 5. Cấu trúc mã nguồn

Toàn bộ dữ liệu (vật phẩm, giá, cuốc, sách, thuốc, cấu hình tầng) nằm ở **file JSON riêng** — không hardcode trong logic:

```
src/
├─ App.tsx                     # điều phối Menu → Mặt đất → Hầm
├─ components/
│  ├─ HUD.tsx                  # thanh oxy/máu/năng lượng, tiền, độ sâu, túi, thuốc nhanh
│  └─ Shop.tsx                 # màn mặt đất + shop (8 tab) + codex
├─ hooks/useGameState.ts       # đồng bộ state game với React
└─ game/
   ├─ data/
   │  ├─ items.json            # 50 vật phẩm + 7 độ hiếm + hệ số sao
   │  ├─ shop.json             # cuốc / sách / đèn / oxy / thức ăn / thuốc
   │  └─ config.json           # kích thước thế giới, tầng độ sâu, chỉ số người chơi
   ├─ audio/Sfx.ts             # âm thanh WebAudio (không cần file asset)
   ├─ scenes/MineScene.ts      # cảnh Phaser: đào tile, di chuyển, ánh sáng, hiệu ứng
   ├─ PhaserGame.ts            # khởi tạo Phaser + cầu nối event tới React
   └─ systems/                 # các module độc lập, dễ mở rộng
      ├─ GameState.ts          # trạng thái trung tâm + event emitter
      ├─ RaritySystem.ts       # độ hiếm, bảng rơi, số sao, hệ số giá
      ├─ MiningSystem.ts       # xử lý đào, sinh khoáng ngẫu nhiên
      ├─ InventorySystem.ts    # túi đồ, bán, mất đồ khi chết
      ├─ ShopSystem.ts         # mua bán & nâng cấp
      ├─ OxySystem.ts          # oxy, tiêu hao theo độ sâu
      ├─ HealthSystem.ts       # máu, sinh lực, xử lý chết
      ├─ PotionSystem.ts       # 10 loại thuốc boost
      └─ SaveSystem.ts         # lưu/nạp localStorage
```

### Muốn thêm khoáng sản / cuốc / thuốc mới?
Chỉ cần sửa `src/game/data/*.json` — không phải đụng vào logic.

---

## 6. Ghi chú về assets

Game dùng **hình khối vẽ bằng code (Phaser Graphics)**, **emoji làm icon vật phẩm**, và **âm thanh tổng hợp bằng WebAudio** → không kèm file ảnh/âm thanh nặng, tải nhanh, chạy offline. Đây là các "placeholder asset" hoàn chỉnh; bạn có thể thay bằng sprite/âm thanh thật trong `MineScene.ts` (preload) và `Sfx.ts` nếu muốn.

---

## 7. Nền tảng đã chọn

**Phaser.js (Phaser 3)** — chạy ngay trên trình duyệt, không cần cài đặt engine.

Chúc bạn đào được viên Prismatic ✨!
