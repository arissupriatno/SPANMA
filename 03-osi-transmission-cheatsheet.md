# Modul 03: Cheatsheet OSI Layer, Media Transmisi & Jenis Pengiriman

## 1. Referensi Model 7 Layer OSI

| No | Layer OSI | PDU | Fungsi Utama | Protokol / Standar | Troubleshooting di CLI |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **7** | **Application** | Data | Antarmuka aplikasi dengan jaringan | HTTP, HTTPS, DNS, DHCP, Telnet, SSH | `debug domain`, `show ip http` |
| **6** | **Presentation** | Data | Enkripsi, kompresi, format data | SSL/TLS, JPEG, ASCII, MPEG | - |
| **5** | **Session** | Data | Membuka, menjaga, dan menutup dialog sesi | NetBIOS, RPC, Sockets | - |
| **4** | **Transport** | Segment | End-to-end delivery, port number, flow control | TCP (Reliable), UDP (Fast) | `show tcp brief`, `show ip sockets` |
| **3** | **Network** | Packet | Logical addressing (IP) & penentuan rute (Routing) | IPv4, IPv6, ICMP, OSPF, EIGRP | `show ip route`, `ping`, `traceroute` |
| **2** | **Data Link** | Frame | Physical addressing (MAC), framing, switching | Ethernet, 802.1Q, ARP, HDLC, PPP | `show mac address-table`, `show interfaces` |
| **1** | **Physical** | Bits | Transmisi sinyal listrik/cahaya/radio melalui media | Kabel UTP, Fiber Optic, Hub, Transceiver | `show interfaces status` |

---

## 2. Media Transmisi Jaringan

### A. Tembaga (Copper / Twisted Pair)
* **UTP (Unshielded Twisted Pair)**: Paling populer untuk LAN kantor/kampus (Cat 5e, Cat 6, Cat 6a).
* **Standar Pinout RJ-45**:
  * **T568A**: Putih Hijau, Hijau, Putih Oranye, Biru, Putih Biru, Oranye, Putih Cokelat, Cokelat.
  * **T568B**: Putih Oranye, Oranye, Putih Hijau, Biru, Putih Biru, Hijau, Putih Cokelat, Cokelat.
* **Jenis Susunan Kabel**:
  * **Straight-Through**: Menghubungkan perangkat berbeda jenis (PC ke Switch, Switch ke Router).
  * **Crossover**: Menghubungkan perangkat sejenis (PC ke PC, Switch ke Switch, Router ke Router).
  * *Catatan*: Perangkat modern sudah mendukung fitur **Auto-MDIX** (otomatis mendeteksi tipe kabel).

### B. Serat Optik (Fiber Optic)
* **Single-Mode Fiber (SMF)**: Inti kecil (9 micron), laser kuning, jarak jauh (puluhan kilometer).
* **Multi-Mode Fiber (MMF)**: Inti lebih besar (50/62.5 micron), LED/VCSEL jingga/aqua, jarak pendek (data center / antar gedung < 500m).

---

## 3. Metode & Jenis Pengiriman Data dalam Network

```text
1. UNICAST (Satu ke Satu):
   [Host A] -----------------------------------------> [Host B]

2. BROADCAST (Satu ke Semua):
   [Host A] -----------------------------------------> [Semua Host dalam 1 Broadcast Domain]
   Contoh: ARP Request (FF:FF:FF:FF:FF:FF) / DHCP Discover (255.255.255.255)

3. MULTICAST (Satu ke Grup Tertentu):
   [Host A] -----------------------------------------> [Hanya Host yang Join Group Multicast]
   Contoh: Routing OSPF (224.0.0.5 & 224.0.0.6)
```

---

## 4. Diagnosa Status Interface di Cisco IOS

Jalankan perintah: `show interfaces <interface-id>` atau `show ip interface brief`

```text
Status                                     Kemungkinan Masalah (Troubleshoot)
----------------------------------------   --------------------------------------------------------------
FastEthernet0/1 is up, line protocol is up   NORMAL: Layer 1 (kabel) & Layer 2 (framing/clocking) sehat.
FastEthernet0/1 is down, protocol is down   L1 PROBLEM: Kabel lepas, putus, atau perangkat lawan mati.
FastEthernet0/1 is up, protocol is down     L2 PROBLEM: Duplex mismatch, encapsulation salah, atau keepalive failure.
FastEthernet0/1 is administratively down   ADMIN DISABLED: Port sengaja dimatikan. Perlu command 'no shutdown'.
```
