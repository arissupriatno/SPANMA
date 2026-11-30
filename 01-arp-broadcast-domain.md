# Modul 04: ARP & Broadcast Domain

## 1. Konsep Dasar

### A. Collision Domain vs Broadcast Domain
* **Collision Domain**: Area segmen jaringan di mana tabrakan paket (collision) data dapat terjadi jika dua perangkat mentransmisikan data bersamaan.
  * Hub: 1 collision domain untuk seluruh port.
  * Switch: Setiap port adalah 1 collision domain terpisah (*micro-segmentation*).
* **Broadcast Domain**: Batas jangkauan dari sebuah frame broadcast.
  * Switch Layer 2: Secara default, seluruh port switch berada dalam 1 broadcast domain yang sama.
  * Router: Setiap interface router membatasi dan memecah broadcast domain.

---

### B. Address Resolution Protocol (ARP)
Komputer tahu IP address tujuan, tapi switch butuh **MAC Address** untuk mengirimkan frame Ethernet di Layer 2. ARP bertugas memetakan **IP Address (L3) ➔ MAC Address (L2)**.

```text
[PC-A (192.168.1.10)]                                         [PC-B (192.168.1.20)]
         |                                                              |
         +------------------- [ Switch L2 ] ----------------------------+
                                     |
 1. "Siapa pemilik 192.168.1.20?" (ARP Request: Broadcast FF:FF:FF:FF:FF:FF)
 2. Switch menyebarkan ARP Request ke seluruh port.
 3. PC-B menjawab: "Saya! MAC saya: 0060.2F12.3456" (ARP Reply: Unicast)
 4. PC-A menyimpan ke ARP Cache, Switch mencatat ke MAC Address Table.
```

---

## 2. Praktikum & Command Verifikasi

### Melihat Tabel MAC Address pada Switch
```cisco
!-- Melihat semua MAC address yang dipelajari switch
show mac address-table

!-- Menampilkan hanya MAC address dinamis
show mac address-table dynamic

!-- Menghapus tabel MAC address (simulasi reset)
clear mac address-table dynamic
```

### Melihat Tabel ARP pada Router / PC
```cisco
!-- Pada Router / Switch Layer 3:
show ip arp

!-- Menghapus ARP Cache pada Router
clear arp-cache
```

### Pada Command Prompt PC / Laptop (Windows):
```cmd
arp -a          :: Melihat cache ARP
arp -d *        :: Menghapus seluruh cache ARP (butuh run as administrator)
```
