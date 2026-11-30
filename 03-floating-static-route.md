# Modul 11: Floating Static Route (Redundansi Link)

## 1. Pendahuluan
**Floating Static Route** adalah static route cadangan yang memiliki nilai **Administrative Distance (AD)** lebih besar dari rute utama atau rute dinamis.

Karena router Cisco selalu memilih rute dengan nilai AD terkecil untuk dimasukkan ke tabel routing, rute cadangan ini akan **"melayang" (tersembunyi/tidak aktif)** selama jalur utama normal. Namun begitu jalur utama mati (*link down*), rute floating secara otomatis muncul di tabel routing untuk menjaga konektivitas (*failover*).

### Tabel Nilai Default Administrative Distance (AD):
* Connected: `0`
* Static Route: `1`
* EIGRP (Internal): `90`
* OSPF: `110`
* RIP: `120`

---

## 2. Topologi Lab
```text
                               +--- [ Link Utama: Fiber 1 Gbps (10.10.10.0/30) ] ---+
                               |    Next-Hop R2: 10.10.10.2 (AD = 1)                |
   [ LAN 1: 192.168.10.0/24 ] [R1]                                                 [R2] [ LAN 2: 192.168.20.0/24 ]
                               |                                                    |
                               +--- [ Link Backup: Radio 50 Mbps (10.20.20.0/30) ] -+
                                    Next-Hop R2: 10.20.20.2 (AD = 10)
```

---

## 3. Langkah Konfigurasi

### A. Konfigurasi pada Router R1
```cisco
enable
configure terminal
hostname R1

!-- 1. Rute Utama via Fiber Optic (AD default = 1)
ip route 192.168.20.0 255.255.255.0 10.10.10.2

!-- 2. Rute Floating Backup via Radio Link (Diberikan AD = 10)
ip route 192.168.20.0 255.255.255.0 10.20.20.2 10
```

### B. Konfigurasi pada Router R2 (Rute Balik)
```cisco
enable
configure terminal
hostname R2

!-- Rute Utama ke LAN 1 (AD = 1)
ip route 192.168.10.0 255.255.255.0 10.10.10.1

!-- Rute Floating Backup ke LAN 1 (AD = 10)
ip route 192.168.10.0 255.255.255.0 10.20.20.1 10
```

---

## 4. Pengujian Failover (Simulasi Putus Link)

### Kondisi Normal:
Jalankan `show ip route` di R1.
```text
S    192.168.20.0/24 [1/0] via 10.10.10.2
```
*(Hanya jalur utama via `10.10.10.2` yang muncul di tabel routing).*

### Simulasi Jalur Utama Putus:
```cisco
configure terminal
interface GigabitEthernet0/1       !-- Matikan link utama
 shutdown
exit
```

Jalankan kembali `show ip route`:
```text
S    192.168.20.0/24 [10/0] via 10.20.20.2
```
*Perhatikan: Rute via `10.20.20.2` dengan `[10/0]` otomatis aktif mengambil alih lalu lintas.*

### Simulasi Jalur Utama Pulih:
```cisco
configure terminal
interface GigabitEthernet0/1
 no shutdown
exit
```
*Tabel routing secara instan beralih kembali ke jalur utama (`10.10.10.2`).*
