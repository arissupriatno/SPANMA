# Modul 08: EtherChannel (Link Aggregation)

## 1. Pendahuluan
**EtherChannel** (Link Aggregation / Port Channel) adalah teknologi Cisco untuk menggabungkan beberapa link fisik FastEthernet atau GigabitEthernet (hingga 8 link aktif) menjadi satu link logical tunggal.

### Keuntungan:
1. **Meningkatkan Bandwidth**: Menggabungkan 2x link 1 Gbps menghasilkan kapasitas agregat 2 Gbps.
2. **Mencegah Loop & STP Blocking**: Spanning Tree Protocol (STP) melihat bundle port-channel sebagai 1 port tunggal, sehingga tidak ada link yang diblokir (*blocking/discarding*).
3. **Redundansi / High Availability**: Jika satu link kabel fisik putus, lalu lintas otomatis dialihkan ke kabel lainnya tanpa jeda konvergensi STP.

---

## 2. Protokol EtherChannel

| Protokol | Pembuat / Standar | Mode Operasi | Catatan |
| :--- | :--- | :--- | :--- |
| **LACP** (Link Aggregation Control Protocol) | IEEE 802.3ad (Open Standard) | `active` & `passive` | Standar industri (bisa antar Cisco & non-Cisco) |
| **PAgP** (Port Aggregation Protocol) | Cisco Proprietary | `desirable` & `auto` | Hanya kompatibel antar perangkat Cisco |
| **Static / Manual** | Tanpa Protokol | `on` | Tidak ada negosiasi paket kontrol |

*Aturan Kombinasi Pembentukan Link:*
* LACP: `active` + `active` (BISA), `active` + `passive` (BISA), `passive` + `passive` (GAGAL).
* PAgP: `desirable` + `desirable` (BISA), `desirable` + `auto` (BISA), `auto` + `auto` (GAGAL).

---

## 3. Konfigurasi EtherChannel (LACP)

### Topologi
```text
[ Switch-A ] ======================= (Fa0/1 - Fa0/2) ======================= [ Switch-B ]
                      Port-Channel 1 (Trunk Link 802.1Q)
```

### Konfigurasi pada Switch-A:
```cisco
enable
configure terminal
hostname SW-A

!-- 1. Masukkan range port fisik yang ingin digabung ke dalam channel group
interface range FastEthernet0/1 - 2
 channel-group 1 mode active
 no shutdown
exit

!-- 2. Masuk ke interface Port-channel 1 untuk konfigurasi Trunking
interface Port-channel 1
 description TRUNK_ETHERCHANNEL_LACP
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 99
 no shutdown
exit
```

### Konfigurasi pada Switch-B:
```cisco
enable
configure terminal
hostname SW-B

interface range FastEthernet0/1 - 2
 channel-group 1 mode active
 no shutdown
exit

interface Port-channel 1
 description TRUNK_ETHERCHANNEL_LACP
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 99
 no shutdown
exit
```

---

## 4. Verifikasi EtherChannel

```cisco
!-- Melihat rangkuman status port channel
show etherchannel summary
```
*Pastikan flag status:*
* Port-channel: **`SU`** (`S` = Layer 2 switched, `U` = In use)
* Member Ports: **`P`** (`P` = Bundled in port-channel)

```cisco
!-- Memeriksa detail load-balancing & status LACP
show etherchannel port-channel
show lacp neighbor
```
