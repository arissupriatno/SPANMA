# Modul 05: VLAN, Trunking & Access Port

## 1. Konsep VLAN & Trunking
* **VLAN (Virtual Local Area Network)**: Membagi satu switch fisik menjadi beberapa jaringan logis yang terisolasi (memecah 1 broadcast domain besar menjadi beberapa broadcast domain kecil).
* **Access Port**: Port switch yang mengalirkan traffic untuk **satu VLAN saja** (biasanya port yang terhubung langsung ke PC, printer, atau server).
* **Trunk Port**: Port switch yang dirancang untuk membawa traffic **banyak VLAN sekaligus** melintasi link antar-switch atau switch-ke-router dengan menambahkan tag identitas VLAN (**IEEE 802.1Q / Dot1Q tag**).

---

## 2. Topologi Lab
```text
           [VLAN 10: SALES]             [VLAN 20: IT]
               (Fa0/1)                     (Fa0/2)
                  \                           /
                   +--- [ Switch-01 ] -------+
                              |
                           (Fa0/24)  TRUNK LINK (802.1Q)
                              |
                   +--- [ Switch-02 ] -------+
                  /                           \
               (Fa0/1)                     (Fa0/2)
           [VLAN 10: SALES]             [VLAN 20: IT]
```

---

## 3. Langkah Konfigurasi

### A. Konfigurasi Switch-01
```cisco
enable
configure terminal
hostname SW-01

!-- 1. Pembuatan Database VLAN
vlan 10
 name SALES
vlan 20
 name IT
vlan 99
 name NATIVE_MANAGEMENT
exit

!-- 2. Konfigurasi Access Port
interface FastEthernet0/1
 description KONEKSI_PC_SALES
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

interface FastEthernet0/2
 description KONEKSI_PC_IT
 switchport mode access
 switchport access vlan 20
 no shutdown
exit

!-- 3. Konfigurasi Trunk Port
interface FastEthernet0/24
 description TRUNK_LINK_KE_SW02
 !-- Pada Switch Catalyst L3 (3560/3650), tentukan enkapsulasi terlebih dahulu:
 !-- switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 99
 no shutdown
exit
```

### B. Konfigurasi Switch-02
```cisco
enable
configure terminal
hostname SW-02

vlan 10
 name SALES
vlan 20
 name IT
vlan 99
 name NATIVE_MANAGEMENT
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 no shutdown
exit

interface FastEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 99
 no shutdown
exit
```

---

## 4. Verifikasi dan Pengujian
```cisco
!-- Melihat daftar VLAN dan port yang dialokasikan
show vlan brief

!-- Melihat detail status interface trunk
show interfaces trunk

!-- Melihat konfigurasi port access tertentu
show interfaces FastEthernet0/1 switchport
```

### Skenario Uji:
1. PC di VLAN 10 pada SW-01 **harus bisa ping** ke PC di VLAN 10 pada SW-02.
2. PC di VLAN 10 **TIDAK BISA ping** ke PC di VLAN 20 (karena beda broadcast domain dan belum ada routing).
