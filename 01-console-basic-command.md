# Modul 01: Remote Console & Command Basic Cisco

## 1. Konsep Remote Menggunakan Kabel Console (Layer 1)
Kabel console digunakan untuk konfigurasi inisial (*out-of-band management*) ketika perangkat baru keluar dari kardus dan belum memiliki konfigurasi IP.

### Topologi Fisik
```text
[ Komputer Admin ] === (Kabel Console / USB-to-Serial) === [ Port Console Switch/Router ]
```

### Parameter Serial Communication:
* **Baud Rate (Speed)**: `9600` bps
* **Data Bits**: `8`
* **Parity**: `None`
* **Stop Bits**: `1`
* **Flow Control**: `None`

---

## 2. Tingkatan Mode di Cisco IOS
1. **User EXEC Mode** (`Switch>` / `Router>`): Mode awal hanya untuk monitoring dasar dan ping.
2. **Privileged EXEC Mode** (`Switch#` / `Router#`): Mode eksekusi dengan hak akses penuh, bisa melihat konfigurasi aktif dan menjalankan tes diagnostik.
3. **Global Configuration Mode** (`Switch(config)#`): Mode untuk mengubah pengaturan sistem perangkat.
4. **Specific Configuration Mode** (`Switch(config-if)#`, `Switch(config-line)#`): Mode khusus untuk interface, line, atau protokol routing.

---

## 3. Konfigurasi Dasar Perangkat

```cisco
!-- Masuk ke Privileged Mode
enable

!-- Masuk ke Global Configuration Mode
configure terminal

!-- 1. Memberi Nama Perangkat
hostname SW-ACCESS-01

!-- 2. Mengamankan Privileged EXEC Mode (Enkripsi MD5/SHA256)
enable secret Cisco@123

!-- 3. Mengenkripsi semua password clear-text yang tertulis di config
service password-encryption

!-- 4. Banner Pesan Peringatan Saat Login
banner motd #
============================================================
PERINGATAN: Perangkat ini hanya untuk personel berwenang.
Akses tanpa izin akan diproses sesuai hukum yang berlaku!
============================================================
#

!-- 5. Pengamanan Line Console (Fisik)
line console 0
 password ConsolePass123
 login
 logging synchronous       !-- Mencegah log notifikasi memotong ketikan command
 exec-timeout 5 0          !-- Logout otomatis jika idle 5 menit
 exit
```

---

## 4. Manajemen Konfigurasi (Save, Backup, & Reload)

```cisco
!-- Menyimpan konfigurasi aktif (RAM) ke startup (NVRAM)
copy running-config startup-config
!-- atau versi singkat:
write memory

!-- Melihat konfigurasi yang sedang berjalan di RAM
show running-config

!-- Melihat konfigurasi yang tersimpan di NVRAM
show startup-config

!-- Menghapus konfigurasi kembali ke setelan pabrik
erase startup-config
reload
```

---

## ✅ Tugas Mandiri
1. Buat topologi sederhana di Cisco Packet Tracer dengan 1 PC dan 1 Switch 2960.
2. Hubungkan port RS232 pada PC ke port Console pada Switch menggunakan kabel warna biru laut (*Console Cable*).
3. Buka tab **Desktop** > **Terminal** pada PC, lalu terapkan konfigurasi dasar di atas.
4. Uji coba simpan konfigurasi dan lakukan `reload` untuk memastikan konfigurasi tidak hilang.
