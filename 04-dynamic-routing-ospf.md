# Modul 12: Dynamic Routing (OSPF Single Area)

## 1. Pendahuluan
**OSPF (Open Shortest Path First)** adalah protokol dynamic routing tipe **Link-State** berbasis standar terbuka (RFC 2328). Karakteristik OSPF:
* Menggunakan algoritma **Dijkstra SPF (Shortest Path First)**.
* Metric dihitung berdasarkan **Cost** (Cost = 10^8 / Bandwidth dalam bps).
* Nilai Administrative Distance (AD) default adalah **110**.
* Mendukung hierarchical design dengan konsep **Area**. Area 0 (`0.0.0.0`) disebut sebagai **Backbone Area**.

---

## 2. Topologi Lab
```text
[ LAN 1: 192.168.10.0/24 ]                                      [ LAN 2: 192.168.20.0/24 ]
           |                                                                |
       (G0/0) .1                                                        (G0/0) .1
      [ ROUTER R1 ] === (WAN: 10.10.10.0/30) Gig0/1 === (WAN) ======= [ ROUTER R2 ]
     (Router-ID: 1.1.1.1)                                             (Router-ID: 2.2.2.2)
                              AREA 0 (BACKBONE)
```

---

## 3. Perhitungan Wildcard Mask
OSPF menggunakan **Wildcard Mask** (kebalikan dari Subnet Mask):
* Subnet `/24` (`255.255.255.0`): `255.255.255.255` - `255.255.255.0` = `0.0.0.255`
* Subnet `/30` (`255.255.255.252`): `255.255.255.255` - `255.255.255.252` = `0.0.0.3`

---

## 4. Langkah Konfigurasi

### A. Konfigurasi OSPF pada Router R1
```cisco
enable
configure terminal
hostname R1

!-- 1. Mengaktifkan proses routing OSPF dengan Process ID 1
router ospf 1
 
 !-- 2. Menentukan Router-ID (Identitas unik router dalam domain OSPF)
 router-id 1.1.1.1

 !-- 3. Mendaftarkan network yang berpartisipasi dalam OSPF Area 0
 network 10.10.10.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0

 !-- 4. Passive Interface: Mencegah pengiriman paket Hello OSPF ke port LAN pengguna
 passive-interface GigabitEthernet0/0
exit
```

### B. Konfigurasi OSPF pada Router R2
```cisco
enable
configure terminal
hostname R2

router ospf 1
 router-id 2.2.2.2
 network 10.10.10.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0
exit
```

---

## 5. Verifikasi dan Troubleshooting OSPF

```cisco
!-- Memeriksa hubungan tetangga (Neighbor Adjacency)
show ip ospf neighbor
```
*Output yang benar harus menunjukkan state **FULL/DR**, **FULL/BDR**, atau **FULL/DROTHER**.*

```cisco
!-- Melihat tabel routing (Rute OSPF ditandai dengan kode huruf 'O')
show ip route ospf
```
*Contoh output pada R1:*
```text
O    192.168.20.0/24 [110/2] via 10.10.10.2, 00:04:12, GigabitEthernet0/1
```
*(Menunjukkan AD 110 dan metric/cost 2).*

```cisco
!-- Memeriksa konfigurasi protokol routing yang aktif
show ip protocols

!-- Memeriksa detail interface yang menjalankan OSPF
show ip ospf interface brief
```
