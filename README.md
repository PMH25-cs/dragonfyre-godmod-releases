<div align="center">

<img src="./assets/hero_banner.jpg" alt="Cisco DragonFyre GodMod V3.1 Banner" width="100%" />

# 🐉 Cisco DragonFyre GodMod — Bản Reconfig Cá Nhân

**Một bản tinh chỉnh & mở rộng mang đậm dấu ấn cá nhân dựa trên nền tảng kiệt tác _Cisco's Fantasy Medieval RPG [Dragonfyre]_**

<p>
  <a href="https://github.com/PMH25-cs/dragonfyre-godmod-releases/releases/latest">
    <img src="https://img.shields.io/badge/Phiên_Bản-V3.1_Latest-d4a24c?style=for-the-badge&logo=github&logoColor=white" alt="Version V3.1" />
  </a>
  <img src="https://img.shields.io/badge/Minecraft-1.20.1-52a535?style=for-the-badge&logo=minecraft&logoColor=white" alt="Minecraft 1.20.1" />
  <img src="https://img.shields.io/badge/Forge-47.4.29-1f3a60?style=for-the-badge" alt="Forge 47.4.29" />
  <img src="https://img.shields.io/badge/Mods-353_JARs-7c3aed?style=for-the-badge" alt="353 Mods" />
  <img src="https://img.shields.io/badge/Việt_Hóa-54.433_Chuỗi_(228_Mod)-da251d?style=for-the-badge" alt="Vietnamese Localization" />
  <img src="https://img.shields.io/badge/Launcher-CiscoLauncher_v1.9.0-0ea5e9?style=for-the-badge" alt="CiscoLauncher v1.9.0" />
</p>

<p>
  <a href="#-lời-ngỏ--khuyến-nghị-trải-nghiệm-bản-gốc">Lời Ngỏ & Bản Gốc</a> •
  <a href="#-tổng-quan-dự-án">Tổng Quan</a> •
  <a href="#-tâm-điểm-v31--5-thần-khí-tối-thượng">5 Thần Khí V3.1</a> •
  <a href="#-hệ-thống-endgame--ải-pantheon-iv">Hóa Thần & Ải I–V</a> •
  <a href="#-cân-bằng-chiến-đấu--sửa-lỗi-cốt-lõi">Cân Bằng & Vá Lỗi</a> •
  <a href="#-việt-hóa-toàn-diện--bách-khoa-song-ngữ">Việt Hóa</a> •
  <a href="#-ciscolauncher-v190--tối-ưu-đa-cấu-hình">CiscoLauncher</a> •
  <a href="#-hướng-dẫn-tải--cài-đặt">Cài Đặt</a> •
  <a href="#-nhật-ký-phiên-bản-v20--v31">Changelog</a>
</p>

</div>

---

## 💬 Lời Ngỏ & Khuyến Nghị Trải Nghiệm Bản Gốc

> [!IMPORTANT]
> **Hãy trải nghiệm bản modpack gốc trước khi thử bản reconfig này!**
>
> **Cisco DragonFyre GodMod** là một **dự án reconfig cá nhân được thực hiện cho vui (*fan-made for fun*)** dựa trên sở thích chơi game cá nhân, với mục tiêu tinh chỉnh độ cân bằng thực chiến, xử lý các điểm gây khó chịu ở giai đoạn cuối game, bổ sung trải nghiệm Việt hóa dễ tra cứu và sáng tạo thêm nhánh nội dung endgame phát triển tiếp từ nền tảng sẵn có.
>
> Nếu bạn chưa từng chơi qua bản gốc, mình **thực sự khuyên bạn nên tải và trải nghiệm phiên bản chính thức của tác giả Cisco trên CurseForge trước** để cảm nhận trọn vẹn tinh thần nguyên bản, đồng thời ủng hộ tác giả gốc cùng cộng đồng các nhà phát triển mod:
>
> 👉 **Modpack gốc chính thức:** [**Cisco's Fantasy Medieval RPG [Dragonfyre] trên CurseForge**](https://www.curseforge.com/minecraft/modpacks/ciscos-fantasy-medieval-rpg-dragonfyre)

> [!NOTE]
> **Triết lý của bản Reconfig này:**
> - **Không phá vỡ linh hồn bản gốc** — Giữ nguyên cốt truyện, cấu trúc thế giới, hệ thống mod nền và toàn bộ tên gốc tiếng Anh của vật phẩm/quái vật để người chơi dễ tra cứu trong JEI/EMI.
> - **Cân bằng có chiều sâu thay vì "buff vô tội vạ"** — Loại bỏ các tình huống ức chế (Boss giảm sát thương gần về 0 vì *Adaptive* không trần, tự đánh tự chết vì phản sát thương, trang sức Curios lỗi chỉ số khi vào lại world, rương hầm ngục rơi nhầm đồ cuối game...), đồng thời đặt **điều kiện mở khóa cực kỳ khắc nghiệt** cho mọi trang bị & kỹ năng tối thượng.
> - **Phát triển mở rộng cho giai đoạn hậu kỳ (Post-Endgame)** — Dành cho những ai đã đi hết hành trình nguyên bản và muốn tiếp tục chinh phục các thử thách mới như **5 Thần Khí Tối Thượng**, **Cổng Boss Rush**, **Ải V — Vô Thượng Cảnh Giới** cùng hệ thống kỹ năng **Ý Chỉ Thần Quyền (Cấp I–V)**.

---

## 📊 Tổng Quan Dự Án

| Hạng Mục | Chi Tiết Thực Tế Trong Bản V3.1 |
| :--- | :--- |
| **Nền Tảng** | Minecraft **1.20.1** · Minecraft Forge **47.4.29** |
| **Quy Mô Mod** | **353 mods** (bao gồm **2 mod Java tùy chỉnh**: `dragonfyre_astral` & `dragonfyre_effect_fix`) |
| **Hệ Thống KubeJS Tùy Chỉnh** | **35 scripts** (`4` startup · `20` server · `11` client) viết chuẩn Strict Rhino ES5 |
| **Hệ Thống Boss & Phần Thưởng** | **116 Boss** phân chuẩn **5 Bậc (Tier 1–5)**: `24` T1 · `36` T2 · `36` T3 · `17` T4 · `3` T5 |
| **Kho Vũ Khí Mở Rộng** | **13 Vũ Khí Thức Tỉnh (Awakened · 4 Sockets)** + **5 Thần Khí Tối Thượng (Celestial Relics V3.1)** |
| **Đấu Trường & Cổng Thử Thách** | **10 Custom Gateways** (Pantheon I–IV, Boss Rush, Endless Arena...) + **Ải V: Vô Thượng Cảnh Giới** |
| **Nhiệm Vụ & Hướng Dẫn** | **22 chương FTB Quests** + **3 bộ sách Patchouli song ngữ** + Lệnh tra cứu `/tra` ngay trong game |
| **Gói Việt Hóa (`ZZZ_CiscoRPG_ViVN`)** | **54.433 chuỗi dịch thuật** phủ **228 namespace** (giữ tên gốc tiếng Anh để tra cứu) |
| **Launcher & Tối Ưu Hóa** | **CiscoLauncher v1.9.0** — Tự cập nhật Delta Patch, xác thực SHA-256 **9.487 tệp**, **5 hồ sơ đồ họa** (chạy mượt từ máy 8 GB RAM không Shader) |

### 🗺️ Sơ Đồ Lộ Trình Tiến Cấp (Progression Flow)

```mermaid
flowchart LR
    A["Khám Phá & 22 Chương<br/>FTB Quests"] --> B["Chinh Phục 116 Boss 5 Bậc<br/>& 13 Vũ Khí Thức Tỉnh"]
    B --> C["Thức Tỉnh Ý Chỉ Thần Quyền<br/>(Cấp 1–4) & Ải Pantheon I–IV"]
    C --> D["Rèn Khối Frigidium &<br/>Celestial Sovereign Ingot"]
    D --> E["5 Thần Khí Tối Thượng V3.1<br/>(Điều Kiện Cực Khó)"]
    E --> F["Ải V: Vô Thượng Cảnh Giới<br/>(Descended Cisco & Fell King)"]
    F --> G["Ý Chỉ Thần Quyền Cấp V<br/>+ Giải Ấn Vật Phẩm"]
```

---

## ✨ Tâm Điểm V3.1 — 5 Thần Khí Tối Thượng & Vật Phẩm Đặc Biệt

Phiên bản **V3.1** tái thiết kế toàn bộ nhánh chế tạo cuối game, bổ sung 2 vật phẩm rèn cốt lõi cùng 5 Thần Khí Tối Thượng sở hữu **5 bộ chiêu thức hoàn toàn khác biệt**, **điều kiện sử dụng cực khó** và khả năng **xuyên cơ chế chống sốc sát thương của Boss** (trong khi vẫn giữ nguyên các hiệu ứng cường hóa/chuyển pha của Boss).

### 🧊 Vật Phẩm Đặc Biệt Mới

| Vật Phẩm | ID | Công Thức Chế Tạo (Bàn Chế Tạo 3×3) | Vai Trò |
| :--- | :--- | :--- | :--- |
| **Khối Frigidium** | `kubejs:frigidium_block` | `9× Frigidium Ingot` (có thể tách ngược lại 9 thỏi) | Lõi nén siêu lạnh làm trung tâm chế tạo hợp kim tối thượng |
| **Celestial Sovereign Ingot** | `kubejs:celestial_sovereign_ingot` | **4 góc:** `4× Nether Star` · **Giữa:** `1× Khối Frigidium` · **Trái/Phải:** `2× Radiant Ruby` · **Trên/Dưới:** `1× Tablet of Ascension` + `1× Tablet of Descension` | Nguyên liệu đặc biệt bắt buộc để rèn toàn bộ 5 Thần Khí Tối Thượng |

<details>
<summary>📐 Xem sơ đồ bàn chế tạo 3×3 của <code>Celestial Sovereign Ingot</code></summary>

```text
┌───────────────────┬─────────────────────┬───────────────────┐
│   Nether Star     │ Tablet of Ascension │   Nether Star     │
├───────────────────┼─────────────────────┼───────────────────┤
│   Radiant Ruby    │   Frigidium Block   │   Radiant Ruby    │
├───────────────────┼─────────────────────┼───────────────────┤
│   Nether Star     │ Tablet of Descension│   Nether Star     │
└───────────────────┴─────────────────────┴───────────────────┘
```

</details>

### ⚔️ Chi Tiết 5 Thần Khí Tối Thượng (3 Sockets Pre-Forged)

Mọi Thần Khí đều được nâng cấp trực tiếp từ **Vũ Khí Thức Tỉnh (Awakened)** kết hợp `2× Celestial Sovereign Ingot` và nguyên liệu endgame riêng. Ở chế độ Sinh Tồn, người chơi **bắt buộc đạt đủ điều kiện** mới có thể sử dụng đòn đánh thường, nội tại và tuyệt kỹ (chế độ Sáng Tạo tự động bỏ qua để thử nghiệm).

| Thần Khí | Nguyên Liệu Nâng Cấp (9 Ô) | Điều Kiện Sở Hữu | Tuyệt Kỹ Chủ Động & Cơ Chế Đặc Trưng |
| :--- | :--- | :--- | :--- |
| **🏹 Astral Horizon Bow**<br/>*Cung Chân Trời Tinh Tú* | `Awakened Rainfall Serenity` + `4× Dark Nether Star` + `2× Dreadsteel Ingot` + `2× Celestial Sovereign Ingot` | • HP ≥ `500`<br/>• Full 4 món **Fallen Hero+**<br/>• Cây kỹ năng PST **110/110** | **Vũ Trụ Vẫn Lạc** *(Hiến tế 25% HP tối đa · CD 120s)*<br/>• Bắn thường đạt **×1.5 sát thương Rainfall Serenity**, phóng **3 Quả Cầu Tinh Tú** tự lao vào mục tiêu (mỗi quả tối thiểu 3.000 sát thương phép + 20% HP tối đa sát thương chuẩn) gây đóng băng hoàn toàn hoặc tỏa khí Pastel xung quanh khi hạ gục tức thì.<br/>• **Hào quang dải chuyển Pastel 7 màu** bao quanh cung cùng vòng phép ngang 2 tầng & tinh thể băng 3D (dựng bằng Java renderer riêng `dragonfyre_astral`).<br/>• Giáng thương gây **10.000 sát thương vật lý + 70% HP tối đa sát thương chuẩn** xuyên cơ chế chống sốc Boss, **bất động 3s mọi mục tiêu** bất kể kháng choáng, kèm rung chấn & hất tung đất đá.<br/>• Đào hố sâu phủ **Đá Mặt Trăng nứt hóa thạch**: trong **60 giây đầu** (đếm ẩn) kết liễu tức thì mọi sinh vật trong hố trừ Boss Tier 3+; sau 60 giây hóa thành **Đất Thánh vĩnh viễn** vươn cao >100 block mờ dần lên bầu trời khiến sinh vật bước vào bị lơ lửng ~2 block trong tư thế nghiêng dãy dụa. |
| **🔥 Solaris Cataclysm Blade**<br/>*Nhật Thực Phá Thiên Kiếm* | `Awakened Solaris` + `2× Dark Nether Star` + `2× Ignitium Ingot` + `2× Radiant Sunshard` + `2× Celestial Sovereign Ingot` | • HP ≥ `550`<br/>• Full 4 món **Fell King+**<br/>• PST **110/110**<br/>• Đã hạ gục **Ignis** | **Hồng Liên Thái Dương** *(Hiến tế 20% HP tối đa · CD 90s)*<br/>• Xoay **6 cánh quạt dung nham quỹ đạo** quét đốt, xóa sạch khiên Absorption & xé giáp địch (3 đợt 2.500 phép + 4% HP chuẩn).<br/>• Kết thúc bằng vụ nổ **Siêu Tân Tinh** (`12.000` vật lý + `55% HP` chuẩn xuyên chống sốc Boss), tự nhận lá chắn **40% HP (tối đa 500)** + Kháng Chịu III (10s).<br/>• Nội tại: Miễn nhiễm lửa/dung nham, dấu ấn 3 đòn nổ, khiên 15% HP khi hạ gục. |
| **🩸 Abyssal Eclipse Scythe**<br/>*Lưỡi Hái Vực Thẳm Thu Hồn* | `Awakened Keres` + `2× Cursium Ingot` + `2× Dreadsteel Ingot` + `2× Dark Core` + `2× Celestial Sovereign Ingot` | • HP ≥ `520`<br/>• Full 4 món **Fallen Hero+**<br/>• PST **110/110**<br/>• Hạ ≥ **20 loại Boss** | **Huyết Nguyệt Đoạn Hồn** *(Hiến tế 30% HP hiện tại · CD 100s)*<br/>• Bắn **Xích Huyết nối liền tối đa 8 mục tiêu**, kéo chậm về phía chủ nhân, khóa hồi máu (`Grievous V`) và hút sinh lực liên tục.<br/>• Giật đứt xích chém trăng (`10.000` vật lý + `60% HP` chuẩn xuyên chống sốc) và **hành quyết tức thì** mục tiêu thường còn dưới `30% HP`, hồi 35% HP cho bản thân.<br/>• Nội tại: Tích Hồn (+3% sát thương & +2% hút máu/tầng), chém lan bán nguyệt & **Hộ Thân Hư Không** chống chết sốc. |
| **⚡ Tempest Sovereign Halberd**<br/>*Lôi Đế Bá Thương* | `Awakened Ceraunus` + `2× Storm Core` + `2× Lightning Dragonsteel` + `2× Chaos Ingot` + `2× Celestial Sovereign Ingot` | • HP ≥ `500`<br/>• Full 4 món **Sylvi / Bjorn+**<br/>• PST **110/110**<br/>• Tỷ lệ chí mạng ≥ **100%** | **Thiên Phạt Cửu Lôi** *(Hiến tế 20% HP tối đa · CD 95s)*<br/>• Hóa ảnh lôi bất tử **chớp nháy xuyên qua tối đa 6 mục tiêu**, sau đó đáp về vị trí cũ dựng **Lồng Điện Từ Geodesic** (R=14m) **trói thần 2.5s** bất kể kháng choáng.<br/>• Xả 3 nhịp xung sét rồi giáng **Pháo Thiên Đỉnh** (`11.000` vật lý + `58% HP` chuẩn xuyên chống sốc Boss).<br/>• Nội tại: Miễn nhiễm sét, giảm 50% sát thương rơi, sét lan 4 mục tiêu & đòn thứ 4 gọi thiên lôi tăng tốc đánh/di chuyển. |
| **⏳ Chronos Eternity Staff**<br/>*Quyền Trượng Thời Không Vĩnh Hằng* | `Awakened Blood Staff` + `2× Eldritch Manuscript` + `2× Dark Nether Star` + `2× Miracle Powder` + `2× Celestial Sovereign Ingot` | • HP ≥ `500`<br/>• Full 4 món **Ascended Hero+**<br/>• PST **110/110**<br/>• Mana tối đa ≥ **800** | **Nghịch Chuyển Nhân Quả** *(Hiến tế 25% HP tối đa + 50% Mana · CD 120s)*<br/>• **Ngưng đọng thời gian tuyệt đối 3.5s** toàn bộ kẻ địch, Boss và đạn bay trong bán kính 18m; ấn định **Dấu Ấn Vang Vọng** ghi nhận 100% sát thương gây ra trong thời gian dừng.<br/>• Phá vỡ thời không gây `10.000` phép + `55% HP` chuẩn + **150% tổng sát thương đã ghi nhận**, đồng thời **phục hồi 100% Máu + 100% Mana** (cả Iron's Spellbooks & Ars Nouveau) cho người thi triển.<br/>• Nội tại: Nhịp Thời Gian giảm 3s toàn bộ hồi chiêu & hồi 15% Mana mỗi 5 đòn/phép; **Đảo Ngược Thời Gian** cứu tử 1 lần mỗi 60s. |

<details>
<summary>🗡️ Danh sách đầy đủ 13 Vũ Khí Thức Tỉnh (Boss-Forged Awakened Weapons · 4 Sockets sẵn)</summary>

Được rèn từ vũ khí gốc kết hợp tinh hoa Boss (Ignitium, Witherite, Abyssal Egg, Cursium...) làm bước đệm trước khi chạm tới 5 Thần Khí Tối Thượng:

1. **Awakened Hearthflame** (`simplyswords:hearthflame`) — Sóng Lửa AoE & Blazing Brand
2. **Awakened Sunfire** (`simplyswords:sunfire`) — Solar Flare & tự hồi máu + Giáp Hấp Thụ
3. **Awakened Harbinger** (`simplyswords:harbinger`) — Wither Shock & Xé Giáp (Armor Corrosion)
4. **Awakened Livyatan** (`simplyswords:livyatan`) — Abyssal Burn & Sóng Triều làm chậm AoE
5. **Awakened Soulrender** (`simplyswords:soulrender`) — Soul Curse khóa hồi máu & Hút Sinh Lực
6. **Awakened Solaris** (`celestisynth:solaris`) — Solar Nova AoE 5 block → *Nền nâng cấp Solaris Cataclysm Blade*
7. **Awakened Frostbound** (`celestisynth:frostbound`) — Đóng băng & sát thương băng tinh
8. **Awakened Keres** (`celestisynth:keres`) — Xé hồn & hút máu → *Nền nâng cấp Abyssal Eclipse Scythe*
9. **Awakened Rainfall Serenity** (`celestisynth:rainfall_serenity`) — Phục hồi sức mạnh cung thiên thạch → *Nền nâng cấp Astral Horizon Bow*
10. **Awakened Ceraunus** (`cataclysm:ceraunus`) — Lôi kích cường hóa → *Nền nâng cấp Tempest Sovereign Halberd*
11. **Awakened Shattered Greatsword** — Trọng kiếm phá giới
12. **Awakened Moonlight Greatsword** — Kiếm khí nguyệt quang
13. **Awakened Blood Staff** (`irons_spellbooks:blood_staff`) — Trượng huyết thuật → *Nền nâng cấp Chronos Eternity Staff*

</details>

---

## 👑 Hệ Thống Endgame — Ý Chỉ Thần Quyền & Ải Pantheon I–V

### ⚡ Ý Chỉ Thần Quyền (Godslayer Progression · Cấp 0 → V)
- Mở khóa qua chuỗi khảo nghiệm chinh phục Boss cuối game thay vì nhận dễ dàng quá sớm; có **HUD hiển thị riêng** và **phím tắt kích hoạt nhanh** cùng cơ chế **Tích Nộ giảm hồi chiêu**.
- Hỗ trợ chuyển đổi tự do giữa **3 Con Đường Thần Ước (Covenants)**:
  - 🔴 **Phá Giới (`Worldbreaker`)** — Tối đa hóa uy lực bùng nổ & phá phòng thủ.
  - 🔵 **Tinh Tú (`Astral`)** — Tối ưu nhịp hồi chiêu, năng lượng & cơ động.
  - 🟡 **Thánh Thuẫn (`Aegis`)** — Gia tăng khả năng sinh tồn, bất tử & chống sốc.

### 🏛️ 10 Cổng Thử Thách & Đấu Trường Ải V — Vô Thượng Cảnh Giới
- **Ải Pantheon I – IV** (`pantheon_trial_1..4`): Bắt buộc vượt theo đúng thứ tự tuần tự với đội hình đánh đôi Boss hoàn chỉnh.
- **2 Cổng Boss Rush Mới**: *Dragon & Leviathan Rush* và *Shadow & Obliterator Rush*, cùng **Đấu Trường Vô Tận (`pantheon_endless_arena`)**, *Cisco Ultra Gate*, *Gods Arena Gate*, *Large Cataclysm Gate*.
- **Ải V — Vô Thượng Cảnh Giới (`pantheon_trial5_ascension.js`)**:
  - Tự động kiến tạo **Đấu Trường Phế Tích bán kính 50 block** theo từng vòng mượt mà (không giật server), có thanh kiếm & mũi tên cắm nghiêng rải khắp chiến trường và **Kết Giới Năng Lượng** ngăn quái ngoài can thiệp.
  - Thử thách kép: **Áp Lực Chư Thần** (áp chế kỹ năng kích hoạt lặp lại, đòi hỏi kỹ năng giao tranh thực thụ) song hành cùng hào quang **Ý Chí Vượt Thần** (+50% toàn diện chỉ số cho người chơi).
  - Sau khi đánh bại song thần **Descended Cisco & Fell King**, cả hai hóa thành **Tượng Đài Thần Ngã Quỵ Chống Kiếm Bất Tử** lưu vĩnh viễn trên chiến trường.
  - Phần thưởng tối thượng: **Ý Chỉ Thần Quyền Cấp V**, **Phúc Lành Hóa Thần ×2**, **2 Bộ Trang Bị Tối Thượng** (0 hiệu ứng bất lợi / 0 lời nguyền / 0 ô chết) và **Cơ Chế Giải Ấn theo từng người chơi** (mở khóa lại các vật phẩm từng bị phong ấn sau khi chứng đạo).

---

## ⚖️ Cân Bằng Chiến Đấu & Sửa Lỗi Cốt Lõi

Một phần lớn công sức của bản reconfig này tập trung vào việc làm cho các trận chiến trung – cuối game **công bằng, rõ ràng, đã tay và không còn lỗi kỹ thuật khó chịu**:

- **Boss Combat Overhaul v1 (`boss_combat_overhaul_v1.js`)**:
  - Nén mềm sát thương đột biến theo đường cong EMA ở các trận Boss đỉnh cao (*Descended Cisco* & *Pantheon IV*) để trận đấu không kết thúc trong 1 giây vô nghĩa, kèm ngưỡng chuyển giai đoạn (65% / 30% HP) có chấn động cảnh báo.
  - Đòn trọng kích có vòng cảnh báo (telegraph) trực quan, không làm mòn độ bền giáp, tôn trọng khung bất tử của **Combat Roll** và **Totem**; né đòn chuẩn sẽ mở trạng thái **Boss Sơ Hở** để phản công.
- **Trị Dứt Điểm L2Hostility Adaptive (`adaptive_cap_fix.js`)**:
  - Áp trần **5 cộng dồn** (giảm sát thương tối đa 47.8% thay vì tụt gần về 0%), thêm **ICD 0.75s**, miễn cộng dồn cho mũi tên phụ của *Rainfall Serenity*, tự giảm dần sau 3s và reset hoàn toàn sau 8s.
- **Cân Bằng 116 Boss 5 Bậc & Kho Báu (`coop_boss_scaling.js`, `boss_rewards_v25.js`)**:
  - Phân chuẩn 5 bậc thưởng rõ rệt + quà **Hạ Lần Đầu** cho từng loại Boss; Boss xuất hiện tự nhiên ngoài bản đồ chỉ trao gói Kho Báu 1 lần/người chơi trong khi Boss triệu hồi hợp lệ luôn giữ đủ thưởng.
  - Làm sạch toàn bộ rương kho báu công trình (kể cả Hang Rồng & The End) để đồ cuối game phải có được bằng thực lực thay vì "mò rương trúng số".
  - Nâng cấp độ bền, giáp & máu tối đa cho các bộ giáp từ **Fallen Hero** trở lên (*Fallen Hero, Fell King, Ascended Hero, Sovereign Ascendant, Descended Hero*) và giới hạn sát thương phản nhận vào để không còn cảnh "tự đánh tự chết".
- **Sửa Hàng Loạt Lỗi Kỹ Thuật Nền**:
  - Sửa triệt để lỗi **trang sức Curios mang Affix/Ngọc Apotheosis không kích hoạt chỉ số lúc mới vào world** (`fix_curios_apoth_login_sync.js`).
  - Khắc phục lỗi xuyên phòng thủ của *Dementor* (`dementor_fix.js`), lỗi hiệu ứng mồ côi (`dragonfyre_effect_fix` & `fix_orphaned_effects_watchdog.js`), tầm nhìn dung nham (`spellstone_lava_vision_fix.js`), cộng hưởng phép thuật **Ars Nouveau × Iron's Spellbooks** (`archmage_resonance.js`), và tối ưu cache Passive Skill Tree / Tom's Storage / Apotheosis Tooltip để mở kho đồ cực mượt.

---

## 🇻🇳 Việt Hóa Toàn Diện & Bách Khoa Song Ngữ

- **Gói Tài Nguyên `ZZZ_CiscoRPG_ViVN`**: Phủ **54.433 chuỗi dịch thuật** trên **228 namespace** mod.
- **Nguyên tắc "Giữ Tên Gốc — Dịch Nội Dung"**:
  - Toàn bộ tên vật phẩm, khối, sinh vật giữ nguyên tiếng Anh chuẩn để bạn gõ tìm trong **EMI / JEI** hay tra wiki quốc tế không bị lệch từ khóa.
  - Toàn bộ mô tả kỹ năng, hiệu ứng trạng thái, thuộc tính RPG, thành tựu, **22 chương nhiệm vụ FTB Quests** và giao diện được biên tập tiếng Việt tự nhiên, đồng nhất thuật ngữ.
- **3 Bộ Sách Patchouli Song Ngữ**:
  1. `starter_guide` — Cẩm nang tân thủ & làm quen cơ chế RPG.
  2. `master_guide` — Hướng dẫn nâng cao về Ngọc khảm, Reforge, Affix, Ma Pháp & Boss.
  3. `cisco_encyclopedia` — Bách khoa toàn thư đầy đủ về vật phẩm hiếm, giáp cuối game, Thần Khí và các nhánh bí mật (mở khóa dần theo tiến trình để giữ sự bất ngờ!).

---

## 🚀 CiscoLauncher v1.9.0 & Tối Ưu Đa Cấu Hình

Modpack đi kèm launcher viết riêng **`CiscoLauncher.exe`** (Windows, gọn nhẹ `21.46 MB`) giúp cài đặt, tối ưu máy và cập nhật chỉ với 1 cú nhấp chuột:

- **🔄 Tự Cập Nhật Thông Minh (Delta Patch + SHA-256)**:
  - Tự động phát hiện phiên bản mới qua GitHub Releases. Nếu bạn đang ở bản cũ (`V2.6` → `V3.0`), launcher chỉ tải gói **Delta Patch ~119–133 MB** thay vì tải lại toàn bộ ~1.35 GB.
  - Kiểm tra toàn vẹn **9.487 tệp** theo mã băm **SHA-256** và tự động sửa tệp hỏng/thiếu.
  - **Bảo vệ an toàn 100%** thư mục thế giới (`saves/`), cài đặt phím/đồ họa cá nhân (`options.txt`), screenshot và cấu hình riêng của người chơi.
- **✨ Giao Diện Hiện Đại & Trợ Lý 3D Mascot**:
  - 5 cảnh nền động có thể chuyển đổi nhanh + tự động tạm dừng nền khi chuyển tab để tiết kiệm GPU/CPU.
  - Tích hợp **Trợ lý 3D Mascot** tương tác trực quan với **18 mô hình sẵn có** (`6` YSM Anime · `5` Boss của modpack · `7` Classic) và hỗ trợ thêm model **Yes Steve Model (YSM)** tùy chỉnh.
- **🎛️ 5 Hồ Sơ Tối Ưu Sẵn Có + 8 Chế Độ Shader**:

| Hồ Sơ (Preset) | Phần Cứng Khuyên Dùng | RAM JVM | Tầm Nhìn (RD) | Shader & Gói 3D |
| :--- | :--- | :---: | :---: | :--- |
| **Siêu Nhẹ (`ultra_low`)** | Laptop 8 GB RAM / Card onboard | `4.0 GB` | `5 chunks` | Tắt Shader & gói 3D phụ *(giữ 100% Việt hóa · 45–60+ FPS)* |
| **Nhẹ (`potato`)** | iGPU / Máy 8 GB RAM | `4.5 GB` | `6 chunks` | Tắt Shader & gói 3D phụ *(60+ FPS ổn định khi đánh Boss)* |
| **Cân Bằng (`balanced`)** | GTX 1050–1660 / 12–16 GB RAM | `6.0 GB` | `8 chunks` | Tùy chọn Shader nhẹ (Mellow / MakeUp Combat 60+ FPS) |
| **Cao (`high`)** | RTX 2060 / 3050 / 3060 / 16–24 GB RAM | `8.0 GB` | `10 chunks` | Complementary High mượt khi giao tranh |
| **Tối Đa (`ultra`)** | RTX 3070+ / 4060+ / 24–32 GB RAM | `10.0 GB` | `14 chunks` | Complementary Ultra điện ảnh + đầy đủ hiệu ứng 3D |

---

## 💻 Bảng Lệnh Tiện Ích Trong Game

Toàn bộ các lệnh hỗ trợ người chơi dưới đây đều dùng được trực tiếp trong game mà **không yêu cầu quyền OP**:

| Lệnh | Công Dụng |
| :--- | :--- |
| `/tra <từ khóa>` · `/wiki <từ khóa>` · `/hieuung <từ khóa>` | Tra cứu tức thì Bách Khoa Modpack ngay trong khung chat (hiệu ứng, L2Hostility Traits, Boss, 5 hướng build, Ngọc/Affix, Thần Khí...). |
| `/dame` · `/chiso` *(thêm `full` để xem chi tiết)* | Phân tích chính xác sức đánh thực tế (tính đủ Overcrit Apothic ×0.85, Xuyên Giáp/Toughness, phép thuật, chế độ vũ khí đang cầm). |
| `/tiendo` · `/tiendo boss` · `/progress` | Xem tổng quan tiến độ L2Hostility, 16 Mắt End Remastered, Vũ Khí Thức Tỉnh và danh sách Boss đã hạ theo 5 Bậc. |
| `/thanquyen` · `/godskill` | Quản lý Ý Chỉ Thần Quyền (xem cấp độ, đổi Thần Ước `covenant`, ẩn/hiện HUD, tắt nhạc, tùy chỉnh phá địa hình...). |
| `/bosstest` | Kiểm tra trạng thái & báo cáo thống kê hệ thống cân bằng Boss Combat Overhaul v1. |

---

## 📥 Hướng Dẫn Tải & Cài Đặt

### Yêu Cầu Hệ Thống Tối Thiểu
- **Hệ điều hành:** Windows 10 / 11 (64-bit)
- **RAM:** Tối thiểu **8 GB** (chọn preset *Siêu Nhẹ* hoặc *Nhẹ* trong CiscoLauncher) · Khuyên dùng **16 GB+**
- **Java:** Java 17 (64-bit) — tự động nhận diện bởi CiscoLauncher

### Cách 1: Cài Đặt & Cập Nhật Tự Động Bằng `CiscoLauncher.exe` *(Khuyên Dùng)*
1. Tải **`CiscoLauncher.exe`** từ mục [**Releases mới nhất (V3.1)**](https://github.com/PMH25-cs/dragonfyre-godmod-releases/releases/latest).
2. Đặt `CiscoLauncher.exe` vào một thư mục riêng không có dấu tiếng Việt (ví dụ `D:\DragonFyre GodMod\`) và mở chạy.
3. Launcher sẽ tự kết nối tới kênh cập nhật chính thức, tải toàn bộ gói cài đặt (hoặc chỉ tải gói **Delta Patch** nếu máy đã có bản cũ), tự kiểm tra **SHA-256** và cài sẵn Forge `47.4.29`.
4. Chọn **Hồ Sơ Tối Ưu** phù hợp cấu hình máy trong tab **Tối Ưu**, nhập tên người chơi và nhấn **Vào Game**.

### Cách 2: Tải Thủ Công Gói Đầy Đủ (Full Pack) Hoặc Bản Vá (Delta Patch)

Tất cả các tệp phát hành đều được lưu trữ công khai tại [**GitHub Releases — Tag `v3.1`**](https://github.com/PMH25-cs/dragonfyre-godmod-releases/releases/tag/v3.1):

| Gói Tải | Dung Lượng | Ghi Chú |
| :--- | :---: | :--- |
| `CiscoLauncher.exe` *(v1.9.0)* | `21.46 MB` | Trình khởi chạy, tối ưu máy & tự cập nhật (kèm file `.sha256`) |
| `DragonFyre_GodMod_V3.1_Full_part1.zip` + `part2.zip` | `836.54 MB` + `513.54 MB` | Trọn bộ cài mới hoàn chỉnh V3.1 (giải nén đè cùng 1 thư mục) |
| `DragonFyre_GodMod_V3.0_to_V3.1_Patch.zip` | `119.05 MB` | Gói nâng cấp nhanh từ V3.0 → V3.1 *(có sẵn gói từ V2.6 / V2.7 / V2.8 / V2.8.1)* |
| `release_channel.json` & `modpack_manifest.json` | `~1.03 MB` | Chỉ mục phát hành & bảng kiểm tra SHA-256 của toàn bộ 9.487 tệp |

---

<details>
<summary>🛠️ Kiến Trúc Kỹ Thuật (Dành Cho Developer & Modpack Tinkerer)</summary>

### 1. Hai Java Mod Tùy Chỉnh (Forge 1.20.1)
- **`dragonfyre_astral-1.20.1-5.0.0.jar`** *(mã nguồn tại `tools/astral_forge`)*:
  - Dựng lớp `AstralBow` kế thừa trực tiếp `BowItem` với bộ guard điều kiện đồng bộ server↔client (`astral_access`), ngăn desync kéo cung & mũi tên ảo.
  - Hệ thống `AstralOrbs` phóng 3 quả cầu tinh tú tự định vị, có bảo vệ Boss Trial 5 / Tượng Đài Bất Tử và xử lý sát thương riêng cho Ender Dragon.
  - Bộ renderer 3D tùy biến (`Stage`, `Light`, `BowAuraArt`, `ChargeVeil`, `SanctuaryArt`, `OrbVfx`, `SanctuaryEntityMixin`) vẽ dải sáng Pastel 7 màu, vòng phép ngang 2 tầng, tinh thể băng 3D và cột sáng Hóa Đất Thánh mờ dần không giới hạn kèm tạo dáng lơ lửng dãy dụa tự khôi phục `zRot`.
- **`dragonfyre_effect_fix-1.20.1-1.0.0.jar`**: Vá lỗi hiệu ứng tồn dư / tương thích môi trường Forge 1.20.1.

### 2. Hệ Thống 35 KubeJS Scripts (Strict Rhino ES5)
- **Startup (`4`):** `dragonfyre_weapons_init.js`, `godslayer_init.js`, `carpgitemmod.js`, `log_noise_filter.js`
- **Server (`20`):** `dragonfyre_custom_weapons.js`, `godslayer_and_godhood.js`, `pantheon_trial5_ascension.js`, `boss_combat_overhaul_v1.js`, `coop_boss_scaling.js`, `boss_rewards_v25.js`, `awakened_weapons.js`, `adaptive_cap_fix.js`, `archmage_resonance.js`, `endgame_armor_and_combat_balance.js`, `rainfall_rebalance.js`, `dementor_fix.js`, `fix_curios_apoth_login_sync.js`, `fix_orphaned_effects_watchdog.js`, `perf_pst_bonus_cache.js`, `player_damage_inspector.js`, `progression_tracker.js`, `modpack_wiki_search.js`, `coop_offline_lan.js`, `recipe_fixes.js`
- **Client (`11`):** `dragonfyre_weapons_vfx.js`, `dragonfyre_weapons_tooltip.js`, `godslayer_hud_keybind.js`, `godslayer_vfx.js`, `godslayer_tooltip.js`, `pantheon_trial5_vfx.js`, `compact_health_bar.js`, `equipment_tooltip_enhancer.js`, `perf_toms_terminal_cache.js`, `perf_tooltip_socket_cache.js`, `spellstone_lava_vision_fix.js`

</details>

---

## 📜 Nhật Ký Phiên Bản (`v2.0` → `v3.1`)

<details open>
<summary><strong>🔥 V3.1 — Đại Tu Astral Horizon Bow, Vật Phẩm Đặc Biệt Mới & 5 Thần Khí Tối Thượng (Hiện Tại)</strong></summary>

- Tái thiết kế toàn diện **Astral Horizon Bow** (hào quang Pastel 7 màu, vòng phép ngang 2 tầng, 3 quả cầu tinh tú đóng băng/tỏa khí, thương phạt xuyên cơ chế chống sốc Boss, đào hố Đá Mặt Trăng 60s kết liễu thường rồi hóa Đất Thánh vĩnh viễn vươn cao mờ dần lên bầu trời).
- Bổ sung **Khối Frigidium** & **Celestial Sovereign Ingot**, làm mới công thức 9 ô cho toàn bộ 5 Thần Khí từ vũ khí Awakened.
- Thiết kế **5 tuyệt kỹ hoàn toàn tách biệt** cùng điều kiện sở hữu cực khó, tối ưu sâu hiệu năng render Java 3D + server tick và nâng cấp **CiscoLauncher v1.9.0**.

</details>

<details>
<summary><strong>👑 V3.0 — Ải V Vô Thượng Cảnh Giới, Thần Quyền Cấp V, Giải Ấn & Đại Tu Nhiệm Vụ Cuối Game</strong></summary>

- Ra mắt **Ải V — Vô Thượng Cảnh Giới** với đấu trường phế tích R=50 riêng, cơ chế *Áp Lực Chư Thần* vs *Ý Chí Vượt Thần*, 2 vị thần ngã quỵ chống kiếm bất tử, **Ý Chỉ Thần Quyền Cấp V** và cơ chế **Giải Ấn** tự động theo tiến trình.
- Áp dụng vượt **Ải Pantheon I–IV** tuần tự với đội hình đánh đôi Boss, bổ sung khảo nghiệm bắt buộc mở khóa Thần Quyền và đồng bộ 3 bộ sách Patchouli + lệnh `/tra`.

</details>

<details>
<summary><strong>⚡ V2.8.1 — Tối Ưu Hiệu Năng Toàn Diện & Sửa Lỗi Đồng Bộ Chỉ Số Curios</strong></summary>

- Bổ sung cache thông minh cho tooltip/ngọc Apotheosis & Passive Skill Tree, lọc log rác giúp mở kho đồ và tìm kiếm EMI/JEI mượt hơn rõ rệt.
- Khắc phục triệt để lỗi trang sức Curios không kích hoạt chỉ số Affix/Ngọc lúc mới tải thế giới chơi đơn.
- Nâng cấp 5 hồ sơ tối ưu đồ họa trong CiscoLauncher.

</details>

<details>
<summary><strong>💎 V2.8 — Làm Sạch Rương Kho Báu, Quà Boss 5 Bậc & Hoàn Thiện Việt Hóa</strong></summary>

- Loại bỏ đồ Boss và trang bị cuối game khỏi rương công trình thường; áp dụng cơ chế quà Boss 1 lần ngoài bản đồ cùng bảng thưởng 5 bậc chuẩn.
- Đại tu 5 Thần Khí riêng với hoạt ảnh kéo dây cung, combo Better Combat và rèn sẵn 3 ô khảm.
- Biên tập lại bản dịch nhóm mod *BetterEnd, BetterNether, YUNG's Better\*, BetterCombat*, FTB Quests và sửa thành tựu dạng mã.

</details>

<details>
<summary><strong>🛡️ V2.7 — Boss Combat Overhaul v1 & Giao Diện Menu Chính Mới</strong></summary>

- Triển khai **Boss Combat Overhaul v1** cho *Descended Cisco* & *Ải Pantheon IV* (EMA nén mềm sát thương, ngưỡng chuyển pha, đòn trọng kích có cảnh báo, tôn trọng Combat Roll & Totem, trạng thái Boss Sơ Hở, lệnh `/bosstest`).
- Làm mới giao diện màn hình chính & nâng cấp tính năng tự cập nhật an toàn trên CiscoLauncher.

</details>

<details>
<summary><strong>⚔️ V2.6 → V2.0 — Nền Tảng Việt Hóa, 13 Vũ Khí Thức Tỉnh, Adaptive Fix & Cân Bằng Tổng Thể</strong></summary>

- **V2.6:** Ra mắt 5 Thần Khí riêng, thêm 4 Vũ Khí Thức Tỉnh mới (*Awakened Ceraunus, Shattered Greatsword, Moonlight Greatsword, Blood Staff*), lệnh `/tiendo boss` và 2 Cổng Boss Rush.
- **V2.5:** Giới hạn sát thương phản nhận vào, nâng cấp giáp từ *Fallen Hero+* trở lên, sửa tầm nhìn dung nham, cân bằng The End và thêm quà Hạ Lần Đầu cho từng Boss.
- **V2.4:** Cân chỉnh máu Rồng & Boss lớn, hỗ trợ Co-op cho Cổng Thử Thách, bổ sung chế độ *Siêu Nhẹ* cho máy 8 GB RAM không Shader.
- **V2.3:** Cố định trần *L2Hostility Adaptive* không tụt sát thương về 0, khôi phục *Rainfall Serenity*, ra mắt lệnh `/dame` & `/chiso`.
- **V2.2 – V2.0:** Xây dựng nền tảng gói Việt hóa lớn + 3 bộ sách Patchouli, thêm bàn tách phù phép & gói mô hình 3D, tinh chỉnh Apotheosis, Origins và 19 Phúc Lành Thần Linh.

</details>

---

## 🙏 Ghi Nhận & Bản Quyền

- **Toàn bộ sự trân trọng gửi tới tác giả gốc `Cisco`** đã tạo nên **Cisco's Fantasy Medieval RPG [Dragonfyre]** — nền tảng tuyệt vời làm cảm hứng cho toàn bộ bản reconfig này. Một lần nữa, **hãy trải nghiệm và ủng hộ bản gốc tại [CurseForge](https://www.curseforge.com/minecraft/modpacks/ciscos-fantasy-medieval-rpg-dragonfyre)**!
- **Bản quyền các Mod, Resource Packs & Shaders** thuộc hoàn toàn về các tác giả gốc (Apotheosis, L_Ender's Cataclysm, Celestisynth, Iron's Spells 'n Spellbooks, Ars Nouveau, L2Hostility, Passive Skill Tree, Ice and Fire, Simply Swords, Origins, Better Combat, Gateways to Eternity, FTB Quests, Patchouli, KubeJS, v.v.).
- Dự án này được làm **phi thương mại, vì đam mê cá nhân và chia sẻ niềm vui chơi game**. Mọi góp ý về cân bằng hoặc báo lỗi đều rất được hoan nghênh qua mục **Issues**!

---

<div align="center">
  <sub>Crafted with passion for personal fun · Built upon <strong>Cisco's Fantasy Medieval RPG [Dragonfyre]</strong></sub>
</div>
