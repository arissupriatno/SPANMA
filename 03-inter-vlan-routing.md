# Modul 06: Inter-VLAN Routing

## 1. Pendahuluan
Secara default, host di VLAN yang berbeda (misal VLAN 10 dan VLAN 20) **tidak bisa saling berkomunikasi** karena berada di broadcast domain yang berbeda. Untuk menghubungkannya, diperlukan perangkat Layer 3 (Router atau Switch Layer 3).

Ada dua metode utama:
1. **Router-on-a-Stick (RoAS)**: Menggunakan 1 physical link router yang dipecah menjadi sub-interfaces virtual.
2. **Switch Virtual Interface (SVI)**: Menggunakan fitur routing langsung pada Multilayer Switch (L3 Switch).

---

## 2. Metode 1: Router-on-a-Stick (RoAS)

### Topologi
```text
           [ Router R1 ]
                 | (Gig0/0) Trunk 802.1Q
                 |
           [ Switch SW1 ] (Fa0/24 Trunk)
             /        \
       (Fa0/1)        (Fa0/2)
    [PC1: VLAN 10]  [PC2: VLAN 20]
```

### A. Konfigurasi Switch (SW1)
```cisco
configure terminal
vlan 10
 name HRD
vlan 20
 name KEUANGAN
exit

interface Fa0/1
 switchport mode access
 switchport access vlan 10
exit

interface Fa0/2
 switchport mode access
 switchport access vlan 20
exit

interface Fa0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit
```

### B. Konfigurasi Router (R1)
```cisco
configure terminal
hostname R1

!-- Aktifkan interface fisik utama TANPA diberi IP address
interface GigabitEthernet0/0
 no ip address
 no shutdown
exit

!-- Sub-Interface untuk Gateway VLAN 10
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 description GATEWAY_VLAN_10
exit

!-- Sub-Interface untuk Gateway VLAN 20
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 description GATEWAY_VLAN_20
exit
```

---

## 3. Metode 2: Multilayer Switch (SVI Layer 3 Switch)

### Topologi
```text
        [ MLS-3560 (Switch Layer 3) ]
             /                    \
         (Fa0/1)                (Fa0/2)
   [PC1: VLAN 10]             [PC2: VLAN 20]
```

### Konfigurasi MLS-3560:
```cisco
configure terminal
hostname MLS-01

!-- 1. Wajib mengaktifkan engine IP Routing pada switch
ip routing

!-- 2. Daftarkan VLAN
vlan 10
 name HRD
vlan 20
 name KEUANGAN
exit

!-- 3. Buat Switch Virtual Interface (SVI) sebagai Default Gateway
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

!-- 4. Masukkan port ke masing-masing VLAN
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit
```

---

## 4. Pengaturan End-Device (PC)
* **PC1**:
  * IP: `192.168.10.10` / Netmask: `255.255.255.0`
  * Default Gateway: `192.168.10.1`
* **PC2**:
  * IP: `192.168.20.10` / Netmask: `255.255.255.0`
  * Default Gateway: `192.168.20.1`

### Verifikasi:
```cisco
show ip route            !-- Di Router atau Switch L3 (Harus muncul status C/Connected untuk kedua subnet)
show ip interface brief
```
Lakukan test ping dari PC1 (`192.168.10.10`) ke PC2 (`192.168.20.10`). Paket awal mungkin ada 1x *Request Timed Out* karena proses ARP, kemudian *Reply*.
