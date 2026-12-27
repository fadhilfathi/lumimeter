<a id="lumimeter"></a>

<div align="center">

# LumiMeter

[![Version](https://img.shields.io/badge/Version-1.0.6-e6be6a?style=for-the-badge)](https://github.com/fadhilfathi/lumimeter/releases/tag/v1.0.6)
[![Platforms](https://img.shields.io/badge/Devices-PC_%26_Phone-4a90d9?style=for-the-badge)](#english)
[![Install](https://img.shields.io/badge/Install-1--Click_Install-2ea44f?style=for-the-badge)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)

**English** · [Bahasa Indonesia](#indonesia) · [ภาษาไทย](#thai) · [中文](#chinese)

Live Farm meter overlay for **Lumivara Online** — works on **PC & Phone browsers**, with **1-click updates**.

<br>

![LumiMeter Live Demo](assets/demo.gif)

[Watch full HD video (MP4)](assets/demo.mp4)

<br>

![LumiMeter Overview](assets/lumimeter-preview.svg)

</div>

---

<a id="english"></a>
## English

**LumiMeter** is a small floating farm meter for **Lumivara Online**. It shows your farming speed and earnings live while you play, right inside your browser — no extra apps and no complicated setup.

### 1. What Each Line Shows

| Metric | Example | What It Means |
| :--- | :---: | :--- |
| **Timer** | `5:49` | How long your current farming run has been going |
| **Reset** | `Reset` | Clears all numbers back to zero for a fresh run |
| **Collapse** | `−` | Folds the box into a tiny bar so it stays out of the way |
| **Silver** | `+27,000` / `4,633 /min` | Total estimated farming Silver and rate per minute |
| **EXP** | `40.72M +0.42%` / `6.99M /min` | Experience gained, level progress %, and speed per minute |
| **Damage** | `365.45M` / `1.05M /s` | Total damage dealt and average damage per second |
| **Kills** | `1,844` / `316.4 /min` | Your solo kills only (excludes party-member kills) and kills per minute |
| **Job EXP/min** | `0` | Job experience earned per minute |
| **Critical** | `66%` | How often your attacks land as critical hits |
| **DPS, last 10 s** | `1.10M` | Your recent damage speed over the last 10 seconds |
| **Biggest hit** | `539.8K` | The strongest single hit you landed in this run |
| **Next level in** | `18 h 1 min` | Estimated time until you level up at your current pace |

### 2. How Silver Is Counted

| Source | Counted? | Value Used |
| :--- | :---: | :--- |
| **Monster materials (ETC)** | ✅ Yes | Merchant sell price **+ 20% bonus** |
| **Equipment drops** | ✅ Yes | Flat **25 Silver** each |
| **Lumivara Box** | ✅ Yes | Latest **24h Market average** (default **150 Silver**) |
| **Monster Cards** | ✅ Yes | Latest **24h Market average** (default **20,000 Silver**) |
| **Pet & Party loot received** | ✅ Yes | Same rules as above |
| **Mail** | ❌ No | Ignored so farming numbers stay accurate |
| **PK** | ❌ No | Ignored |
| **Player trades** | ❌ No | Ignored |
| **Storage moves** | ❌ No | Ignored |
| **Coating items** | ❌ No | Ignored |

```mermaid
flowchart TD
    A["Item picked up while farming"] --> B{"From you, pet, or party?"}
    B -- "No (mail, PK, trade, storage)" --> X["Ignored"]
    B -- "Yes" --> C{"Item type?"}
    C -- "Coating item" --> X
    C -- "Monster material (ETC)" --> D["Merchant price + 20%"]
    C -- "Equipment" --> E["Flat 25 Silver"]
    C -- "Lumivara Box" --> F{"Opened in Market before?"}
    C -- "Monster Card" --> G{"Opened in Market before?"}
    F -- "Yes" --> H["Latest 24h Market average"]
    F -- "No" --> I["Default 150 Silver"]
    G -- "Yes" --> H
    G -- "No" --> J["Default 20,000 Silver"]
```

> [!TIP]
> Open any **Monster Card** or **Lumivara Box** inside the in-game Market **once**. LumiMeter remembers its latest 24-hour average price automatically for future drops.

### 3. Quick Setup Path

```mermaid
flowchart LR
    S1["1. Choose Device"] --> S2["PC: Chrome / Brave / Edge / Firefox"]
    S1 --> S3["Android: Kiwi / Lemur / Firefox Nightly / Edge Canary"]
    S1 --> S4["iPhone & iPad: Safari"]
    S2 --> S5["2. Install free Tampermonkey"]
    S3 --> S5
    S4 --> S6["2. Install free Userscripts app"]
    S5 --> S7["3. Tap 1-Click Install"]
    S6 --> S7
    S7 --> S8["4. Open Lumivara Online"]
```

| Device | Best Browser | Free Add-on Needed |
| :--- | :--- | :--- |
| **Windows / Mac** | Chrome, Brave, Edge, or Firefox | **Tampermonkey** |
| **Android** | Kiwi Browser, Lemur Browser, Firefox Nightly, or Edge Canary | **Tampermonkey** |
| **iPhone / iPad** | Safari | **Userscripts** (App Store) |

#### Computer Steps
1. Install **Tampermonkey** (free) from your browser's extension store.
2. Open your browser's **Extensions** page → **Tampermonkey** → turn on **Allow User Scripts** (or **Developer Mode**). Then toggle Tampermonkey **off** and back **on** once.
3. Click **[Install LumiMeter (1-Click)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** and click **Install**.
4. Open [https://lumivaraonline.com/](https://lumivaraonline.com/) — the Farm meter appears automatically!

#### Phone & Tablet Steps
- **Android:** Open Kiwi Browser, Lemur Browser, Firefox Nightly, or Edge Canary → install **Tampermonkey** → tap **[Install LumiMeter (1-Click)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → tap **Install**.
- **iPhone & iPad:** Install **Userscripts** (free on App Store) → turn it on in **Settings → Safari → Extensions** → tap **[Install LumiMeter (1-Click)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → confirm **Install**.

### 4. 1-Click Updates

```mermaid
flowchart LR
    U1["New version released"] --> U2["Amber banner appears in Farm meter"]
    U2 --> U3["Tap the banner"]
    U3 --> U4["Confirm Update"]
    U4 --> U5["Refresh game & enjoy"]
```

> [!NOTE]
> You never need to uninstall or reinstall manually. LumiMeter checks for updates every 10 minutes — when a new version is out, counting pauses and an amber banner appears inside the Farm meter. Tap it and confirm **Update** to resume.

### 5. Simple FAQ & Tips

- **Move or resize:** Drag the top bar to move (works on PC and phone). Drag the bottom-right corner (`◢`) to resize, or tap **`−`** to collapse it on smaller screens. The box locks to its nearest corner so maximizing or resizing the window keeps it in place.
- **Multiple accounts:** Use a separate browser profile for each account so logins and meter stats stay neatly separated.
- **Why does a card show 20,000 Silver?** That is the safe default until you open that card's page in the in-game Market once.
- **Meter didn't appear?** Refresh the game page once. On computer, double-check **Allow User Scripts** is enabled and toggle Tampermonkey off/on once.

[Back to top](#lumimeter)

---

<a id="indonesia"></a>
## Bahasa Indonesia

**LumiMeter** adalah pengukur hasil *farming* yang tampil sebagai kotak kecil di layar saat kamu bermain **Lumivara Online**. Semua angka tercatat otomatis secara langsung di dalam browser — tanpa aplikasi tambahan dan tanpa pengaturan rumit.

### 1. Arti Setiap Baris

| Info | Contoh | Arti Sederhana |
| :--- | :---: | :--- |
| **Timer** | `5:49` | Lama waktu sesi *farming* berjalan |
| **Reset** | `Reset` | Mengatur ulang semua hitungan ke nol |
| **Lipat** | `−` | Mengecilkan kotak agar tidak menghalangi layar |
| **Silver** | `+27,000` / `4,633 /min` | Perkiraan total Silver *farming* dan rata-rata per menit |
| **EXP** | `40.72M +0.42%` / `6.99M /min` | Total EXP, persentase progres level, dan EXP per menit |
| **Damage** | `365.45M` / `1.05M /s` | Total *damage* dan rata-rata *damage* per detik |
| **Kills** | `1,844` / `316.4 /min` | Hanya *kill* solo milikmu (tidak termasuk *party*) dan jumlah per menit |
| **Job EXP/min** | `0` | Rata-rata Job EXP per menit |
| **Critical** | `66%` | Persentase serangan yang menghasilkan *critical hit* |
| **DPS, last 10 s** | `1.10M` | Kecepatan *damage* 10 detik terakhir |
| **Biggest hit** | `539.8K` | Serangan tunggal terbesar dalam sesi ini |
| **Next level in** | `18 h 1 min` | Perkiraan waktu tersisa menuju level berikutnya |

### 2. Cara Silver Dihitung

| Sumber | Dihitung? | Nilai yang Dipakai |
| :--- | :---: | :--- |
| **Material monster (ETC)** | ✅ Ya | Harga jual NPC **+ bonus 20%** |
| **Drop equipment** | ✅ Ya | Rata **25 Silver** per buah |
| **Lumivara Box** | ✅ Ya | Rata-rata **24 jam Market** (default **150 Silver**) |
| **Kartu Monster** | ✅ Ya | Rata-rata **24 jam Market** (default **20.000 Silver**) |
| **Loot pet & kiriman party** | ✅ Ya | Mengikuti aturan yang sama di atas |
| **Surat (Mail)** | ❌ Tidak | Diabaikan agar hitungan *farming* akurat |
| **PK** | ❌ Tidak | Diabaikan |
| **Trade pemain** | ❌ Tidak | Diabaikan |
| **Gudang (Storage)** | ❌ Tidak | Diabaikan |
| **Item Coating** | ❌ Tidak | Diabaikan |

```mermaid
flowchart TD
    A["Item diambil saat farming"] --> B{"Dari kamu, pet, atau party?"}
    B -- "Tidak (mail, PK, trade, gudang)" --> X["Diabaikan"]
    B -- "Ya" --> C{"Jenis item?"}
    C -- "Item Coating" --> X
    C -- "Material monster (ETC)" --> D["Harga NPC + 20%"]
    C -- "Equipment" --> E["Rata 25 Silver"]
    C -- "Lumivara Box" --> F{"Pernah dibuka di Market?"}
    C -- "Kartu Monster" --> G{"Pernah dibuka di Market?"}
    F -- "Ya" --> H["Rata-rata 24 jam Market"]
    F -- "Tidak" --> I["Default 150 Silver"]
    G -- "Ya" --> H
    G -- "Tidak" --> J["Default 20.000 Silver"]
```

> [!TIP]
> Buka halaman **Kartu Monster** atau **Lumivara Box** di Market dalam game **cukup sekali**. LumiMeter otomatis mengingat rata-rata harga 24 jam terakhirnya untuk drop berikutnya.

### 3. Cara Pasang Cepat

```mermaid
flowchart LR
    S1["1. Pilih Perangkat"] --> S2["PC: Chrome / Brave / Edge / Firefox"]
    S1 --> S3["Android: Kiwi / Lemur / Firefox Nightly / Edge Canary"]
    S1 --> S4["iPhone & iPad: Safari"]
    S2 --> S5["2. Pasang Tampermonkey gratis"]
    S3 --> S5
    S4 --> S6["2. Pasang aplikasi Userscripts gratis"]
    S5 --> S7["3. Klik Pasang 1-Klik"]
    S6 --> S7
    S7 --> S8["4. Buka Lumivara Online"]
```

| Perangkat | Browser Terbaik | Pengaya Gratis |
| :--- | :--- | :--- |
| **Windows / Mac** | Chrome, Brave, Edge, atau Firefox | **Tampermonkey** |
| **Android** | Kiwi Browser, Lemur Browser, Firefox Nightly, atau Edge Canary | **Tampermonkey** |
| **iPhone / iPad** | Safari | **Userscripts** (App Store) |

#### Langkah Komputer
1. Pasang **Tampermonkey** (gratis) dari toko ekstensi browser kamu.
2. Buka halaman **Ekstensi** → **Tampermonkey** → aktifkan **Izinkan skrip pengguna** (*Allow User Scripts* / *Developer Mode*). Matikan lalu nyalakan lagi sekali jika diperlukan.
3. Klik **[Pasang LumiMeter (1 Klik)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** lalu tekan **Install**.
4. Buka [https://lumivaraonline.com/](https://lumivaraonline.com/) — kotak **Farm meter** langsung muncul!

#### Langkah HP & Tablet
- **Android:** Buka Kiwi Browser, Lemur Browser, Firefox Nightly, atau Edge Canary → pasang **Tampermonkey** → klik **[Pasang LumiMeter (1 Klik)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → tekan **Install**.
- **iPhone & iPad:** Unduh **Userscripts** (gratis di App Store) → aktifkan di **Pengaturan → Safari → Ekstensi** → klik **[Pasang LumiMeter (1 Klik)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → tekan **Install**.

### 4. Update Otomatis (1 Klik)

```mermaid
flowchart LR
    U1["Versi baru dirilis"] --> U2["Muncul banner kuning di Farm meter"]
    U2 --> U3["Ketuk banner tersebut"]
    U3 --> U4["Konfirmasi Update"]
    U4 --> U5["Segarkan halaman game"]
```

> [!NOTE]
> Tidak perlu pasang ulang manual. LumiMeter memeriksa pembaruan setiap 10 menit — saat versi baru tersedia, hitungan berhenti sementara dan banner kuning muncul di dalam kotak Farm meter. Ketuk lalu konfirmasi **Update** untuk melanjutkan.

### 5. Tanya Jawab Singkat & Tips

- **Geser & ubah ukuran:** Tarik bagian atas kotak untuk memindahkan (bisa di PC & HP). Tarik sudut kanan bawah (`◢`) untuk ubah ukuran, atau tekan **`−`** untuk melipat kotak. Posisi kotak otomatis terkunci ke sudut terdekat agar tidak bergeser saat jendela diperbesar.
- **Banyak akun:** Gunakan **profil browser terpisah** untuk tiap akun agar login dan catatan *farming* tidak tercampur.
- **Kenapa kartu masih 20.000 Silver?** Itu harga bawaan sebelum kamu membuka kartu tersebut di Market sekali.

[Kembali ke atas](#lumimeter)

---

<a id="thai"></a>
## ภาษาไทย

**LumiMeter** คือตัวช่วยจับเวลาและคำนวณความคุ้มค่าในการฟาร์มสำหรับผู้เล่น **Lumivara Online** แสดงเป็นหน้าต่างเล็ก ๆ บนหน้าจอเกมทันทีโดยไม่ต้องลงโปรแกรมเสริมภายนอกและไม่ต้องตั้งค่าซับซ้อน

### 1. ความหมายของแต่ละบรรทัด

| รายการ | ตัวอย่าง | ความหมายเข้าใจง่าย |
| :--- | :---: | :--- |
| **Timer** | `5:49` | ระยะเวลาที่คุณฟาร์มในรอบปัจจุบัน |
| **Reset** | `Reset` | ล้างค่าทั้งหมดเป็นศูนย์เพื่อเริ่มรอบใหม่ |
| **พับเก็บ** | `−` | ย่อหน้าต่างให้เล็กลงไม่บังหน้าจอ |
| **Silver** | `+27,000` / `4,633 /min` | รายได้ Silver รวมจากการฟาร์ม และเฉลี่ยต่อนาที |
| **EXP** | `40.72M +0.42%` / `6.99M /min` | EXP ที่ได้รับ ความคืบหน้าเลเวล % และความเร็วต่อนาที |
| **Damage** | `365.45M` / `1.05M /s` | ดาเมจรวมที่ทำได้ และดาเมจเฉลี่ยต่อวินาที |
| **Kills** | `1,844` / `316.4 /min` | นับเฉพาะมอนที่คุณฆ่าเอง (ไม่รวมของปาร์ตี้) และเฉลี่ยต่อนาที |
| **Job EXP/min** | `0` | ค่าประสบการณ์อาชีพเฉลี่ยต่อนาที |
| **Critical** | `66%` | อัตราการโจมตีติดคริติคอล |
| **DPS, last 10 s** | `1.10M` | ดาเมจต่อวินาทีเฉลี่ยในช่วง 10 วินาทีล่าสุด |
| **Biggest hit** | `539.8K` | ฮิตที่แรงที่สุดในรอบนี้ |
| **Next level in** | `18 h 1 min` | เวลาโดยประมาณก่อนเลเวลอัป |

### 2. วิธีคำนวณ Silver

| ที่มาของไอเทม | นับไหม? | ราคาที่ใช้คำนวณ |
| :--- | :---: | :--- |
| **วัตถุดิบมอน (ETC)** | ✅ นับ | ราคาขายร้าน NPC **+ โบนัส 20%** |
| **อุปกรณ์สวมใส่** | ✅ นับ | เหมาชิ้นละ **25 Silver** |
| **Lumivara Box** | ✅ นับ | **เฉลี่ย 24 ชม. จากตลาด** (ค่าเริ่มต้น **150 Silver**) |
| **การ์ดมอนสเตอร์** | ✅ นับ | **เฉลี่ย 24 ชม. จากตลาด** (ค่าเริ่มต้น **20,000 Silver**) |
| **ของสัตว์เลี้ยง & ปาร์ตี้ที่ได้รับ** | ✅ นับ | ใช้กฎเดียวกับด้านบน |
| **จดหมาย (Mail)** | ❌ ไม่นับ | ไม่นำมารวมเพื่อความแม่นยำ |
| **PK** | ❌ ไม่นับ | ไม่นำมารวม |
| **แลกเปลี่ยน (Trade)** | ❌ ไม่นับ | ไม่นำมารวม |
| **คลังเก็บของ (Storage)** | ❌ ไม่นับ | ไม่นำมารวม |
| **ยาเคลือบ (Coating)** | ❌ ไม่นับ | ไม่นำมารวม |

```mermaid
flowchart TD
    A["เก็บไอเทมขณะฟาร์ม"] --> B{"เก็บเอง สัตว์เลี้ยง หรือปาร์ตี้?"}
    B -- "ไม่ใช่ (จดหมาย, PK, เทรด, คลัง)" --> X["ไม่นับ"]
    B -- "ใช่" --> C{"ประเภทไอเทม?"}
    C -- "ยาเคลือบ (Coating)" --> X
    C -- "วัตถุดิบมอน (ETC)" --> D["ราคาขาย NPC + 20%"]
    C -- "อุปกรณ์สวมใส่" --> E["เหมา 25 Silver"]
    C -- "Lumivara Box" --> F{"เคยเปิดดูในตลาดไหม?"}
    C -- "การ์ดมอนสเตอร์" --> G{"เคยเปิดดูในตลาดไหม?"}
    F -- "เคย" --> H["เฉลี่ย 24 ชม. จากตลาด"]
    F -- "ยังไม่เคย" --> I["ค่าเริ่มต้น 150 Silver"]
    G -- "เคย" --> H
    G -- "ยังไม่เคย" --> J["ค่าเริ่มต้น 20,000 Silver"]
```

> [!TIP]
> เพียงเปิดดูหน้า **การ์ดมอนสเตอร์** หรือ **Lumivara Box** ในตลาดภายในเกม **1 ครั้ง** ระบบจะจดจำราคาเฉลี่ย 24 ชั่วโมงล่าสุดไปคำนวณให้โดยอัตโนมัติ

### 3. วิธีติดตั้งอย่างรวดเร็ว

```mermaid
flowchart LR
    S1["1. เลือกอุปกรณ์"] --> S2["คอม: Chrome / Brave / Edge / Firefox"]
    S1 --> S3["Android: Kiwi / Lemur / Firefox Nightly / Edge Canary"]
    S1 --> S4["iPhone & iPad: Safari"]
    S2 --> S5["2. ติดตั้ง Tampermonkey ฟรี"]
    S3 --> S5
    S4 --> S6["2. ติดตั้งแอป Userscripts ฟรี"]
    S5 --> S7["3. กดลิงก์ติดตั้งคลิกเดียว"]
    S6 --> S7
    S7 --> S8["4. เปิดเกม Lumivara Online"]
```

| อุปกรณ์ | เบราว์เซอร์ที่แนะนำ | ส่วนเสริมฟรี |
| :--- | :--- | :--- |
| **Windows / Mac** | Chrome, Brave, Edge หรือ Firefox | **Tampermonkey** |
| **Android** | Kiwi Browser, Lemur Browser, Firefox Nightly หรือ Edge Canary | **Tampermonkey** |
| **iPhone / iPad** | Safari | **Userscripts** (App Store) |

#### สำหรับคอมพิวเตอร์
1. ติดตั้งส่วนเสริม **Tampermonkey** (ฟรี) จากร้านค้าส่วนเสริมของเบราว์เซอร์
2. ไปที่หน้าจัดการส่วนเสริม → **Tampermonkey** → เปิด **อนุญาตสคริปต์ผู้ใช้ (Allow User Scripts)** หากมีให้เปิด แล้วปิด-เปิดสวิตช์ Tampermonkey 1 ครั้ง
3. กด **[ติดตั้ง LumiMeter (คลิกเดียว)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** แล้วกด **Install**
4. เปิด [https://lumivaraonline.com/](https://lumivaraonline.com/) หน้าต่าง **Farm meter** จะแสดงขึ้นทันที!

#### สำหรับมือถือและแท็บเล็ต
- **Android:** เปิด Kiwi Browser, Lemur Browser, Firefox Nightly หรือ Edge Canary → ติดตั้ง **Tampermonkey** → กด **[ติดตั้ง LumiMeter (คลิกเดียว)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → กด **Install**
- **iPhone / iPad:** ดาวน์โหลดแอป **Userscripts** (ฟรี) → เปิดใน **การตั้งค่า → Safari → ส่วนขยาย** → กด **[ติดตั้ง LumiMeter (คลิกเดียว)](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → ยืนยันติดตั้ง

### 4. อัปเดตอัตโนมัติในคลิกเดียว

```mermaid
flowchart LR
    U1["มีเวอร์ชันใหม่"] --> U2["ขึ้นแถบสีส้มใน Farm meter"]
    U2 --> U3["กดที่แถบแจ้งเตือน"]
    U3 --> U4["กดยืนยัน Update"]
    U4 --> U5["รีเฟรชหน้าเกม"]
```

> [!NOTE]
> ไม่ต้องลบแล้วลงใหม่เอง LumiMeter ตรวจสอบอัปเดตทุก 10 นาที — เมื่อมีเวอร์ชันใหม่ การนับจะหยุดชั่วคราวและแถบสีส้มจะขึ้นในกล่อง Farm meter กดแล้วกด **Update** เพื่อใช้งานต่อได้เลย

### 5. คำถามที่พบบ่อย & เคล็ดลับ

- **ย้าย/ปรับขนาด:** ลากแถบด้านบนเพื่อย้าย (ได้ทั้งคอมและมือถือ) ลากมุมล่างขวา (`◢`) เพื่อปรับขนาด หรือกด **`−`** เพื่อพับเก็บ กล่องจะยึดกับมุมที่ใกล้ที่สุดอัตโนมัติ ทำให้ไม่เลื่อนหลุดตอนขยายหน้าต่างเกม
- **เล่นหลายบัญชี:** ใช้ **โปรไฟล์เบราว์เซอร์แยก** สำหรับแต่ละบัญชีเพื่อให้ข้อมูลแยกกันชัดเจน
- **ทำไมการ์ดยังแสดง 20,000 Silver?** เป็นค่าเริ่มต้นจนกว่าคุณจะเปิดดูหน้าการ์ดนั้นในตลาด 1 ครั้ง

[กลับไปด้านบน](#lumimeter)

---

<a id="chinese"></a>
## 中文

**LumiMeter** 是一款专为 **Lumivara Online** 玩家打造的悬浮刷怪统计面板。它直接在浏览器中实时显示你的收益与输出效率，无需安装额外软件，也不用进行复杂设置。

### 1. 各项数据说明

| 项目 | 示例 | 通俗说明 |
| :--- | :---: | :--- |
| **Timer** | `5:49` | 本次刷怪已经持续的时间 |
| **Reset** | `Reset` | 一键清零，开始新一轮统计 |
| **折叠按钮** | `−` | 折叠成小条，不遮挡游戏画面 |
| **Silver** | `+27,000` / `4,633 /min` | 估算总刷怪 Silver 与每分钟收益 |
| **EXP** | `40.72M +0.42%` / `6.99M /min` | 累计经验、等级进度百分比与每分钟经验 |
| **Damage** | `365.45M` / `1.05M /s` | 累计总伤害与平均每秒伤害 |
| **Kills** | `1,844` / `316.4 /min` | 仅统计你个人的单人击杀（不含队友）与每分钟击杀数 |
| **Job EXP/min** | `0` | 每分钟获得的职业经验 |
| **Critical** | `66%` | 暴击率 |
| **DPS, last 10 s** | `1.10M` | 最近 10 秒内的实时秒伤 |
| **Biggest hit** | `539.8K` | 本次最高单次伤害 |
| **Next level in** | `18 h 1 min` | 按当前速度预计升级所需时间 |

### 2. Silver 计算规则

| 来源 | 是否计入 | 计算价格 |
| :--- | :---: | :--- |
| **怪物素材（ETC）** | ✅ 计入 | 商店售价 **+ 20% 加成** |
| **装备掉落** | ✅ 计入 | 固定每件 **25 Silver** |
| **Lumivara Box** | ✅ 计入 | **近 24 小时市场均价**（默认 **150 Silver**） |
| **怪物卡片** | ✅ 计入 | **近 24 小时市场均价**（默认 **20,000 Silver**） |
| **宠物与队伍分配掉落** | ✅ 计入 | 按上方相同规则计算 |
| **邮件（Mail）** | ❌ 不计入 | 排除非刷怪收入 |
| **PK** | ❌ 不计入 | 排除 |
| **玩家交易** | ❌ 不计入 | 排除 |
| **仓库存取** | ❌ 不计入 | 排除 |
| **附魔涂层（Coating）** | ❌ 不计入 | 排除 |

```mermaid
flowchart TD
    A["刷怪拾取掉落物"] --> B{"自己、宠物或队伍分配?"}
    B -- "否 (邮件、PK、交易、仓库)" --> X["不计入"]
    B -- "是" --> C{"物品类型?"}
    C -- "附魔涂层 (Coating)" --> X
    C -- "怪物素材 (ETC)" --> D["商店售价 + 20%"]
    C -- "装备" --> E["固定 25 Silver"]
    C -- "Lumivara Box" --> F{"是否在市场查看过?"}
    C -- "怪物卡片" --> G{"是否在市场查看过?"}
    F -- "是" --> H["近 24 小时市场均价"]
    F -- "否" --> I["默认 150 Silver"]
    G -- "是" --> H
    G -- "否" --> J["默认 20,000 Silver"]
```

> [!TIP]
> 只要在游戏市场中打开过某个 **怪物卡片** 或 **Lumivara Box** 一次，LumiMeter 就会自动记住它最近 24 小时的市场均价。

### 3. 快速安装流程

```mermaid
flowchart LR
    S1["1. 选择设备"] --> S2["电脑: Chrome / Brave / Edge / Firefox"]
    S1 --> S3["安卓: Kiwi / Lemur / Firefox Nightly / Edge Canary"]
    S1 --> S4["iPhone 与 iPad: Safari"]
    S2 --> S5["2. 安装免费 Tampermonkey"]
    S3 --> S5
    S4 --> S6["2. 安装免费 Userscripts 应用"]
    S5 --> S7["3. 点击一键安装链接"]
    S6 --> S7
    S7 --> S8["4. 打开 Lumivara Online"]
```

| 设备 | 推荐浏览器 | 所需免费插件/应用 |
| :--- | :--- | :--- |
| **Windows / Mac** | Chrome、Brave、Edge 或 Firefox | **Tampermonkey** |
| **Android（安卓）** | Kiwi Browser、Lemur Browser、Firefox Nightly 或 Edge Canary | **Tampermonkey** |
| **iPhone / iPad** | Safari | **Userscripts**（App Store） |

#### 电脑端步骤
1. 在浏览器扩展商店安装免费的 **Tampermonkey**（油猴）。
2. 在扩展管理页面打开 **允许用户脚本** 权限（如浏览器提示），并重新开关一次 Tampermonkey。
3. 点击 **[一键安装 LumiMeter](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)**，再点击 **Install**。
4. 打开 [https://lumivaraonline.com/](https://lumivaraonline.com/)，面板就会自动出现！

#### 手机与平板步骤
- **Android：** 使用 Kiwi Browser、Lemur Browser、Firefox Nightly 或 Edge Canary → 安装 **Tampermonkey** → 点击 **[一键安装 LumiMeter](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** → 点击 **Install**。
- **iPhone / iPad：** 在 App Store 下载免费 **Userscripts** → 前往 **设置 → Safari 浏览器 → 扩展** 启用 → 打开 **[一键安装 LumiMeter](https://github.com/fadhilfathi/lumimeter/releases/latest/download/lumimeter.user.js)** 并确认安装。

### 4. 一键自动更新

```mermaid
flowchart LR
    U1["发布新版本"] --> U2["面板出现橙色提示条"]
    U2 --> U3["点击提示条"]
    U3 --> U4["确认更新"]
    U4 --> U5["刷新游戏页面"]
```

> [!NOTE]
> 无需手动重装。LumiMeter 每 10 分钟检查一次更新 — 有新版本时，统计会暂停并在 Farm meter 面板内出现橙色提示条，点击并确认 **Update** 即可恢复使用。

### 5. 常见问题与小技巧

- **移动与缩放：** 拖动标题栏即可移动位置（电脑和手机都支持）；拖动右下角（`◢`）可调整大小；点击 **`−`** 可折叠收起。面板会自动锚定最近的角落，最大化或调整窗口大小时不会跑位。
- **多开账号：** 为每个账号创建独立的浏览器个人资料，数据与登录状态互不干扰。
- **为何卡片显示 20,000 Silver？** 这是你去市场查看该卡片前的默认参考值，查看一次后即自动改用 24 小时均价。

[返回顶部](#lumimeter)
