# Modul 10: Default Route (Gateway of Last Resort)

## 1. Pendahuluan
**Default Route** adalah tipe static route khusus yang mencocokkan **seluruh paket tujuan** yang tidak memiliki rute spesifik di tabel routing. Rute ini menggunakan alamat wildcard `0.0.0.0 0.0.0.0` (dikenal sebagai *Quad-Zero*).

### Kapan Default Route Digunakan?
* Pada **Stub Router** (router cabang/kantor cabang yang hanya punya satu-satunya jalur keluar menuju kantor pusat atau ISP).
* Menghubungkan gateway perusahaan ke internet publik.

---

## 2. Topologi Lab
```text
   [ Klien Kantor Cabang ]
              |
          (LAN G0/0)
       [ ROUTER CABANG (R-BRANCH) ]
          (WAN G0/1) 10.10.10.1/30
              |
              | (Satu-satunya jalur keluar)
              |
          (WAN G0/1) 10.10.10.2/30
       [ ROUTER PUSAT / ISP (R-HQ) ]
              |
         ( INTERNET )
```

---

## 3. Langkah Konfigurasi

### A. Konfigurasi Default Route di Router Cabang (R-BRANCH)
Daripada mendefinisikan ribuan rute ke internet satu per satu, buat satu default route yang melempar semua paket tak dikenal ke R-HQ:

```cisco
enable
configure terminal
hostname R-BRANCH

!-- Syntax: ip route 0.0.0.0 0.0.0.0 <next-hop-ip>
ip route 0.0.0.0 0.0.0.0 10.10.10.2
```

### B. Konfigurasi Rute Balik di Router Pusat (R-HQ)
Router pusat harus tahu arah balik menuju network kantor cabang:

```cisco
enable
configure terminal
hostname R-HQ

!-- Rute spesifik balik ke LAN kantor cabang
ip route 192.168.10.0 255.255.255.0 10.10.10.1
```

---

## 4. Verifikasi
```cisco
show ip route
```

*Output yang diharapkan pada R-BRANCH:*
```text
Gateway of last resort is 10.10.10.2 to network 0.0.0.0

S*   0.0.0.0/0 [1/0] via 10.10.10.2
```
*Tanda `S*` menunjukkan bahwa rute adalah Static (`S`) dan merupakan kandidat rute default (`*`).*
