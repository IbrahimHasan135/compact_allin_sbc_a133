# Hardware Architecture Specification: Modular Allwinner A133 Core SBC

## 1. Ringkasan Konsep & Strategi Manufaktur
Dokumen ini menetapkan rancangan arsitektur perangkat keras untuk **Core SBC (Single Board Computer)** berbasis prosesor **Allwinner A133**. Desain ini mengadopsi strategi **"Single PCB Design with DNP (Do Not Populate)"** untuk menekan biaya produksi awal, mempercepat validasi perangkat keras, dan memaksimalkan fleksibilitas produk.

Satu desain PCB utama akan diproduksi secara massal, lalu dirakit (PCBA) dalam beberapa varian *Bill of Materials* (BOM) untuk melayani empat lini produk berbeda:
1. **Standalone Developer Board** (Full Populated)
2. **Handheld Game Console** (Full Populated + Left/Right Controller Boards)
3. **Industrial IoT Gateway / Router** (Headless DNP + Industrial Carrier Board)
4. **All-in-One Hybrid PLC** (DNP/HMI Variant + PLC Carrier Board)

---

## 2. Arsitektur Core SBC (Mainboard Allwinner A133)

### 2.1. Blok Sistem Inti (Wajib Dipasang / Always Populated)
Komponen pada blok ini merupakan fondasi minimum komputasi dan konektivitas nirkabel yang harus selalu terpasang pada seluruh varian produk:
* **Application Processor (SoC):** Allwinner A133 (Quad-core ARM Cortex-A53).
* **RAM:** 2GB LPDDR4 / DDR3L (mendukung kebutuhan minimum SDK *cross-compilation* dan OS Linux).
* **Penyimpanan Internal:** 16GB eMMC sebagai media *booting* utama OS.
* **Power Management IC (PMIC):** AXP707 atau AXP803 (menangani *power sequencing* SoC/RAM, regulasi tegangan inti, dan manajemen pengisian daya baterai Li-Po).
* **Konektivitas Nirkabel (Wi-Fi & Bluetooth):** Modul combo SDIO/UART (seperti **AP6212** atau **RTL8723DS**) dilengkapi konektor antena eksternal **U.FL / IPEX**.
* **Penyimpanan Eksternal:** 1x Slot MicroSD Card (*Push-Push*, terhubung ke `SDC0`) untuk distribusi game/SDK, *flashing*, maupun *data logging* lokal.
* **Antarmuka USB:**
  * **1x USB Type-C (`USB0` OTG):** Mendukung input daya 5V, *flashing* firmware (*FEL mode*), dan ADB *debugging*.
  * **1x USB Type-A Host (`USB1`):** Mendukung perangkat periferal eksternal (*flashdisk*, *keyboard/mouse*, atau *dongle* ekspansi).

### 2.2. Blok Multimedia On-Board (Opsi DNP untuk Varian Industri)
Komponen pada blok ini terintegrasi langsung di PCB utama agar siap pakai untuk varian **Dev Board** dan **Game Console**, namun diatur sebagai **DNP (Do Not Populate)** saat perakitan varian **IoT Gateway** maupun **PLC Headless**:
* **Antarmuka Display (MIPI DSI):**
  * Memanfaatkan kontroler MIPI DSI *built-in* Allwinner A133 (4-lane data + clock) ditambah bus I2C untuk *capacitive touchscreen*.
  * **Konektor:** FPC 30-pin atau 40-pin (*pitch* 0.5mm).
  * **Sirkuit Pendukung:** IC *LED Backlight Driver* (seperti **SY7201** atau **AP5724**) yang diletakkan berdekatan dengan konektor FPC.
* **Antarmuka Audio:**
  * Memanfaatkan DAC audio analog internal A133 (`HPOUTL/HPOUTR` dan `LINEOUT`).
  * **Konektor & IC:** 1x Audio Jack 3.5mm serta header speaker 2-pin yang didorong oleh IC amplifier kelas-D mini (seperti **NS4150**).

### 2.3. Blok Ekspansi Modular (Jembatan ke External / Carrier Board)
Untuk menghubungkan Core SBC dengan modul eksternal secara presisi dan tahan getaran:
* **2x Konektor FPC Kontroler (Sisi Kiri & Kanan PCB):**
  * **Spesifikasi:** FPC/FFC 6-pin atau 8-pin (*pitch* 0.5mm, mekanisme ZIF *flip-lock*).
  * **Pinout:** `3.3V`, `GND`, `UART_TX`, `UART_RX`, dan `GPIO/Interrupt`.
  * **Fungsi:** Menghubungkan Mainboard ke *Left & Right Controller Board* pada mode konsol, atau bertindak sebagai port ekspansi UART/GPIO standar pada mode *Dev Board*.
* **1x atau 2x Konektor Board-to-Board / Mezzanine (Bagian Bawah PCB):**
  * **Spesifikasi:** Hirose DF40 atau Samtec (80-pin / 100-pin, tinggi *stacking* 3mm–4mm).
  * **Daftar Sinyal yang Diekspos:**
    * **Jaringan Kabel:** Jalur MAC Ethernet (`RGMII` / `RMII`).
    * **Komunikasi Serial & Industri:** `2x–3x UART` (TX/RX + RTS/CTS), `2x SPI`, dan `2x I2C`.
    * **Ekspansi USB:** Jalur USB 2.0 Host tambahan (melalui IC USB Hub *on-board* atau jalur sisa) untuk modem seluler.
    * **Manajemen Daya & Kontrol:** Input `5V_IN`, jalur baterai `VBAT`, serta pin kontrol PMIC (`PWRON`, `RESET`, indikator status).

---

## 3. Pemetaan Varian Produk & External Board

| Lini Produk | Konfigurasi Core SBC (Mainboard A133) | Spesifikasi External / Carrier Board |
| :--- | :--- | :--- |
| **1. Standalone Dev Board** | **Full Populated** (Semua komponen terpasang, tanpa konektor B2B bawah jika tidak diperlukan). | **Tidak diperlukan.** Siap digunakan langsung dengan layar MIPI, Audio, USB-C/A, MicroSD, dan dua port ekspansi FPC. |
| **2. Handheld Game Console** | **Full Populated** (Konektor B2B bawah dapat di-DNP). | • **Left & Right Controller Board:** Berisi tombol taktil, *analog joystick*, dan MCU pembaca input (mis. **STM32F0/G0** atau **CH32V003**) yang berkomunikasi via UART ke Mainboard.<br>• **Baterai Li-Po:** Terhubung langsung ke jalur `VBAT` PMIC. |
| **3. Industrial IoT Gateway** | **Headless Variant** (Konektor LCD, Backlight IC, Audio, dan FPC Kontroler diatur **DNP**). | • **Ethernet:** IC PHY (**RTL8211F** / **IP101GR**) + port RJ45 MagJack.<br>• **Seluler 4G LTE:** Slot Mini PCIe / M.2 (jalur USB) + Slot SIM Card (untuk modul Quectel EC25 / SIM7600).<br>• **Komunikasi Industri:** IC *transceiver* **MAX485 / SP3485** untuk port RS-485 (Modbus RTU) & RS-232.<br>• **Power Supply:** DC-DC *Buck Converter* (9V–36V DC ke 5V DC). |
| **4. All-in-One Hybrid PLC** | **Industrial Variant** (Audio & FPC Kontroler **DNP**; LCD dipasang hanya untuk varian berlayar HMI). | • **Koprosesor Real-Time:** MCU **STM32** (terhubung via SPI/UART B2B) untuk mengeksekusi *ladder diagram* secara deterministik.<br>• **I/O Industri:** Rangkaian *optocoupler* input terisolasi 24V dan bank relay output berarus tinggi.<br>• **Timekeeping:** IC RTC eksternal (**DS3231**) + baterai koin CR2032. |

---

## 4. Pedoman Desain Skematik & Layout (EasyEDA Pro)
1. **Pengelompokan Sheet Skematik:** Pisahkan skematik menjadi beberapa *sheet* logis agar manajemen BOM mudah dilakukan:
   * *Sheet 1:* SoC Allwinner A133 & RAM
   * *Sheet 2:* Storage (eMMC & MicroSD) & Wi-Fi/BT
   * *Sheet 3:* PMIC & Manajemen Daya
   * *Sheet 4:* Multimedia & Konsol **[DNP Group]**
   * *Sheet 5:* Konektor Ekspansi B2B
2. **Atribut BOM:** Tandai seluruh komponen pada *Sheet 4* dengan atribut kustom (misalnya `Variant_Gateway = DNP`) sejak tahap pembuatan skematik agar proses ekspor file produksi (BOM & Pick-and-Place) ke JLCPCB dapat difilter secara otomatis.
3. **Impedance Control:** Pastikan jalur *differential pair* untuk **MIPI DSI**, **USB 2.0**, **RGMII**, dan jalur antena **RF 50 Ohm** mengikuti aturan *impedance matching* sesuai *stack-up* PCB 4-layer atau 6-layer yang dipilih.