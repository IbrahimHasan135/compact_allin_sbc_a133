# Hardware Architecture Specification: Modular Allwinner H3 Core SBC

## 1. Ringkasan Konsep & Strategi Manufaktur
Dokumen ini menetapkan rancangan arsitektur perangkat keras untuk **Core SBC (Single Board Computer)** berbasis prosesor **Allwinner H3**. Pemilihan Allwinner H3 bertujuan untuk menekan biaya BOM (*Bill of Materials*) secara drastis—menghilangkan kebutuhan PMIC mahal, IC Ethernet PHY eksternal, dan eMMC—tanpa mengorbankan fungsionalitas inti.

Desain mengadopsi strategi **"Single PCB Design with DNP (Do Not Populate)"**, di mana satu desain PCB utama diproduksi dan dirakit dalam beberapa varian BOM untuk empat lini produk:
1. **Standalone Developer Board** (Full Populated: 1GB/2GB RAM, Port HDMI & RJ45 terpasang)
2. **Handheld Game Console** (2GB RAM, jalur HDMI diekspos ke *Controller/Display Board* untuk konversi ke MIPI DSI/RGB)
3. **Industrial IoT Gateway / Router** (Headless DNP: 512MB/1GB RAM, RJ45 Ethernet terpasang, HDMI/Audio DNP)
4. **All-in-One Hybrid PLC** (Industrial DNP: 512MB/1GB RAM + PLC Carrier Board dengan koprosesor STM32)

---

## 2. Arsitektur Core SBC (Mainboard Allwinner H3)

### 2.1. Blok Sistem Inti (Wajib Dipasang / Always Populated)
Komponen pada blok ini merupakan fondasi minimum yang selalu terpasang di semua varian produk:
* **Application Processor (SoC):** Allwinner H3 (Quad-core ARM Cortex-A7 @ 1.29GHz, GPU Mali-400 MP2, *built-in* HDMI 1.4 TX, *built-in* 10/100M Ethernet PHY, dan *built-in* Audio Codec).
* **RAM (Modular 16-bit / 32-bit DDR3L):**
  * Disediakan **2x *footprint* IC DDR3L (FBGA-96)** untuk mendukung konfigurasi bertingkat pada satu desain PCB:
    * **Varian Ekonomis (IoT Gateway / PLC):** Pasang **1 chip DDR3L** (4 Gbit = **512 MB** atau 8 Gbit = **1 GB**).
    * **Varian Pro (Game Console & Dev Board):** Pasang **2 chip DDR3L 8 Gbit** (= **2 GB** maksimal H3).
* **Penyimpanan Utama (Booting OS):**
  * **1x Slot MicroSD Card (`SDC0`):** Berfungsi sebagai media *booting* utama OS Linux (Armbian / Buildroot / Batocera) sekaligus penyimpan data/game. **Tanpa IC eMMC** untuk efisiensi biaya.
  * *(Opsional)* Footprint **SPI NOR/NAND Flash (SOIC-8)** untuk menyimpan *bootloader* (U-Boot) khusus varian industri jika ingin *booting* jaringan atau *fail-safe*.
* **Manajemen Daya (Tanpa PMIC Khusus):**
  * Menggunakan 3 buah IC **DC-DC Buck Converter** ekonomis (seperti **SY8089A** atau **MP2359**) untuk mensuplai rel daya `1.1V` (`VDD-CPUX` / `VDD-SYS`), `1.35V` (`VCC-DRAM` DDR3L), dan `3.3V` (`VCC-IO`).
* **Konektivitas Nirkabel (Wi-Fi & Bluetooth):**
  * Modul combo SDIO/UART (seperti **RTL8723DS** atau **AP6212**) dilengkapi konektor antena eksternal **U.FL / IPEX**.
* **Antarmuka USB:**
  * **1x USB Type-C (`USB0` OTG):** Untuk input daya 5V, *flashing* firmware (*FEL mode*), dan ADB *debugging*.
  * **1x USB Type-A Host (`USB1`):** Port USB standar untuk periferal eksternal (*flashdisk*, *keyboard/mouse*, atau *dongle* ekspansi).

### 2.2. Blok Multimedia & Jaringan On-Board (Opsi DNP per Varian)
Komponen pada blok ini diletakkan langsung di PCB utama agar siap pakai, namun di-set **DNP (Do Not Populate)** sesuai kebutuhan masing-masing lini produk:
* **Port HDMI Standar (Type-A / Mini HDMI):**
  * Terhubung langsung ke jalur HDMI 1.4 TX *built-in* Allwinner H3 (jalur ini juga diparalel ke konektor ekspansi untuk keperluan layar internal konsol).
  * **Status:** **Dipasang** pada varian *Dev Board*; **DNP** pada varian *Game Console*, *IoT Gateway*, dan *PLC*.
* **Port Ethernet RJ45 (MagJack):**
  * Memanfaatkan **10/100M Ethernet PHY internal** di dalam chip Allwinner H3, sehingga tidak memerlukan IC PHY eksternal (seperti IP101GR/RTL8211F). Jalur `EPHY_TXP/N` dan `EPHY_RXP/N` langsung menuju soket RJ45 bertrafo magnetik.
  * **Status:** **Dipasang** pada varian *Dev Board*, *IoT Gateway*, dan *PLC*; **DNP** pada varian *Handheld Game Console*.
* **Antarmuka Audio Analog:**
  * Memanfaatkan DAC audio internal H3 (`HPOUTL/HPOUTR` dan `LINEOUT`).
  * Berisi 1x **Audio Jack 3.5mm** + IC amplifier kelas-D mini (**NS4150**) dengan header speaker 2-pin.
  * **Status:** **Dipasang** pada varian *Dev Board* dan *Game Console*; **DNP** pada varian *IoT Gateway* dan *PLC*.

### 2.3. Blok Ekspansi Modular (Jembatan ke External / Carrier Board)
1. **2x Konektor FPC (Sisi Kiri & Kanan PCB — Khusus Konsol & Ekspansi):**
   * **Konektor Kiri (FPC 16-pin / 20-pin, pitch 0.5mm):** Mengekspos jalur **TMDS HDMI (`TX0/1/2` + `CLK` + `DDC I2C`)**, `5V`, `3.3V`, `GND`, serta `UART1 (TX/RX)` menuju **Left Controller & Display Bridge Board**.
   * **Konektor Kanan (FPC 6-pin / 8-pin, pitch 0.5mm):** Mengekspos `3.3V`, `GND`, `UART2 (TX/RX)`, dan `GPIO/Interrupt` menuju **Right Controller Board** (atau bertindak sebagai port ekspansi UART standar saat dijual sebagai *Dev Board*).
2. **1x Konektor Board-to-Board / Mezzanine (Bagian Bawah PCB — Khusus Carrier Board Industri):**
   * **Spesifikasi:** Hirose DF40 atau Pin Header 2x20-pin (pitch 1.27mm / 2.54mm).
   * **Sinyal yang Diekspos:**
     * **Komunikasi Serial Industri:** `UART1`, `UART2`, `UART3` (untuk RS-485 Modbus & komunikasi koprosesor).
     * **Bus Sinkron & Sensor:** `SPI0`, `I2C0`, `I2C1`.
     * **Ekspansi USB:** `USB2_DP/DM` dan `USB3_DP/DM` (H3 memiliki 4 port USB 2.0 native!) untuk modem **4G LTE (Mini PCIe / M.2)** dan ekspansi modul nirkabel di *carrier board*.
     * **Daya & Kontrol:** Input `5V_IN`, `PWR_ON`, dan `RESET`.

---

## 3. Pemetaan Varian Produk & External Board

| Lini Produk | Konfigurasi Core SBC (Mainboard H3) | Spesifikasi External / Carrier Board |
| :--- | :--- | :--- |
| **1. Standalone Dev Board** | • **RAM:** Varian 1GB atau 2GB DDR3L.<br>• **On-Board:** HDMI, RJ45 Ethernet, Audio, USB-C, USB-A, Wi-Fi/BT, MicroSD terpasang penuh. | **Tidak diperlukan.** Siap dipakai langsung dengan monitor HDMI, kabel LAN, speaker, dan *keyboard/mouse*. |
| **2. Handheld Game Console** | • **RAM:** 2GB DDR3L.<br>• **On-Board:** Audio & FPC Kiri/Kanan terpasang; Port HDMI fisik & RJ45 diatur **DNP**. | • **Left Controller & Display Board:** Berisi tombol D-Pad, analog stick, MCU input (**CH32V003 / STM32F0**), serta **IC Konverter HDMI-to-MIPI DSI** (seperti **Lontium LT6911C** atau **Toshiba TC358779XBG**) + IC *Backlight* untuk menggerakkan layar IPS konsol.<br>• **Right Controller Board:** Berisi tombol aksi (A/B/X/Y), analog kanan, dan MCU input.<br>• **Power Module:** Rangkaian BMS & *charger* baterai Li-Po 5V Boost (*stand-alone* terpisah dari H3). |
| **3. Industrial IoT Gateway** | • **RAM:** 512MB atau 1GB DDR3L.<br>• **On-Board:** RJ45 Ethernet, Wi-Fi/BT, MicroSD, & B2B bawah terpasang; HDMI, Audio, & FPC diatur **DNP**. | • **Gateway Carrier Board:**<br>  - Slot Mini PCIe / M.2 + SIM Card (memanfaatkan `USB2` H3) untuk modem **4G LTE**.<br>  - IC *transceiver* **MAX485 / SP3485** untuk port **RS-485 (Modbus RTU)** & RS-232.<br>  - DC-DC *Buck Converter* (9V–36V DC ke 5V DC). |
| **4. All-in-One Hybrid PLC** | • **RAM:** 512MB atau 1GB DDR3L.<br>• **On-Board:** RJ45 Ethernet, Wi-Fi/BT, MicroSD, & B2B bawah terpasang; HDMI & Audio **DNP**. | • **PLC Carrier Board:**<br>  - Koprosesor **STM32** (terhubung via `SPI0`/`UART` B2B) untuk eksekusi *ladder logic* deterministik.<br>  - Optocoupler Input 24V terisolasi & bank Relay Output.<br>  - IC RTC eksternal (**DS3231**) + baterai koin CR2032. |

---

## 4. Pedoman Desain Skematik & Layout (EasyEDA Pro)
1. **Pengelompokan Sheet Skematik:**
   * *Sheet 1:* SoC Allwinner H3 & Rel Daya (3x Buck Converter)
   * *Sheet 2:* Memori (2x Footprint DDR3L 16-bit) & Storage (MicroSD + Opsional SPI Flash)
   * *Sheet 3:* Konektivitas Inti (Wi-Fi/BT SDIO & USB-C / USB-A)
   * *Sheet 4:* Antarmuka Modular / DNP Group (HDMI Port, RJ45 MagJack, Audio Jack + Amp)
   * *Sheet 5:* Konektor Ekspansi (FPC Left/Right Controller & B2B Industrial Header)
2. **Routing & Stack-up PCB:**
   * Menggunakan **4-Layer PCB** standar (`Signal - GND - Power - Signal`) sudah sangat mencukupi untuk *routing* DDR3L, HDMI differential pair (`100 Ohm`), dan USB (`90 Ohm`) pada Allwinner H3, sehingga biaya cetak PCB tetap rendah.
3. **Catatan Khusus Jalur HDMI Konsol:**
   * Karena jalur HDMI dari H3 dipakai bergantian antara **Port HDMI fisik** (pada *Dev Board*) dan **FPC Left Controller** (pada *Game Console*), pastikan jalur *differential* TMDS tidak bercabang panjang (*stub*). Letakkan konektor FPC Kiri sedekat mungkin dengan SoC dan tempatkan *footprint* Port HDMI fisik tepat di ujung jalur setelahnya (saat HDMI fisik DNP, tidak ada *stub* yang menggantung).