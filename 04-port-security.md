# Modul 07: Switch Port Security

## 1. Pendahuluan
**Port Security** adalah fitur keamanan Layer 2 pada switch Cisco untuk mengontrol perangkat mana saja yang diizinkan terhubung ke suatu port access berdasarkan **MAC Address**. Jika ada perangkat asing mencolokkan kabel ke port tersebut, switch dapat langsung memblokir atau mematikan port tersebut.

---

## 2. Parameter Utama Port Security
1. **Maximum MAC Address**: Berapa banyak MAC address unik yang boleh lewat (default: 1).
2. **Metode Belajar MAC Address**:
   * **Static**: Ditulis manual oleh admin.
   * **Dynamic**: Dipelajari saat paket lewat (hilang jika switch restart).
   * **Sticky**: Dipelajari secara dinamis dan otomatis disimpan ke dalam `running-config`.
3. **Violation Mode (Tindakan Saat Pelanggaran)**:
   * **Shutdown** (Default): Port langsung mati (*err-disabled*), lampu indikator port mati/merah, dan log SNMP/syslog dikirim.
   * **Restrict**: Frame dari MAC penyusup didrop, counter pelanggaran naik, log dikirim, port tetap hidup untuk MAC yang sah.
   * **Protect**: Frame dari MAC penyusup didrop tanpa notifikasi log, port tetap hidup untuk MAC yang sah.

---

## 3. Langkah Konfigurasi

```cisco
enable
configure terminal

interface FastEthernet0/5
 description PORT_USER_SECURE
 
 !-- Syarat: Port harus secara eksplisit berstatus static access (bukan dynamic trunking)
 switchport mode access
 switchport access vlan 10

 !-- 1. Aktifkan fitur port-security
 switchport port-security

 !-- 2. Tentukan jumlah maksimal MAC address
 switchport port-security maximum 1

 !-- 3. Gunakan sticky MAC address agar MAC PC tersimpan otomatis di konfigurasi
 switchport port-security mac-address sticky

 !-- 4. Tentukan reaksi pelanggaran (shutdown)
 switchport port-security violation shutdown
 no shutdown
exit
```

---

## 4. Verifikasi & Pemulihan (Troubleshooting)

```cisco
!-- Melihat status port security seluruh interface
show port-security

!-- Melihat detail port security pada interface tertentu
show port-security interface FastEthernet0/5

!-- Melihat MAC address yang berhasil dipelajari/sticky
show port-security address
```

### Prosedur Recovery Port yang Terkena Pelanggaran (Err-Disabled):
Jika port berubah status menjadi `err-disabled` akibat dicolok laptop asing:
1. Cabut kabel laptop asing dan colokkan kembali PC resmi yang sah.
2. Jalankan perintah pemulihan:
```cisco
configure terminal
interface FastEthernet0/5
 shutdown
 no shutdown
exit
```
