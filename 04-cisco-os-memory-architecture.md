# Modul 04: Arsitektur Memori & Ragam Sistem Operasi Cisco

## 1. Komponen Memori pada Perangkat Cisco

Untuk memahami cara kerja Cisco IOS dan proses booting, administrator wajib memahami 4 komponen memori utama pada Router dan Switch:

```text
+--------------------------------------------------------------------------+
|                        ARSITEKTUR MEMORI CISCO                           |
+--------------------------------------------------------------------------+
|  1. ROM (Read-Only Memory)                                               |
|     - Menyimpan program bootstrap (POST - Power On Self Test).           |
|     - Menyimpan ROMMON (ROM Monitor / mini OS untuk recovery).          |
+--------------------------------------------------------------------------+
|  2. Flash Memory (EEPROM)                                                |
|     - Tempat penyimpanan permanen file citra Sistem Operasi (Cisco IOS). |
|     - Tetap tersimpan meskipun perangkat dimatikan.                      |
+--------------------------------------------------------------------------+
|  3. NVRAM (Non-Volatile RAM)                                             |
|     - Tempat tersimpannya 'startup-config' (konfigurasi permanen).       |
|     - Menyimpan Configuration Register (misal: 0x2102 atau 0x2142).     |
|     - Tidak hilang saat perangkat mati atau direstart.                   |
+--------------------------------------------------------------------------+
|  4. RAM (Random Access Memory)                                           |
|     - Tempat berjalannya 'running-config' (konfigurasi aktif).           |
|     - Menyimpan routing table, ARP cache, dan MAC address table.         |
|     - HILANG jika perangkat mati listrik/restart tanpa disimpan!         |
+--------------------------------------------------------------------------+
```

### Ringkasan File Konfigurasi:
* **`running-config`**: Konfigurasi yang sedang berjalan di RAM saat ini. Setiap perubahan command yang diketik langsung masuk ke sini.
* **`startup-config`**: Konfigurasi yang tersimpan di NVRAM. Konfigurasi inilah yang akan dibaca saat router/switch booting pertama kali.

### Command Manajemen Memori & Konfigurasi:
```cisco
show running-config               !-- Melihat konfigurasi aktif di RAM
show startup-config               !-- Melihat konfigurasi tersimpan di NVRAM
copy running-config startup-config !-- Menyimpan config dari RAM ke NVRAM
show version                      !-- Melihat versi IOS, uptime, dan config-register
erase startup-config              !-- Menghapus config di NVRAM (reset pabrik)
reload                            !-- Merestart perangkat
```

---

## 2. Ragam Jenis Sistem Operasi Cisco (Cisco OS Family)

Di dunia industri dan enterprise, Cisco memiliki beberapa varian sistem operasi yang disesuaikan dengan kebutuhan arsitektur jaringan:

| No | Sistem Operasi | Peruntukan & Karakteristik | Contoh Seri Perangkat |
| :---: | :--- | :--- | :--- |
| **1** | **Cisco IOS** (Classic) | Sistem operasi monolitik klasik yang paling banyak digunakan di lab dasar, sekolah, dan ujian sertifikasi CCNA. | Cisco 1900/2900 Router, Catalyst 2960 Switch |
| **2** | **Cisco IOS XE** | Versi modern dari IOS berbasis kernel Linux modular. Proses sistem berjalan di ruang terpisah (*control plane* dan *data plane* terpisah). Command CLI tetap familiar mirip IOS klasik. | Cisco Catalyst 9000 series, ASR 1000, ISR 4000 |
| **3** | **Cisco IOS XR** | Dirancang khusus untuk router skala raksasa / Tier-1 Service Provider & Core ISP. Menggunakan microkernel QNX dan konsep **Commit** (konfigurasi tidak langsung aktif sebelum diverifikasi dan di-`commit`). | Cisco ASR 9000, CRS, NCS |
| **4** | **Cisco NX-OS** | Sistem operasi khusus data center. Sangat stabil, mendukung Virtual Device Contexts (VDC), VXLAN, dan arsitektur Spine-Leaf. | Cisco Nexus 9000, 7000, 3000 Series |
| **5** | **ASA OS / FTD** (Firepower Threat Defense) | Sistem operasi khusus keamanan (Next-Generation Firewall / UTM) yang mengombinasikan stateful firewall dengan Snort IPS engine. | Cisco ASA 5500-X, Firepower 1000/2100 |
