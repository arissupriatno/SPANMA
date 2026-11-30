# Modul 02: Remote Perangkat via SSH & Telnet

## 1. Pendahuluan
Setelah konfigurasi awal selesai via console, perangkat jaringan biasanya ditempatkan di ruang server / data center. Untuk mengelolanya dari jarak jauh (*in-band management*), administrator menggunakan protokol **Telnet** atau **SSH**.

* **Telnet (Port 23)**: *Insecure* (data, username, dan password dikirim dalam bentuk teks polos / cleartext). Hanya untuk lab atau perangkat legacy.
* **SSH (Port 22)**: *Secure* (semua lalu lintas dienkripsi menggunakan algoritma kriptografi). Standar industri.

---

## 2. Topologi Lab
```text
[ PC Administrator ] (192.168.1.10/24)
         |
         | (Fa0/1)
[ Switch Catalyst 2960 ] (SVI VLAN 1: 192.168.1.2/24)
```

---

## 3. Langkah Konfigurasi

### A. IP Management Switch (SVI Interface VLAN 1)
Switch Layer 2 membutuhkan IP address virtual agar dapat dihubungi dari jaringan:

```cisco
enable
configure terminal

interface vlan 1
 description IP_MANAGEMENT_SWITCH
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit

!-- Tambahkan default gateway jika diakses dari beda subnet
ip default-gateway 192.168.1.1
```

---

### B. Membuat Akun Administrator Lokal
```cisco
username admin privilege 15 secret SuperAdmin2026!
```

---

### C. Opsi 1: Konfigurasi Telnet (Laboratorium Dasar)
```cisco
line vty 0 4
 login local
 transport input telnet
 exit
```

---

### D. Opsi 2: Konfigurasi SSH v2 (Standar Produksi)
Syarat wajib untuk mengaktifkan SSH pada Cisco IOS:
1. Nama Hostname tidak boleh default (`Switch`).
2. Domain name harus sudah terkonfigurasi.
3. Pasangan kunci enkripsi RSA harus dibuat.

```cisco
hostname SW-CORE-01
ip domain-name lab.cisco.local

!-- Generate RSA Key (Rekomendasi minimal 2048 bit)
crypto key generate rsa modulus 2048

!-- Aktifkan SSH Versi 2 & Parameter Keamanan
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 2

!-- Konfigurasi Line VTY untuk SSH Saja
line vty 0 4
 login local
 transport input ssh      !-- Hanya menerima koneksi SSH, Telnet otomatis ditolak
 logging synchronous
 exec-timeout 10 0
 exit
```

---

## 4. Verifikasi dan Pengujian

```cisco
!-- Memeriksa status SSH di switch
show ip ssh

!-- Memeriksa sesi koneksi yang sedang aktif
show ssh
show users
```

### Pengujian dari Komputer Klien (PC):
* **Tes Telnet**:
  ```bash
  telnet 192.168.1.2
  ```
* **Tes SSH**:
  ```bash
  ssh -l admin 192.168.1.2
  ```
