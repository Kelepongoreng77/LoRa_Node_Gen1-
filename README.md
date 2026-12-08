# LoRa Communication Module — Gen 1

**SX1262 Sub-GHz Laboratory Validation Prototype · 920–923 MHz (AS923-2)**

![Status](https://img.shields.io/badge/status-discontinued-lightgrey)
![Band](https://img.shields.io/badge/band-920--923%20MHz-blue)
![Transceiver](https://img.shields.io/badge/transceiver-SX1262-0b7285)
![PCB](https://img.shields.io/badge/PCB-2--layer%20FR--4-orange)
![EDA](https://img.shields.io/badge/EDA-KiCad%2010.0.8-green)

> **Status:** Discontinued — Laboratory Validation Prototype.
> **Penerus:** LoRa Node Gen 2 (4-layer, controlled impedance) dan Dual-Channel LoRaWAN Gateway 4-Layer.

LoRa Communication Module Gen 1 adalah PCB prototipe 2-layer berbasis transceiver **Semtech SX1262**. Board ini dibuat sebagai *baseline* laboratorium untuk memvalidasi tiga hal utama: kualitas regulasi daya ultra-low-noise, perilaku front-end RF (balun, harmonic filter, RF switch), dan kelayakan transmisi 50 Ω pada stack-up FR-4 1,6 mm.

README ini adalah dokumentasi lengkap Gen 1. Dokumentasi lama tetap dipertahankan substansinya, lalu **direkonsiliasi ulang** dengan file KiCad, netlist IPC, BOM, dan datasheet. Perbedaan antara dokumen lama dan kondisi aktual file desain ditandai secara eksplisit di bagian **[Errata dan Audit](#errata-dan-audit)**.

> **Penting:** Gen 1 bukan produk akhir dan tidak boleh dioperasikan sebagai perangkat RF komersial tanpa sertifikasi. Gunakan hanya untuk pengujian laboratorium yang terkendali.

---

## Daftar Isi

- [Ringkasan Eksekutif](#ringkasan-eksekutif)
- [Spesifikasi Utama](#spesifikasi-utama)
- [Latar Belakang dan Tujuan](#latar-belakang-dan-tujuan)
- [Kepatuhan Spektrum Indonesia](#kepatuhan-spektrum-indonesia)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Desain Rangkaian](#desain-rangkaian)
- [Pinout dan Antarmuka](#pinout-dan-antarmuka)
- [PCB, Stack-up, dan Layout](#pcb-stack-up-dan-layout)
- [BOM dan Manufaktur](#bom-dan-manufaktur)
- [Errata dan Audit](#errata-dan-audit)
- [Bring-up dan Penggunaan](#bring-up-dan-penggunaan)
- [Integrasi Firmware](#integrasi-firmware)
- [Rencana Pengujian](#rencana-pengujian)
- [Keterbatasan dan Roadmap](#keterbatasan-dan-roadmap)
- [Struktur Repositori](#struktur-repositori)
- [Referensi](#referensi)
- [Lisensi dan Kredit](#lisensi-dan-kredit)
- [Glosarium](#glosarium)
- [Changelog Dokumentasi](#changelog-dokumentasi)

---

## Ringkasan Eksekutif

Gen 1 membuktikan bahwa rantai daya **USB-C 5 V → TPS7A2033 → rail +3.3 V → ferrite bead → +3.3VA** dapat menyuplai SX1262 dan PE4259 secara bersih. Front-end RF memakai **Johanson 0900FM15K0039** sebagai balun sekaligus harmonic filter, lalu **PE4259** sebagai SPDT switch yang dikendalikan langsung oleh **DIO2** SX1262. Dengan konfigurasi ini, jalur TX/RX berpindah otomatis tanpa GPIO tambahan dari MCU host.

Keterbatasan utama ada pada impedansi. Pada stack-up 2-layer 1,6 mm, trace CPWG 0,32 mm dengan gap 0,20 mm menghasilkan **Z₀ ≈ 76,45 Ω**, bukan 50 Ω. Untuk mencapai 50 Ω pada stack-up yang sama, lebar trace harus sekitar **1,08 mm** (CPWG) atau **2,69 mm** (microstrip), yang tidak praktis untuk pad 0402/0603 dan footprint PE4259. Karena itu Gen 1 dibatasi untuk pengujian jarak pendek dan digantikan oleh arsitektur 4-layer di Gen 2.

| Blok | Tujuan validasi | Hasil |
| :--- | :--- | :--- |
| Power supply | Regulasi 5 V → 3,3 V ultra-low-noise, isolasi rail RF | Berhasil secara desain |
| RF front-end | Balun, harmonic filter, DC block, SPDT switch | Berhasil secara desain |
| Switching TX/RX | Kontrol PE4259 langsung dari DIO2 SX1262 | Berhasil secara desain |
| Impedansi 50 Ω | CPWG 50 Ω pada FR-4 2-layer 1,6 mm | **Tidak tercapai** (ERR-01) |
| Manufaktur | Polaritas kapasitor tantalum C4 | **Workaround** (ERR-02) |
| Kepatuhan RF | Band 920–923 MHz dan harmonisa | Perlu pengujian akhir |

---

## Spesifikasi Utama

### Identitas Proyek

| Parameter | Nilai |
| :--- | :--- |
| **Nama proyek** | LoRa Communication Module — LoRa Node Gen 1 |
| **Desainer** | Maulana Farizki (`Kelepon_goreng`) |
| **EDA** | KiCad E.D.A. 10.0.8 (file format `20260206`) |
| **Revisi / tanggal** | Rev 1 — 26 Oktober 2026 |
| **Status** | Discontinued — Laboratory Validation Prototype |
| **Board** | 2-layer FR-4, 1,6 mm, 1 oz copper, JLC0216A |
| **Dimensi aktual** | **65,4 × 25,45 mm** dari outline `Edge.Cuts` |
| **Dimensi dokumen lama** | 70 × 20 mm (lihat AUD-02) |
| **Jumlah pad / via / track / net** | 138 pad · 134 via · 229 segmen track · 39 net |
| **Unrouted net** | 0 |

### Elektrik dan RF

| Parameter | Spesifikasi |
| :--- | :--- |
| **Transceiver** | Semtech SX1262IMLTRT, QFN-24 4×4 mm |
| **Band operasi** | 920–923 MHz, LoRaWAN AS923-2 |
| **Daya transmit maks.** | +22 dBm (PA internal SX1262, tergantung konfigurasi) |
| **Sensitivitas chip** | Hingga −148 dBm (typical, kondisi LoRa tertentu) |
| **Referensi clock** | Crystal 32 MHz, 4-pin 3,2×2,5 mm; DIO3 tidak dipakai |
| **RF front-end** | Johanson 0900FM15K0039 (balun + harmonic filter) |
| **RF switch** | Peregrine PE4259, SPDT, kontrol DIO2 |
| **DC block** | 3× 47 pF (C10, C11, C8) |
| **Konektor antena** | SMA edge-mount Amphenol 132289, 50 Ω |
| **Regulator** | TPS7A2033PDBVR, 3,3 V, 300 mA, noise ≈ 7 µVᵣₘₛ |
| **Input daya** | USB-C 5 V atau pin 1 header J2 (VBUS) |
| **Logic host** | 3,3 V CMOS; **jangan** beri 5 V pada pin SPI |
| **Antarmuka host** | Header 1×11 pin, pitch 2,54 mm |

### Mekanik dan Antarmuka

| Parameter | Spesifikasi |
| :--- | :--- |
| **Outline** | Rounded rectangle, radius 2 mm |
| **Mounting/test hole** | 4× plated hole 2,0 mm di sudut, terhubung GND (TP1, TP2, TP4, TP6) |
| **USB-C** | GCT USB4105-xx-A, 16 pin, top-mount horizontal |
| **Header** | 1×11 pin, 2,54 mm, vertikal |
| **SMA** | Edge-mount, di sisi kanan board |
| **Test point** | TP3 = +3,3 V, TP5 = +5 V, TP1/2/4/6 = GND |

---

## Latar Belakang dan Tujuan

Gen 1 dikembangkan sebagai **baseline laboratorium** sebelum masuk ke desain produksi. Tujuannya bukan mengejar bentuk final, melainkan menguji keputusan arsitektur berikut:

1. Apakah LDO low-noise dan isolasi ferrite bead cukup untuk menjaga PLL dan receiver SX1262 tetap bersih?
2. Apakah kombinasi balun + harmonic filter Johanson dapat menggantikan matching network diskrit dan tetap memenuhi batas spurious?
3. Apakah PE4259 dapat dikendalikan langsung dari DIO2 tanpa GPIO tambahan?
4. Apakah trace RF pada FR-4 2-layer 1,6 mm masih layak untuk 50 Ω?
5. Apakah layout ground plane, via stitching, dan pemisahan digital/RF cukup baik untuk prototipe?

### Yang divalidasi

- Rantai daya USB-C, proteksi input, LDO, dan rail analog/RF.
- Konfigurasi DC-DC internal SX1262 dengan induktor 15 µH.
- Jalur RF TX/RX melalui FL1, PE4259, dan DC block 47 pF.
- Kontrol otomatis TX/RX melalui DIO2.
- Layout 2-layer dengan ground plane menerus dan via fencing.

### Yang tidak divalidasi / di luar lingkup

- Sertifikasi SDPPI/Komdigi untuk produk akhir.
- Pengujian EMC penuh, thermal chamber, dan reliability.
- Range test jarak jauh dengan antena nyata.
- Kalibrasi produksi dan test fixture.
- Desain enclosure dan mekanikal final.

---

## Kepatuhan Spektrum Indonesia

Desain RF untuk pasar Indonesia harus mengikuti regulasi spektrum yang berlaku. Gen 1 diarahkan ke band LoRa yang legal, bukan band 868 MHz atau 915 MHz.

| Parameter | Ketentuan |
| :--- | :--- |
| **Dasar regulasi** | Permenkominfo No. 2 Tahun 2023 dan Kepmenkominfo No. 260 Tahun 2024 |
| **Band legal LPWAN** | **920–923 MHz** |
| **Regional parameter** | LoRaWAN **AS923-2** |
| **EIRP gateway** | Maksimum 400 mW (**26,02 dBm EIRP**) |
| **EIRP node** | Biasanya 14–20 dBm conducted; tidak boleh melebihi 26,02 dBm EIRP |
| **Aturan tambahan** | Duty cycle dan Listen-Before-Talk sesuai ketentuan |
| **Band terlarang** | 868 MHz (Eropa) dan 915 MHz (AS) karena tumpang tindih dengan spektrum berlisensi |
| **433 MHz** | 433,05–434,79 MHz dibatasi maksimum 16,4 mW (12,15 dBm) |

Implikasi desain:

- FL1 memiliki passband **862–928 MHz**, sehingga 920–923 MHz masih di dalam passband, tetapi relatif dekat dengan batas atas.
- Harmonisa kedua (≈ 1.846 MHz) dan ketiga (≈ 2.769 MHz) harus diredam. FL1 menargetkan redaman ≥ 20 dB pada 1724–1856 MHz dan ≥ 40 dB pada 2586–2784 MHz.
- Daya TX harus dikonfigurasi agar EIRP akhir, setelah gain antena, tidak melampaui batas.
- Produk akhir tetap memerlukan sertifikasi dan pengujian sesuai regulasi yang berlaku.

---

## Arsitektur Sistem

### Diagram Blok

```mermaid
flowchart LR
    subgraph PWR["Power"]
        USB["USB-C 5 V<br/>J1"] --> VBUS["VBUS"]
        J2P1["J2 pin 1<br/>5 V = VBUS"] --> VBUS
        VBUS --> D1["D1 TVS<br/>SMBJ5.0A"]
        VBUS --> C2["C2 100 nF"]
        VBUS --> FB1["FB1 ferrite"]
        FB1 --> D2["D2 SS34"]
        D2 --> P5["+5 V"]
        P5 --> C3["C3 10 uF"]
        P5 --> C4["C4 10 uF tantalum"]
        P5 --> U1["U1 TPS7A2033<br/>ultra-low-noise LDO"]
        U1 --> P33["+3.3 V"]
        P33 --> C1["C1 10 uF"]
        P33 --> FB2["FB2 ferrite"]
        FB2 --> P33A["+3.3VA"]
        P33A --> C5["C5 10 uF"]
        P33A --> C7["C7 10 uF"]
    end

    subgraph DIG["Digital / Host"]
        J2["J2 11-pin header"] <--> U3["U3 SX1262"]
        J2 --> EN["ENABLE_LDO"]
        EN --> U1
    end

    subgraph RF["RF Front-End"]
        U3 -- "RFO" --> FL1["FL1 Johanson<br/>balun + harmonic filter"]
        FL1 -- "RFI_P / RFI_N" --> U3
        FL1 -- "RF1 / RF2" --> U2["U2 PE4259<br/>SPDT RF switch"]
        U3 -- "DIO2" --> U2
        U2 -- "ANT" --> C8["C8 47 pF"] --> J3["J3 SMA<br/>50 ohm"]
    end

    P33A --> U3
    P33A --> U2
    P33A --> R3["R3 10 kOhm<br/>NSS pull-up"]
    R3 --> U3
```

### Pohon Daya

| Rail | Sumber | Kapasitor / filter | Beban utama |
| :--- | :--- | :--- | :--- |
| **VBUS** | USB-C J1 atau J2 pin 1 | C2 100 nF, D1 TVS | Input proteksi, FB1 |
| **+5 V** | VBUS → FB1 → D2 SS34 | C3 10 µF, C4 10 µF tantalum | Input U1 |
| **+3,3 V** | U1 TPS7A2033 | C1 10 µF | Digital, FB2 |
| **+3,3VA** | +3,3 V → FB2 | C5 10 µF, C7 10 µF | U3 VDD_IN/VBAT/VBAT_IO, U2 VDD, R3 pull-up |

Catatan penting:

- **D2 SS34** adalah Schottky seri antara VBUS (setelah FB1) dan rail +5 V. D2 mencegah rail +5 V mem-backfeed VBUS, tetapi **tidak** mencegah VBUS dari J2 pin 1 mem-backfeed USB host jika keduanya tersambung bersamaan.
- **J2 pin 1 adalah VBUS mentah**, bukan rail +5 V setelah D2. Lihat AUD-05.
- **ENABLE_LDO** memiliki pull-down internal 500 kΩ di TPS7A20. LDO default mati; pin EN harus ditarik HIGH untuk mengaktifkan regulator.
- +3,3VA adalah rail yang sama dengan +3,3 V secara DC, tetapi dipisahkan oleh ferrite bead dan didekopel untuk mengurangi noise RF.

### Aliran Sinyal RF

1. **TX:** SX1262 `RFO` (pin 23) → FL1 pin 1 → filter/balun → FL1 `SW_RFO` (pin 8) → C10 47 pF → `RF1_PATH` → PE4259 pin 1 → PE4259 common pin 5 → `ANT` → C8 47 pF → SMA J3.
2. **RX:** SMA J3 → C8 47 pF → `ANT` → PE4259 pin 5 → `RF2_PATH` → C11 47 pF → FL1 `SW_RFI` (pin 6) → balun → FL1 `RFI_P`/`RFI_N` (pin 4/3) → SX1262 pin 21/22.
3. **Kontrol:** SX1262 `DIO2` (pin 12) → PE4259 pin 4 (CTRL). DIO2 HIGH memilih RFC→RF1 (jalur TX); DIO2 LOW memilih RFC→RF2 (jalur RX).

---

## Desain Rangkaian

### 1. USB-C dan Proteksi Input

- **J1** memakai USB-C receptacle 16 pin, konfigurasi *sink*.
- **R1 dan R2** masing-masing 5,1 kΩ dari CC1/CC2 ke GND, meminta sumber 5 V standar. Tidak ada negosiasi USB Power Delivery; board hanya memakai 5 V.
- D+/D− dan SBU tidak terhubung; USB-C hanya berfungsi sebagai sumber daya.
- **D1 SMBJ5.0A** adalah TVS unidirectional pada VBUS.
- **C2 100 nF** mendekopel VBUS.
- **FB1** memisahkan noise dari VBUS sebelum masuk ke jalur +5 V.
- **D2 SS34** adalah Schottky seri yang mencegah rail +5 V mengalir balik ke VBUS.
- **C3 10 µF** dan **C4 10 µF tantalum** menjadi bulk capacitor pada rail +5 V.
- **TP5** menyediakan akses ke +5 V; **TP3** menyediakan akses ke +3,3 V.
- Drop maju D2 sekitar 0,3–0,5 V, sehingga rail +5 V aktual sekitar 4,5–4,7 V. Nilai ini masih di atas dropout TPS7A20 untuk beban SX1262, tetapi perlu diverifikasi saat TX daya tinggi.

> **Peringatan:** J2 pin 1 terhubung langsung ke VBUS. Jangan menghubungkan USB-C dan sumber 5 V eksternal di J2 secara bersamaan.

### 2. Regulator Ultra-Low-Noise TPS7A2033

- **U1** adalah TPS7A2033PDBVR dalam SOT-23-5.
- Input +5 V, output +3,3 V, arus maksimum 300 mA.
- Output noise typical sekitar **7 µVᵣₘₛ** (10 Hz–100 kHz, 300 mA) dan sekitar 10 µVᵣₘₛ pada 1 mA.
- **C1 10 µF** menstabilkan output +3,3 V.
- **EN** terhubung ke `ENABLE_LDO` pada J2 pin 2. Pin ini memiliki pull-down internal 500 kΩ, sehingga LDO mati jika dibiarkan floating.
- Pin 4 (NC) tidak terhubung.

Regulator ini dipilih karena receiver SX1262 dapat mencapai −148 dBm; noise rail yang buruk dapat mengganggu PLL, VCO, dan sensitivitas receiver.

### 3. Isolasi Rail Analog/RF +3,3VA

- **FB2** memisahkan +3,3 V digital dari +3,3VA.
- **C5 dan C7** masing-masing 10 µF mendekopel +3,3VA.
- +3,3VA menyuplai:
  - U3 pin 1 (`VDD_IN`), pin 10 (`VBAT`), pin 11 (`VBAT_IO`);
  - U2 pin 6 (`VDD`);
  - R3 pull-up 10 kΩ untuk NSS.
- Tujuannya adalah menjaga arus switching digital dan noise SPI tidak masuk ke supply RF.

### 4. SX1262 dan DC-DC Internal

- **U3** adalah SX1262IMLTRT, QFN-24 4×4 mm dengan exposed pad.
- **Y1** adalah crystal 32 MHz 4-pin. Pin 2 dan 4 crystal di-ground-kan; SX1262 memakai kapasitor load internal yang dapat dikalibrasi.
- **DIO3** (pin 6) tidak terhubung. Gen 1 tidak memakai TCXO.
- **L1 15 µH** menghubungkan `VREG` (pin 7) ke `DCC_SW` (pin 9), mengaktifkan buck converter internal.
- **C6 470 nF** adalah kapasitor DC-DC pada `VREG`.
- **C9 100 nF** men-shunt `VR_PA` (pin 24) ke GND untuk impedansi rendah pada frekuensi RF.
- **L2 27 nH** adalah RF choke yang menghubungkan `RFO` (pin 23) ke `VR_PA` (pin 24) untuk bias PA.

Mode DC-DC internal menurunkan konsumsi arus receive dibanding mode LDO internal, tetapi membutuhkan layout induktor dan kapasitor yang rapat.

### 5. Front-End RF: FL1 dan PE4259

**FL1 — Johanson 0900FM15K0039**

- Passband: **862–928 MHz**.
- Impedansi sisi antena: 50 Ω.
- Impedansi sisi transceiver: matching untuk SX1261/SX1262/LLCC68.
- Insertion loss TX: **1,1 dB typical** (1,4 dB max).
- Insertion loss RX: **1,5 dB typical** (2,0 dB max).
- Return loss: ≥ 10 dB.
- Redaman harmonisa:
  - 1724–1856 MHz: ≥ 20 dB;
  - 2586–2784 MHz: ≥ 40 dB;
  - 3448–3712 MHz: ≥ 40 dB.

FL1 menggabungkan fungsi balun, matching, dan low-pass harmonic filter dalam satu IPD 0805. Ini mengurangi jumlah komponen dan variasi antar-unit dibanding matching network diskrit.

**U2 — PE4259**

- SPDT reflective RF switch, 10 MHz–3 GHz.
- Insertion loss typical 0,35 dB @ 1 GHz.
- Isolation typical 30 dB @ 1 GHz.
- Input P1dB typical +33,5 dBm pada 2,3–3,3 V.
- Supply 1,8–3,3 V; Gen 1 memakai +3,3VA.
- Kontrol single-pin: pin 4 (`CTRL`), pin 6 (`VDD`).
- DIO2 HIGH → RFC ke RF1 (TX).
- DIO2 LOW → RFC ke RF2 (RX).

Karena SX1262 dapat dikonfigurasi agar DIO2 otomatis HIGH saat TX dan LOW saat RX, tidak ada GPIO tambahan yang dibutuhkan dari MCU host.

### 6. DC Block dan Perhitungan Kapasitansi

Tiga kapasitor 47 pF dipasang seri pada jalur RF:

- **C10** pada `RF1_PATH` (TX);
- **C11** pada `RF2_PATH` (RX);
- **C8** tepat sebelum konektor SMA.

Pada 923 MHz, reaktansi kapasitifnya adalah:

```text
Xc = 1 / (2π × f × C)
   = 1 / (2π × 923×10^6 × 47×10^-12)
   ≈ 3,67 Ω
```

Nilai ini cukup rendah dibanding impedansi sistem 50 Ω, sehingga insertion loss teoretis sangat kecil (≈ 0,006 dB). Fungsi utamanya adalah memblokir DC dari PA atau RF switch agar tidak masuk ke ground antena, sekaligus menjaga bias DC antar-blok tetap terpisah.

### 7. Clock, Reset, dan Sinyal Kontrol

| Sinyal | Pin SX1262 | Fungsi |
| :--- | :--- | :--- |
| `XTA` / `XTB` | 3 / 4 | Crystal 32 MHz |
| `NRESET` | 15 | Reset aktif LOW |
| `BUSY` | 14 | Indikator sibuk; harus diperiksa sebelum perintah SPI |
| `DIO1` | 13 | IRQ radio yang dapat dikonfigurasi |
| `DIO2` | 12 | Kontrol RF switch PE4259 |
| `DIO3` | 6 | Tidak terhubung (tanpa TCXO) |
| `NSS` | 19 | SPI slave select, pull-up 10 kΩ ke +3,3VA |

---

## Pinout dan Antarmuka

### Header J2 — 1×11 Pin, 2,54 mm

> **Koreksi dokumentasi:** README lama mencantumkan urutan `NSS, SCK, MOSI, MISO, RST, BUSY, DIO1, 3V3, GND, EN, 5V`. Berdasarkan netlist aktual, urutan pin **terbalik**. Tabel di bawah adalah pinout yang benar sesuai file PCB dan `netlist.ipc`.

| Pin | Net aktual | Fungsi | Arah | Catatan |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `VBUS` | 5 V input/output | Power | Terhubung langsung ke VBUS USB-C; **jangan backfeed** saat USB tersambung |
| **2** | `/ENABLE_LDO` | Enable LDO | Input | Pull-down internal 500 kΩ; harus HIGH untuk mengaktifkan U1 |
| **3** | `GND` | Ground | Power | — |
| **4** | `+3.3VA` | Rail 3,3 V analog/RF | Power | Output LDO yang difilter FB2; menyuplai U3 dan U2 |
| **5** | `/DIO1` | DIO1 SX1262 | Output/IRQ | Dapat dipakai sebagai interrupt radio |
| **6** | `/BUSY_LoRa` | BUSY SX1262 | Output | Harus LOW sebelum perintah SPI dikirim |
| **7** | `/RESET_LoRa` | NRESET SX1262 | Input | Aktif LOW |
| **8** | `/SPI.SPI_MISO` | SPI MISO | Output | 3,3 V logic |
| **9** | `/SPI.SPI_MOSI` | SPI MOSI | Input | 3,3 V logic |
| **10** | `/SPI.SPI_SCK` | SPI SCK | Input | Maksimum 16 MHz |
| **11** | `/SPI.SPI_NSS` | SPI NSS | Input | Pull-up 10 kΩ ke +3,3VA melalui R3 |

**Urutan koneksi yang disarankan (dari pin 1):**

```text
1  5V/VBUS
2  EN
3  GND
4  3V3
5  DIO1
6  BUSY
7  RST
8  MISO
9  MOSI
10 SCK
11 NSS
```

### U3 — SX1262IMLTRT (QFN-24 + EP)

| Pin | Nama | Net Gen 1 | Fungsi |
| :---: | :--- | :--- | :--- |
| EP | GND | `GND` | Exposed pad ground |
| 1 | `VDD_IN` | `+3.3VA` | Input supply PA regulator |
| 2 | `GND` | `GND` | Ground |
| 3 | `XTA` | `Net-(U3-XTA)` | Crystal / external reference |
| 4 | `XTB` | `Net-(U3-XTB)` | Crystal |
| 5 | `GND` | `GND` | Ground |
| 6 | `DIO3` | *unconnected* | Tidak dipakai; tanpa TCXO |
| 7 | `VREG` | `Net-(U3-VREG)` | Output regulator internal; ke L1/C6 |
| 8 | `GND` | `GND` | Ground |
| 9 | `DCC_SW` | `Net-(U3-DCC_SW)` | Switch output DC-DC; ke L1 |
| 10 | `VBAT` | `+3.3VA` | Supply RFIC |
| 11 | `VBAT_IO` | `+3.3VA` | Supply I/O digital |
| 12 | `DIO2` | `/DIO2` | Kontrol RF switch |
| 13 | `DIO1` | `/DIO1` | IRQ |
| 14 | `BUSY` | `/BUSY_LoRa` | Busy indicator |
| 15 | `NRESET` | `/RESET_LoRa` | Reset aktif LOW |
| 16 | `MISO` | `/SPI.SPI_MISO` | SPI MISO |
| 17 | `MOSI` | `/SPI.SPI_MOSI` | SPI MOSI |
| 18 | `SCK` | `/SPI.SPI_SCK` | SPI clock |
| 19 | `NSS` | `/SPI.SPI_NSS` | SPI slave select |
| 20 | `GND` | `GND` | Ground |
| 21 | `RFI_P` | `/RF_P` | Input receiver diferensial |
| 22 | `RFI_N` | `/RF_N` | Input receiver diferensial |
| 23 | `RFO` | `/RFO_TX` | Output transmitter |
| 24 | `VR_PA` | `Net-(U3-VR_PA)` | Supply PA; C9 dan L2 |

### U1 — TPS7A2033PDBVR (SOT-23-5)

| Pin | Nama | Net Gen 1 | Fungsi |
| :---: | :--- | :--- | :--- |
| 1 | `IN` | `+5V` | Input 5 V |
| 2 | `GND` | `GND` | Ground |
| 3 | `EN` | `/ENABLE_LDO` | Enable, aktif HIGH |
| 4 | `NC` | *unconnected* | Not connected |
| 5 | `OUT` | `+3.3V` | Output 3,3 V |

### U2 — PE4259 (SC-70-6)

| Pin | Nama | Net Gen 1 | Fungsi |
| :---: | :--- | :--- | :--- |
| 1 | `RF1` | `/RF1_PATH` | Port TX (melalui C10) |
| 2 | `GND` | `GND` | Ground |
| 3 | `RF2` | `/RF2_PATH` | Port RX (melalui C11) |
| 4 | `CTRL` | `/DIO2` | Kontrol switch |
| 5 | `RFC` | `/ANT` | Common ke SMA (melalui C8) |
| 6 | `VDD` | `+3.3VA` | Supply 3,3 V |

**Tabel kebenaran PE4259:**

| DIO2 | Jalur aktif | Mode |
| :---: | :--- | :--- |
| HIGH | RFC → RF1 | TX |
| LOW | RFC → RF2 | RX |

### FL1 — Johanson 0900FM15K0039

| Pin | Nama | Net Gen 1 | Fungsi |
| :---: | :--- | :--- | :--- |
| 1 | `RFO` | `/RFO_TX` | Input TX dari SX1262 |
| 2 | `GND` | `GND` | Ground |
| 3 | `RFI_N` | `/RF_N` | Output RX diferensial |
| 4 | `RFI_P` | `/RF_P` | Output RX diferensial |
| 5 | `GND` | `GND` | Ground |
| 6 | `SW_RFI` | `Net-(FL1-SW_RFI)` | RX switch path; ke C11 |
| 7 | `GND` | `GND` | Ground |
| 8 | `SW_RFO` | `Net-(FL1-SW_RFO)` | TX switch path; ke C10 |
| 9 | `GND` | `GND` | Ground |
| 10 | `GND` | `GND` | Ground |

### Test Point

| Test point | Net | Fungsi |
| :--- | :--- | :--- |
| TP1, TP2, TP4, TP6 | `GND` | Plated hole 2,0 mm di sudut board; dapat dipakai sebagai mounting/test point |
| TP3 | `+3.3V` | Verifikasi output LDO |
| TP5 | `+5V` | Verifikasi rail setelah FB1/D2 |

### Net Utama

| Net | Deskripsi |
| :--- | :--- |
| `VBUS` | 5 V langsung dari USB-C atau J2 pin 1 |
| `+5V` | Rail setelah FB1 dan D2 |
| `+3.3V` | Output LDO |
| `+3.3VA` | Rail analog/RF setelah FB2 |
| `/SPI.SPI_*` | Bus SPI ke SX1262 |
| `/DIO1`, `/DIO2`, `/BUSY_LoRa`, `/RESET_LoRa` | Sinyal kontrol/status SX1262 |
| `/RFO_TX`, `/RF_P`, `/RF_N` | Jalur RF antara SX1262 dan FL1 |
| `/RF1_PATH`, `/RF2_PATH`, `/ANT` | Jalur RF antara FL1, PE4259, dan SMA |

---

## PCB, Stack-up, dan Layout

### Dimensi dan Statistik

| Parameter | Nilai |
| :--- | :--- |
| **Outline aktual (`Edge.Cuts`)** | 65,4 × 25,45 mm |
| **Tebal board** | 1,6 mm |
| **Jumlah layer copper** | 2 (F.Cu, B.Cu) |
| **Jumlah footprint** | 39 (termasuk logo dan footprint kustom) |
| **Jumlah pad** | 138 |
| **Jumlah via** | 134 |
| **Jumlah segmen track** | 229 |
| **Jumlah net** | 39 |
| **Unrouted** | 0 |

> **Catatan audit:** dokumen lama menyebut 70 × 20 mm. Angka tersebut tidak sesuai dengan outline aktual di file PCB. Gunakan **65,4 × 25,45 mm** untuk mechanical/enclosure. Lihat AUD-02.

### Stack-up

| Lapisan | Material / tipe | Ketebalan |
| :--- | :--- | :--- |
| F.SilkS | Top silkscreen | — |
| F.Paste | Top solder paste | — |
| F.Mask | Top solder mask | 0,01 mm |
| F.Cu | Copper | 0,035 mm |
| Dielectric 1 | FR-4 core, εᵣ = 4,5, tanδ = 0,02 | 1,51 mm |
| B.Cu | Copper | 0,035 mm |
| B.Mask | Bottom solder mask | 0,01 mm |
| B.SilkS | Bottom silkscreen | — |

Total tebal ≈ **1,6 mm**. Stack-up ini adalah JLC0216A 2-layer standar, bukan controlled-impedance stack-up.

### Peran Layer

| Layer | Peran |
| :--- | :--- |
| **F.Cu** | Mayoritas komponen, distribusi daya, SPI, dan jalur RF CPWG |
| **B.Cu** | Ground plane utama dan referensi return path; routing sinyal minimal |
| **F.SilkS** | Legend komponen dan orientasi |
| **B.SilkS** | Label header dan artwork; perlu diperiksa orientasinya |

### Strategi Layout

- Ground plane B.Cu dibuat menerus di bawah jalur RF.
- 134 via stitching menjaga F.Cu dan B.Cu tetap pada potensial yang sama.
- Via fencing dipasang di sisi jalur RF dari FL1 → PE4259 → C8 → SMA untuk membatasi medan dan mengurangi crosstalk.
- Jalur SPI dan kontrol DIO dijauhkan dari jalur RF dan crystal.
- Crystal 32 MHz diletakkan dekat U3 dengan ground guard.
- Semua copper pour diikat ke GND; tidak ada copper floating.
- RF path dibuat sependek mungkin, tanpa stub, dan menghindari perubahan lebar mendadak.
- Empat plated hole 2,0 mm di sudut berfungsi sebagai mounting/test point GND.

### Analisis Impedansi 50 Ω

Pada 920–923 MHz, trace copper harus diperlakukan sebagai transmission line. Ketika impedansi transceiver (50 Ω), trace (Z₀), dan antena (50 Ω) tidak cocok, terjadi refleksi:

```text
Γ = (Z_L − Z₀) / (Z_L + Z₀)
VSWR = (1 + |Γ|) / (1 − |Γ|)
Return loss (dB) = −20 log10(|Γ|)
Mismatch loss (dB) = −10 log10(1 − |Γ|²)
```

Parameter analisis:

- FR-4, εᵣ = 4,5;
- H = 1,6 mm;
- T = 0,035 mm;
- f = 925 MHz;
- trace CPWG dengan ground plane.

| Skenario | Tipe trace | W (mm) | S (mm) | H (mm) | Z₀ (Ω) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Desain aktual Gen 1** | CPWG + ground | 0,32 | 0,20 | 1,60 | **76,45** | Mismatch (terlalu tinggi) |
| Target 50 Ω pada stack yang sama | CPWG + ground | 1,08 | 0,20 | 1,60 | 50,00 | Secara teori 50 Ω, tetapi terlalu lebar |
| Rekomendasi JLCPCB | Microstrip single-ended | 2,69 | — | 1,43 | 50,00 | Tidak praktis untuk pad 0402/0603 |

**Konsekuensi:**

| Z₀ | Γ | VSWR | Return loss | Mismatch loss |
| :---: | :---: | :---: | :---: | :---: |
| 76,45 Ω | 0,209 | 1,53 : 1 | 13,6 dB | ≈ 0,19 dB |
| 40 Ω | −0,111 | 1,25 : 1 | 19,1 dB | ≈ 0,05 dB |
| 30 Ω | −0,250 | 1,67 : 1 | 12,0 dB | ≈ 0,28 dB |

Angka 30–40 Ω berasal dari catatan **measured** pada title block PCB. Angka 76,45 Ω berasal dari perhitungan desain di technical report. Keduanya menunjukkan mismatch terhadap 50 Ω, tetapi nilainya tidak konsisten. Metode pengukuran 30–40 Ω tidak terdokumentasi, sehingga angka tersebut belum bisa dianggap final. Lihat AUD-03.

**Mengapa Gen 2 memakai 4-layer:**

- Pada 2-layer 1,6 mm, 50 Ω CPWG membutuhkan trace sangat lebar (≈ 1,08 mm).
- Trace lebar tidak kompatibel dengan pad 0402/0603 dan footprint PE4259, sehingga menimbulkan discontinuity kapasitif di setiap transisi.
- Dengan 4-layer dan prepreg ≈ 0,20 mm ke internal ground plane, 50 Ω CPWG bisa dicapai pada lebar ≈ 0,34 mm.
- Solusi 4-layer menjaga manufacturability, konsistensi impedansi, dan memungkinkan ground plane internal yang menerus.

<details>
<summary>Lihat screenshot perhitungan impedansi</summary>

| Actual Gen 1 (76,45 Ω) | Target 50 Ω CPWG |
| :---: | :---: |
| ![Actual impedance](DOCUMENTATION/ACTUAL_IMPEDANCE.png) | ![Target impedance](DOCUMENTATION/TARGET_IMPEDANCE.png) |

| Rekomendasi JLCPCB |
| :---: |
| ![JLCPCB recommended impedance](DOCUMENTATION/JLCPCB_RECOMMENDED_IMPEDANCE.png) |

</details>

### Preview PCB

| Top View (3D Render) | Bottom View (3D Render) |
| :---: | :---: |
| ![Top view](DOCUMENTATION/TOP_VIEW.png) | ![Bottom view](DOCUMENTATION/BOTTOM_VIEW.png) |

<details>
<summary>Lihat layout per layer</summary>

| Whole Layout | F.Cu | B.Cu |
| :---: | :---: | :---: |
| ![Whole layout](DOCUMENTATION/WHOLE_LAYOUT.png) | ![First layer](DOCUMENTATION/FIRST_LAYER.png) | ![Second layer](DOCUMENTATION/SECOND_LAYER.png) |

</details>

**File schematic:**

- [Schematic PDF](REPORTS/LoRa_Communication_Module.pdf)
- [Schematic SVG](REPORTS/LoRa_Communication_Module.svg)
- [Technical Report (DOCX)](REPORTS/LoRa_Node_Gen1_Technical_Report.docx)

---

## BOM dan Manufaktur

### Ringkasan BOM

| Designator | Nilai | Footprint | Fungsi |
| :--- | :--- | :--- | :--- |
| C1, C3, C5, C7 | 10 µF | 1206 | Bulk/decoupling +5 V, +3,3 V, +3,3VA |
| C10, C11, C8 | 47 pF | 0805 | DC block jalur RF |
| C2 | 100 nF | 0603 | Decoupling VBUS |
| C4 | 10 µF | CP_EIA-3216-18_Kemet-A | Bulk tantalum pada +5 V; **polaritas perlu diperhatikan** |
| C6 | 470 nF | 1206 | Kapasitor DC-DC `VREG` |
| C9 | 100 nF | 0805 | Shunt `VR_PA` |
| D1 | SMBJ5.0A | SMB | TVS VBUS |
| D2 | SS34 | SMA | Schottky seri VBUS → +5 V |
| FB1 | Ferrite bead | 0805 | Filter VBUS |
| FB2 | Ferrite bead | 0805 | Isolasi +3,3 V → +3,3VA |
| FL1 | 0900FM15K0039 | Johanson balun/filter | Balun + harmonic filter |
| J1 | USB-C 16P | USB4105-xx-A | Input 5 V |
| J2 | 1×11 pin | 2,54 mm header | Antarmuka host |
| J3 | SMA | Amphenol 132289 edge-mount | Konektor antena 50 Ω |
| L1 | 15 µH | LQH2MCN150K02L | Induktor DC-DC internal SX1262 |
| L2 | 27 nH | 0603 | RF choke bias PA |
| R1, R2 | 5,1 kΩ | 0603 | CC1/CC2 USB-C |
| R3 | 10 kΩ | 0603 | Pull-up NSS |
| TP1, TP2, TP4, TP6 | GND | Plated hole 2,0 mm | Mounting/test point |
| TP3 | +3,3 V | Test pad 2,0 × 2,0 mm | Test point |
| TP5 | +5 V | Test pad 2,0 × 2,0 mm | Test point |
| U1 | TPS7A2033PDBVR | SOT-23-5 | LDO 3,3 V ultra-low-noise |
| U2 | PE4259 | SC-70-6 | SPDT RF switch |
| U3 | SX1262IMLTRT | QFN-24 4×4 mm | Transceiver LoRa |
| Y1 | 32 MHz | Crystal 3225 4-pin | Referensi clock |

**Total komponen:** 34 unit (25 baris BOM, termasuk test point dan konektor).

> **Catatan manufaktur:** kolom `LCSC Part #` pada [`PRODUCTION_FILES/bom.csv`](PRODUCTION_FILES/bom.csv) masih kosong. BOM ini belum siap langsung untuk JLCPCB assembly tanpa pemetaan part number. Lihat AUD-04.

### File Produksi

| File | Isi |
| :--- | :--- |
| [`PRODUCTION_FILES/LoRa_Node_Project_-_GEN_1_1.zip`](PRODUCTION_FILES/LoRa_Node_Project_-_GEN_1_1.zip) | Gerber, drill, dan file fabrikasi |
| [`PRODUCTION_FILES/bom.csv`](PRODUCTION_FILES/bom.csv) | Bill of Materials |
| [`PRODUCTION_FILES/positions.csv`](PRODUCTION_FILES/positions.csv) | Posisi komponen / CPL |
| [`PRODUCTION_FILES/designators.csv`](PRODUCTION_FILES/designators.csv) | Daftar designator |
| [`PRODUCTION_FILES/netlist.ipc`](PRODUCTION_FILES/netlist.ipc) | Netlist IPC-D-356A |

### Catatan Assembly

- **C4** adalah tantalum 10 µF pada rail +5 V. Footprint asli memiliki polaritas terbalik terhadap schematic; saat assembly manual, C4 dirotasi 180°. File `positions.csv` masih mencatat C4 pada rotasi 0°, sehingga CPL tersebut **tidak boleh** dipakai apa adanya. Untuk batch berikutnya, perbaiki footprint dan CPL sebelum fabrikasi.
- **D1** dan **D2** adalah diode; periksa arah katoda.
- **U3** QFN-24 memiliki exposed pad; pastikan solder paste dan reflow sesuai.
- **FL1** adalah IPD 0805 dengan pin 1 sebagai `RFO`; periksa orientasi.
- **J2 pin 1** adalah VBUS/5 V. Verifikasi dengan continuity test sebelum menyambungkan host.
- **J3** adalah SMA edge-mount; pastikan center pin terhubung ke C8/U2 dan shield ke GND.
- Gunakan ESD precaution saat menangani SX1262, PE4259, dan FL1.

---

## Errata dan Audit

Bagian ini menggabungkan errata dari technical report dengan hasil audit ulang terhadap file desain. Tujuannya adalah memisahkan **temuan desain** dari **kesalahan dokumentasi**.

### Ringkasan Temuan

| ID | Tingkat | Temuan | Dampak | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ERR-01** | Tinggi | Impedansi RF ≈ 76,45 Ω, bukan 50 Ω | Mismatch, range terbatas, PA stress | Diterima; Gen 2 4-layer |
| **ERR-02** | Tinggi | Polaritas C4 terbalik terhadap footprint | Risiko kerusakan/ledakan tantalum | Workaround rotasi 180° |
| **AUD-01** | Tinggi | Urutan pin J2 di README lama terbalik | Risiko miswiring daya/SPI | README dikoreksi |
| **AUD-02** | Sedang | Dimensi board lama 70 × 20 mm | Risiko enclosure tidak cocok | Dikoreksi ke 65,4 × 25,45 mm |
| **AUD-03** | Sedang | Angka measured 30–40 Ω vs calculated 76,45 Ω | Ketidakpastian impedansi aktual | Perlu VNA/TDR |
| **AUD-04** | Sedang | LCSC part number kosong di BOM | Tidak bisa langsung assembly | Perlu pemetaan part |
| **AUD-05** | Sedang | J2 pin 1 adalah VBUS mentah | Risiko backfeed USB | Beri warning penggunaan |
| **AUD-06** | Rendah | DIO3 tidak terhubung / tanpa TCXO | Tidak boleh konfigurasi TCXO | By design |
| **AUD-07** | Rendah | FL1 passband berakhir di 928 MHz | Margin tipis di 923 MHz | Perlu verifikasi |

### ERR-01 — RF Impedance Mismatch

**Bukti:**

- Trace RF aktual: CPWG W = 0,32 mm, S = 0,20 mm, H = 1,6 mm.
- Hasil kalkulasi: Z₀ ≈ 76,45 Ω.
- Target sistem: 50 Ω.
- Untuk 50 Ω pada stack yang sama, W harus ≈ 1,08 mm (CPWG) atau 2,69 mm (microstrip).

**Dampak:**

- Refleksi dan VSWR > 1,5 : 1.
- Mismatch loss sekitar 0,19 dB pada 76,45 Ω.
- Range dan efisiensi PA berkurang; PA dapat mengalami stress pada daya tinggi.
- Board tidak cocok untuk pengujian jarak jauh atau sertifikasi RF.

**Mitigasi:**

- Gunakan hanya untuk pengujian laboratorium jarak pendek.
- Gunakan attenuator/load 50 Ω saat pengujian TX.
- Jangan mengoperasikan daya maksimum tanpa pengukuran.
- Gen 2: pindah ke 4-layer dengan internal ground plane, H ≈ 0,20 mm, W ≈ 0,34 mm.

### ERR-02 — Polaritas C4

**Bukti:**

- C4 adalah kapasitor tantalum 10 µF pada rail +5 V.
- Pada footprint `CP_EIA-3216-18_Kemet-A`, pin 1 adalah terminal positif.
- Netlist Gen 1: pin 1 C4 = `GND`, pin 2 = `+5V`.
- Artinya, polaritas footprint terbalik terhadap schematic.

**Dampak:**

- Tantalum dapat rusak, memanas, atau gagal jika dipasang dengan polaritas salah.
- Dapat menyebabkan short pada rail +5 V.

**Mitigasi:**

- Saat assembly manual, rotasi C4 180°.
- Tandai board/prototype dengan jelas.
- Gen 2: perbaiki orientasi footprint dan tambahkan DRC/ERM check.

> **Koreksi dokumentasi:** technical report menyebut C4 sebagai “LDO output capacitor”. Berdasarkan netlist, C4 berada di **rail +5 V input**, bukan output LDO. Ini adalah koreksi dokumentasi, bukan perubahan desain.

### AUD-01 — Urutan Pin J2 Terbalik

**Bukti:**

- Netlist aktual:
  - Pin 1 = `VBUS`
  - Pin 2 = `/ENABLE_LDO`
  - Pin 3 = `GND`
  - Pin 4 = `+3.3VA`
  - Pin 5 = `/DIO1`
  - Pin 6 = `/BUSY_LoRa`
  - Pin 7 = `/RESET_LoRa`
  - Pin 8 = `MISO`
  - Pin 9 = `MOSI`
  - Pin 10 = `SCK`
  - Pin 11 = `NSS`
- README lama menulis urutan sebaliknya: `NSS → 5V`.

**Dampak:**

- Jika host disambungkan mengikuti urutan lama, 5 V dapat masuk ke pin SPI/NSS dan GND dapat tertukar.
- Risiko kerusakan SX1262 dan host MCU.

**Mitigasi:**

- Gunakan tabel pinout aktual di README ini.
- Verifikasi koneksi dengan multimeter sebelum memberi daya.
- Perbaiki silkscreen/label kabel pada batch berikutnya.

### AUD-02 — Dimensi Board

**Bukti:**

- `Edge.Cuts` rect: (65,3175; 50,5725) ke (130,7175; 76,0225).
- Dimensi: 65,4 × 25,45 mm.
- Dokumen lama: 70 × 20 mm.

**Dampak:**

- Enclosure, mounting hole, dan clearance mekanikal bisa salah.
- Referensi untuk Gen 2 bisa keliru.

**Mitigasi:**

- Gunakan 65,4 × 25,45 mm.
- Ukur ulang dengan caliper setelah board diterima.
- Perbarui dokumen mekanikal.

### AUD-03 — Measured vs Calculated Impedance

**Bukti:**

- Title block PCB mencatat: “measured ~30–40 Ohm vs 50 Ohm target”.
- Technical report menghitung Z₀ ≈ 76,45 Ω dari geometri trace dan stack-up.

**Dampak:**

- Tidak ada angka impedansi aktual yang dapat dipercaya sepenuhnya.
- Perbedaan bisa disebabkan oleh metode pengukuran, stack-up aktual, lebar trace, atau kesalahan interpretasi.

**Mitigasi:**

- Lakukan pengukuran VNA/TDR pada trace RF.
- Catat S11, VSWR, dan Z₀ pada 920–923 MHz.
- Simpan data pengukuran di repositori.
- Gunakan hasil pengukuran untuk memutuskan apakah Gen 1 layak untuk test tertentu.

### AUD-04 — BOM Belum Siap Assembly

**Bukti:**

- Semua kolom `LCSC Part #` pada `bom.csv` kosong.
- Beberapa footprint hanya berupa nama package (1206, 0805, 0603) tanpa part number spesifik.

**Dampak:**

- JLCPCB/assembly house tidak dapat memesan komponen secara otomatis.
- Risiko komponen salah atau tidak tersedia.

**Mitigasi:**

- Petakan setiap designator ke LCSC part number.
- Verifikasi nilai, toleransi, tegangan, dan ukuran.
- Simpan BOM final terpisah dari BOM draft.

### AUD-05 — J2 Pin 1 adalah VBUS Mentah

**Bukti:**

- Netlist: J2 pin 1 = `VBUS`.
- D2 berada di antara FB1 dan rail `+5V`, bukan di antara J2 dan VBUS.
- D2 mencegah `+5V` → VBUS, tetapi tidak mencegah VBUS → USB host.

**Dampak:**

- Jika sumber 5 V eksternal dihubungkan ke J2 pin 1 saat USB-C tersambung, terjadi backfeed ke host USB.
- Jika USB-C tidak tersambung, J2 pin 1 dapat menjadi input daya, tetapi tetap melewati D2 untuk mencapai rail +5 V.

**Mitigasi:**

- Jangan hubungkan USB-C dan 5 V eksternal di J2 secara bersamaan.
- Beri label “VBUS / 5 V” pada kabel.
- Untuk Gen 2, pertimbangkan ideal-diode/ORing yang benar.

### AUD-06 — DIO3 Tidak Terhubung / Tanpa TCXO

**Bukti:**

- U3 pin 6 (`DIO3`) = `unconnected-(U3-DIO3-Pad6)`.
- Clock memakai crystal 32 MHz Y1.

**Dampak:**

- Jika firmware dikonfigurasi untuk TCXO melalui DIO3, radio tidak akan mendapat clock yang benar.
- Stabilitas frekuensi bergantung pada crystal dan kalibrasi internal.

**Mitigasi:**

- Jangan aktifkan TCXO control di firmware.
- Gunakan konfigurasi crystal 32 MHz.
- Lakukan kalibrasi image dan frekuensi sesuai datasheet.

### AUD-07 — FL1 di Batas Atas Passband

**Bukti:**

- FL1 passband: 862–928 MHz.
- Band legal: 920–923 MHz.
- Harmonisa kedua/ketiga berada dalam band stop yang dispesifikasikan.

**Dampak:**

- Secara teori masih masuk, tetapi margin passband di atas 923 MHz tipis.
- Perubahan komponen atau toleransi dapat mempengaruhi matching.

**Mitigasi:**

- Ukur S11/S21 FL1 pada 920, 922, dan 923 MHz.
- Verifikasi harmonisa pada daya TX yang akan dipakai.
- Jika margin kurang, pertimbangkan filter tambahan atau komponen alternatif di Gen 2.

---

## Bring-up dan Penggunaan

### Peringatan Keselamatan

- Gunakan sumber daya dengan **current limit** saat pertama kali menyalakan board.
- Jangan menyambungkan antena dummy/antenna tanpa attenuator saat menguji daya tinggi di lab.
- Jangan menghubungkan USB-C dan sumber 5 V eksternal di J2 secara bersamaan.
- Pastikan C4 sudah terpasang dengan polaritas benar.
- Gunakan gelang ESD saat menangani board.

### Checklist Bring-up

1. **Visual inspection**
   - Periksa solder bridge, terutama pada U3 QFN dan U2 SC-70.
   - Periksa orientasi C4, D1, D2, FL1, dan U3 pin 1.
   - Periksa apakah J2 pin 1 benar-benar terhubung ke VBUS.

2. **Continuity test**
   - `VBUS` ke J1 VBUS dan J2 pin 1.
   - `GND` ke J1 GND, J2 pin 3, TP1/2/4/6, dan shield SMA.
   - `+5V` ke TP5 dan U1 pin 1.
   - `+3.3V` ke TP3 dan U1 pin 5.
   - `+3.3VA` ke U3 pin 1/10/11 dan U2 pin 6.
   - Tidak ada short antara `+5V`, `+3.3V`, `+3.3VA`, dan `GND`.

3. **Power-up tanpa beban RF**
   - Beri 5 V dengan limit arus rendah (misalnya 100 mA).
   - Ukur TP5 ≈ 5 V (dikurangi drop D2).
   - Tarik `ENABLE_LDO` HIGH; ukur TP3 ≈ 3,3 V.
   - Ukur `+3.3VA` di J2 pin 4.
   - Periksa arus diam; jika terlalu tinggi, matikan segera.

4. **Clock dan SPI**
   - Periksa crystal 32 MHz dengan oscilloscope/probe.
   - Reset SX1262, tunggu `BUSY` LOW.
   - Baca register/versi chip melalui SPI.
   - Pastikan SPI mode dan clock sesuai datasheet.

5. **RF TX**
   - Konfigurasi DIO2 sebagai RF switch.
   - Gunakan 50 Ω load/attenuator.
   - Mulai dari daya rendah; ukur frekuensi, output power, dan harmonisa.
   - Naikkan daya secara bertahap sambil memantau arus dan suhu.

6. **RF RX**
   - Hubungkan signal generator melalui attenuator.
   - Ukur RSSI/PER pada level sinyal yang diketahui.
   - Bandingkan dengan perhitungan sensitivity.

7. **Antenna test**
   - Lakukan hanya setelah pengujian conducted selesai.
   - Gunakan antena 920–923 MHz dengan VSWR yang baik.
   - Patuhi duty cycle dan batas EIRP.

### Tabel Verifikasi Cepat

| Titik | Nilai yang diharapkan | Catatan |
| :--- | :--- | :--- |
| TP5 | ≈ 5 V | Setelah FB1 dan D2; drop Schottky normal |
| TP3 | ≈ 3,3 V | Hanya jika `ENABLE_LDO` HIGH |
| J2 pin 4 | ≈ 3,3 V | Rail +3,3VA |
| U3 pin 7 (`VREG`) | Sesuai DC-DC internal | Ukur dengan scope, hati-hati |
| U3 pin 24 (`VR_PA`) | Bias PA | Jangan short ke GND |
| U2 pin 4 | 0 V atau 3,3 V | Mengikuti DIO2 |
| J3 center | Terhubung ke C8/U2 pin 5 | Tanpa DC ke ground |

---

## Integrasi Firmware

Gen 1 tidak memiliki MCU onboard. Host harus menyediakan SPI, GPIO reset, GPIO busy, DIO1, dan kontrol enable LDO.

### Urutan Inisialisasi yang Disarankan

```text
1. Set ENABLE_LDO = HIGH.
2. Tunggu rail +3.3V dan +3.3VA stabil.
3. Reset SX1262:
   - NRESET = LOW selama minimal 100 us.
   - NRESET = HIGH.
   - Tunggu BUSY = LOW.
4. Konfigurasi DIO2 sebagai RF switch control.
5. Pilih mode regulator DC-DC.
6. Kalibrasi image untuk band 920–923 MHz.
7. Konfigurasi PA untuk SX1262.
8. Set frekuensi 920–923 MHz.
9. Set parameter LoRa (SF, BW, CR, preamble, sync word).
10. Konfigurasi DIO1 IRQ.
11. Masuk ke mode TX atau RX.
```

### Konfigurasi Penting

| Item | Nilai / Catatan |
| :--- | :--- |
| **DIO2 sebagai RF switch** | Aktifkan; DIO2 HIGH = TX, LOW = RX |
| **DIO3 / TCXO** | Jangan aktifkan; DIO3 tidak terhubung |
| **Regulator** | DC-DC internal, dengan L1 15 µH dan C6 470 nF |
| **Frekuensi** | 920–923 MHz; mulai dari 923 MHz untuk pengujian |
| **PA** | SX1262 high-power PA; mulai dari daya rendah |
| **SPI** | NSS active low; SCK maksimum 16 MHz; periksa BUSY |
| **Logic level** | 3,3 V; jangan beri 5 V ke pin SPI |
| **NSS** | Pull-up 10 kΩ ke +3,3VA; aman saat host boot |
| **Reset** | Aktif LOW; pastikan tidak floating |
| **DIO1** | Konfigurasi sebagai IRQ (TxDone/RxDone/Timeout) |

### Contoh Pseudocode

```c
/* Pseudocode; nama API bergantung pada driver SX126x yang dipakai. */

enable_ldo(true);
delay_ms(10);

sx126x_reset();
sx126x_wait_busy_low();

sx126x_set_standby(SX126X_STANDBY_RC);
sx126x_set_regulator_mode(SX126X_REGULATOR_DC_DC);
sx126x_set_dio2_as_rf_switch(true);
sx126x_set_dio3_as_tcxo_ctrl(false);

sx126x_calibrate_image(920, 923);
sx126x_set_pa_config(/* SX1262 PA config */);
sx126x_set_rf_frequency(923000000);

sx126x_set_packet_type(SX126X_PACKET_TYPE_LORA);
sx126x_set_modulation_params(/* SF, BW, CR */);
sx126x_set_packet_params(/* preamble, header, payload, CRC, invertIQ */);

sx126x_set_dio_irq_params(/* TxDone | RxDone | Timeout */);
sx126x_set_tx_params(/* power, ramp time */);
```

> Selalu mengacu pada datasheet SX1261/2 dan driver yang digunakan. Nama fungsi di atas hanya ilustrasi urutan, bukan API final.

---

## Rencana Pengujian

| No | Pengujian | Metode | Kriteria / Target | Status |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Visual & polarity | Mikroskop / visual | Tidak ada solder bridge; C4 benar | Wajib |
| 2 | Short test | Multimeter | Tidak ada short antar-rail | Wajib |
| 3 | Rail +5 V | DMM | ≈ 5 V setelah D2 | Wajib |
| 4 | Rail +3,3 V | DMM | 3,3 V ± 3% | Wajib |
| 5 | Rail +3,3VA | DMM/scope | 3,3 V, noise rendah | Wajib |
| 6 | EN LDO | DMM | LDO mati saat EN LOW, hidup saat HIGH | Wajib |
| 7 | Crystal | Scope/counter | 32 MHz ± toleransi | Wajib |
| 8 | SPI | Logic analyzer | Komunikasi stabil, BUSY benar | Wajib |
| 9 | TX frequency | Spectrum analyzer | 920–923 MHz | Wajib |
| 10 | TX power | Power meter | Sesuai setting, tidak melebihi batas | Wajib |
| 11 | Harmonisa | Spectrum analyzer | Sesuai batas regulasi | Wajib |
| 12 | S11/VSWR | VNA | Target < 2:1; Gen 1 kemungkinan gagal | Penting |
| 13 | RX sensitivity | Signal generator + BER/PER | Mendekati −148 dBm + loss front-end | Penting |
| 14 | Range test | RSSI/PER | Jarak pendek, line-of-sight | Laboratorium |
| 15 | Thermal | Thermal camera/thermocouple | Tidak ada hotspot berlebih | Penting |
| 16 | Current consumption | DMM/scope | RX/TX sesuai datasheet | Penting |

**Estimasi link budget (typical, belum diukur):**

| Arah | Blok | Loss/Gain | Hasil |
| :--- | :--- | :---: | :---: |
| TX | SX1262 PA | +22,0 dBm | +22,0 dBm |
| TX | FL1 insertion loss | −1,1 dB | +20,9 dBm |
| TX | PE4259 insertion loss | −0,35 dB | +20,55 dBm |
| TX | C8 47 pF | ≈ −0,01 dB | +20,54 dBm |
| TX | Antenna gain (contoh 2 dBi) | +2,0 dBi | **≈ +22,54 dBm EIRP** |
| RX | Antenna + C8 + PE4259 + FL1 | ≈ −1,86 dB | — |
| RX | Sensitivity chip | −148 dBm | **≈ −146,1 dBm** |

Angka di atas hanya estimasi berdasarkan datasheet. Mismatch impedansi, toleransi komponen, dan layout aktual dapat menurunkan performa.

---

## Keterbatasan dan Roadmap

### Keterbatasan Gen 1

- **Impedansi RF tidak 50 Ω** pada trace CPWG 0,32 mm.
- **Stack-up 2-layer 1,6 mm** tidak memungkinkan 50 Ω dengan trace sempit.
- **C4 polarity** pada footprint asli terbalik.
- **Tanpa TCXO**; DIO3 tidak terhubung.
- **Tanpa MCU onboard**; host harus menyediakan SPI dan kontrol.
- **Tanpa RF shield**; rentan terhadap interferensi eksternal.
- **Antena tidak onboard**; antena 920–923 MHz harus disambungkan ke SMA J3.
- **USB-C hanya untuk daya**; D+/D− dan SBU tidak terhubung.
- **J2 pin 1 = VBUS mentah**; risiko backfeed USB.
- **Tidak ada fuse/resettable polyfuse** pada jalur 5 V; gunakan sumber dengan current limit.
- **BOM belum memiliki LCSC part number**.
- **Belum ada data pengukuran VNA/daya yang tersimpan**.
- **Belum tersertifikasi** untuk penggunaan komersial.

### Roadmap Gen 2

| Area | Perbaikan |
| :--- | :--- |
| **Stack-up** | 4-layer, internal ground plane, prepreg ≈ 0,20 mm |
| **Impedansi** | CPWG 50 Ω dengan W ≈ 0,34 mm |
| **Footprint** | Perbaiki polaritas C4 dan tambah DRC |
| **Clock** | Pertimbangkan TCXO jika dibutuhkan |
| **RF** | Shield, filter tambahan, dan margin passband |
| **Daya** | Ideal diode/ORing untuk input ganda |
| **Manufaktur** | BOM dengan LCSC part number dan test fixture |
| **Dokumentasi** | Simpan data VNA, power, dan sensitivity |

---

## Struktur Repositori

```text
LoRa_Project/
├── README.md                         # Dokumentasi lengkap ini
├── DATASHEETS/                       # Datasheet komponen
│   ├── SX1261.PDF
│   ├── Semtech SX1262 Application.pdf
│   ├── Johanson_0900FM15K0039001E.pdf
│   ├── PE4259_Peregrine_Semiconductor.pdf
│   └── tps7a20.pdf
├── DOCUMENTATION/                    # Render 3D, layer, dan screenshot impedansi
│   ├── ACTUAL_IMPEDANCE.png
│   ├── BOTTOM_VIEW.png
│   ├── FIRST_LAYER.png
│   ├── JLCPCB_RECOMMENDED_IMPEDANCE.png
│   ├── SECOND_LAYER.png
│   ├── TARGET_IMPEDANCE.png
│   ├── TOP_VIEW.png
│   └── WHOLE_LAYOUT.png
├── KICAD_ARCHIVES/                   # Proyek KiCad native
│   ├── LoRa_Communication_Module.kicad_pcb
│   ├── LoRa_Communication_Module.kicad_pro
│   └── LoRa_Communication_Module.kicad_sch
├── PRODUCTION_FILES/                 # File fabrikasi dan assembly
│   ├── LoRa_Node_Project_-_GEN_1_1.zip
│   ├── bom.csv
│   ├── designators.csv
│   ├── positions.csv
│   └── netlist.ipc
└── REPORTS/                          # Laporan teknis dan schematic export
    ├── LoRa_Communication_Module.pdf
    ├── LoRa_Communication_Module.svg
    └── LoRa_Node_Gen1_Technical_Report.docx
```

---

## Referensi

### Datasheet dan Application Note

- Semtech, **SX1261/SX1262 Data Sheet**, Rev. 1.1, December 2017.
- Semtech, **SX1262 Application Note**.
- Johanson Technology, **0900FM15K0039001E — 862–928 MHz Impedance-matched Filter for Semtech SX126x**.
- Peregrine Semiconductor, **PE4259 — SPDT High Power UltraCMOS RF Switch, 10 MHz–3.0 GHz**.
- Texas Instruments, **TPS7A20 — 300 mA Ultra-Low-Noise LDO**.

### Regulasi dan Standar

- **Permenkominfo No. 2 Tahun 2023** tentang Penggunaan Spektrum Frekuensi Radio Berdasarkan Lisensi Kelas.
- **Kepmenkominfo No. 260 Tahun 2024** tentang Standar Teknis Perangkat Jarak Dekat (SRD).
- **LoRaWAN Regional Parameters — AS923-2**.

### Dokumen Proyek

- [`REPORTS/LoRa_Node_Gen1_Technical_Report.docx`](REPORTS/LoRa_Node_Gen1_Technical_Report.docx) — laporan teknis lengkap.
- [`REPORTS/LoRa_Communication_Module.pdf`](REPORTS/LoRa_Communication_Module.pdf) — schematic PDF.
- [`REPORTS/LoRa_Communication_Module.svg`](REPORTS/LoRa_Communication_Module.svg) — schematic SVG.

---

## Lisensi dan Kredit

**Desain dan dokumentasi:** Maulana Farizki (`Kelepon_goreng`).

Repositori ini tidak menyertakan file `LICENSE` eksplisit. Untuk penggunaan ulang, redistribusi, atau penggunaan komersial, hubungi pemilik proyek. Desain ini menyertakan karya pihak ketiga (footprint, logo, dan datasheet) yang tunduk pada lisensi masing-masing.

---

## Glosarium

| Istilah | Arti |
| :--- | :--- |
| **AS923-2** | Regional parameter LoRaWAN untuk band 920–923 MHz |
| **CPWG** | Coplanar Waveguide with Ground |
| **DC block** | Kapasitor seri yang memblokir DC tetapi meneruskan RF |
| **EIRP** | Effective Isotropic Radiated Power |
| **IPD** | Integrated Passive Device |
| **LDO** | Low-Dropout Regulator |
| **PA** | Power Amplifier |
| **SPDT** | Single-Pole Double-Throw |
| **SRD** | Short-Range Device |
| **VSWR** | Voltage Standing Wave Ratio |
| **Z₀** | Characteristic impedance |

---

## Changelog Dokumentasi

| Tanggal | Versi | Perubahan |
| :--- | :--- | :--- |
| 2026-10-26 | Rev 1 | Desain hardware dan technical report |
| 2026-12-08 | README v1.1 | Dokumentasi lengkap; rekonsiliasi pinout, dimensi, BOM, dan impedance audit |

---

> **Disclaimer:** Gen 1 adalah prototipe laboratorium yang sudah discontinued. Informasi di README ini disusun dari file desain, netlist, BOM, datasheet, dan laporan teknis yang tersedia. Selalu verifikasi board fisik dengan pengukuran sebelum digunakan. Pengoperasian pemancar RF harus mematuhi regulasi spektrum Indonesia yang berlaku.
