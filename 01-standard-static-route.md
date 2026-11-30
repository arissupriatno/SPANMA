# Modul 09: Standard Static Route

## 1. Pendahuluan
**Static Routing** adalah metode pengisian tabel routing secara manual oleh network administrator. Karakteristik static route:
* Sangat aman (tidak ada paket update routing yang disiarkan di jaringan).
* Menghemat pemakaian CPU dan memori router.
* Cocok untuk jaringan skala kecil atau topologi hub-and-spoke.
* Nilai default **Administrative Distance (AD)** adalah `1`.

---

## 2. Topologi Lab
```text
   [ LAN 1: 192.168.10.0/24 ]
                |
             (G0/0) .1
          [ ROUTER R1 ]
             (G0/1) .1: 10.10.10.0/30
                |
                | (Point-to-Point WAN)
                |
             (G0/1) .2: 10.10.10.0/30
          [ ROUTER R2 ]
             (G0/0) .1
                |
   [ LAN 2: 192.168.20.0/24 ]
```

---

## 3. Langkah Konfigurasi

### A. Konfigurasi IP Interface di R1 & R2
```cisco
!-- Pada Router R1:
enable
configure terminal
hostname R1

interface GigabitEthernet0/0
 description LAN_R1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface GigabitEthernet0/1
 description WAN_LINK_TO_R2
 ip address 10.10.10.1 255.255.255.252
 no shutdown
exit
```

```cisco
!-- Pada Router R2:
enable
configure terminal
hostname R2

interface GigabitEthernet0/0
 description LAN_R2
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

interface GigabitEthernet0/1
 description WAN_LINK_TO_R1
 ip address 10.10.10.2 255.255.255.252
 no shutdown
exit
```

---

### B. Konfigurasi Static Route
Sintaks dasar:
```text
ip route <network-tujuan> <subnet-mask> <next-hop-ip atau exit-interface>
```

```cisco
!-- Di Router R1: Tambahkan rute menuju LAN 2 (192.168.20.0/24) via R2
configure terminal
ip route 192.168.20.0 255.255.255.0 10.10.10.2
```

```cisco
!-- Di Router R2: Tambahkan rute balik menuju LAN 1 (192.168.10.0/24) via R1
configure terminal
ip route 192.168.10.0 255.255.255.0 10.10.10.1
```

> **Penting**: Routing bekerja dua arah (two-way). Mengkonfigurasi rute pergi saja tidak cukup, router penerima harus memiliki rute kembali ke asal!

---

## 4. Verifikasi dan Pengujian

```cisco
!-- Melihat tabel routing di R1
show ip route

!-- Filter hanya rute static
show ip route static
```
*Rute static ditandai dengan kode huruf `S`:*
```text
S    192.168.20.0/24 [1/0] via 10.10.10.2
```

### Uji Konektivitas:
Dari PC di LAN 1 (`192.168.10.10`), lakukan test ping ke PC di LAN 2 (`192.168.20.10`):
```cmd
ping 192.168.20.10
tracert 192.168.20.10
```
