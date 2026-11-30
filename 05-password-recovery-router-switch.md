# Modul 05: Prosedur Password Recovery (Router & Switch)

## 1. Pendahuluan
Dalam operasional jaringan nyata, sering terjadi situasi di mana password perangkat lupa atau admin lama keluar tanpa serah terima kredensial. 

Kunci utama dalam **Password Recovery** adalah: **Mereset password tanpa menghapus konfigurasi yang sudah berjalan (tanpa kehilangan `startup-config`)**.

Prosedur ini dilakukan via **Koneksi Fisik Console (Layer 1 Out-of-band)**.

---

## 2. Password Recovery pada Cisco Router

Prinsip kerja: Mengubah nilai **Configuration Register** dari `0x2102` (normal boot: baca startup-config) menjadi `0x2142` (bypass/abaikan startup-config saat boot).

```text
[ Power Cycle Router ] 
       │
[ Tekan Ctrl+Break / Pause Break dalam 60 detik pertama boot ] 
       │
[ Masuk ke Mode ROMMON (rommon 1 >) ]
```

### Langkah Konfigurasi:

#### Langkah 1: Masuk ke ROMMON & Bypass NVRAM
1. Matikan router, nyalakan kembali.
2. Di terminal emulator (PuTTY), tekan tombol **`Ctrl + Break`** (atau `Ctrl + C` / Menu `Send Break` pada software terminal) berulang kali sampai muncul prompt:
   ```text
   rommon 1 >
   ```
3. Ubah configuration register untuk mengabaikan isi NVRAM:
   ```text
   rommon 1 > confreg 0x2142
   rommon 2 > reset
   ```
4. Router akan reboot dan masuk tanpa meminta password (seperti setelan pabrik). Jika ditanya *“Would you like to enter the initial configuration dialog? [yes/no]”*, jawab **`no`**.

#### Langkah 2: Muat Konfigurasi Lama & Ganti Password
```cisco
Router> enable

!-- PENTING: Salin startup-config lama ke running-config agar konfigurasi tidak hilang!
Router# copy startup-config running-config

!-- Masuk ke konfigurasi dan ganti password baru
Router# configure terminal
Router(config)# enable secret PasswordBaru123
Router(config)# username admin privilege 15 secret PasswordAdmin123

!-- KEMBALIKAN CONFIG-REGISTER KE NORMAL (0x2102) agar pada boot berikutnya config lama dibaca
Router(config)# config-register 0x2102
Router(config)# end

!-- Simpan perubahan ke NVRAM
Router# copy running-config startup-config

!-- Restart router untuk memastikan kembali ke mode normal
Router# reload
```

---

## 3. Password Recovery pada Cisco Catalyst Switch

Pada switch Cisco (seperti Catalyst 2960), konfigurasi disimpan di file bernama `config.text` di dalam memory Flash.

Prinsip kerja: Menginterupsi boot switch dengan menahan tombol fisik **Mode Button**, lalu me-rename file `config.text` agar tidak dimuat saat startup.

### Langkah Konfigurasi:

#### Langkah 1: Interupsi Booting Switch
1. Cabut kabel power switch.
2. Tahan tombol **MODE** di bagian depan panel switch, lalu colokkan kembali kabel power.
3. Tahan tombol **MODE** sampai lampu LED *SYST* berkedip hijau stabil (sekitar 10-15 detik), lalu lepaskan.
4. Terminal akan menampilkan prompt darurat:
   ```text
   switch:
   ```

#### Langkah 2: Inisialisasi Flash & Rename Config
```text
switch: flash_init
switch: dir flash:
switch: copy flash:config.text flash:config.old
switch: boot
```

#### Langkah 3: Kembalikan File Config & Ubah Password
Setelah switch boot selesai:
```cisco
switch> enable

!-- Kembalikan nama file asli di flash
switch# rename flash:config.old flash:config.text

!-- Muat konfigurasi lama ke running-config
switch# copy flash:config.text running-config

!-- Masuk ke mode konfigurasi dan ganti password
switch# configure terminal
switch(config)# enable secret PasswordBaru123
switch(config)# username admin privilege 15 secret PasswordAdmin123
switch(config)# end

!-- Simpan konfigurasi baru ke startup-config
switch# write memory
!-- atau
switch# copy running-config startup-config

switch# reload
```

---

## 4. Checklist Ringkas Ujian / Lapangan

* **Router**:
  * ROMMON command: `confreg 0x2142` -> `reset`
  * Wajib kembalikan: `config-register 0x2102`
* **Switch**:
  * Tahan tombol **MODE** saat tancap kabel power
  * `flash_init` -> rename file `config.text` -> `boot`
  * Muat ulang file ke running-config sebelum simpan!
