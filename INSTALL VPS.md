# Tutorial Install Pterodactyl Panel Dari Awal Sampai Akhir

Panduan Ini Menjelaskan Cara Memasang Pterodactyl Panel Dan Wings Di VPS Ubuntu 24.04, Lalu Membuat Server Bot WhatsApp Berbasis Node.js.

## Persyaratan

- VPS Dengan Ubuntu 24.04 Dan Akses Root
- Domain Yang Sudah Aktif Di Cloudflare
- Aplikasi SSH Di HP Atau Komputer
- Email Aktif Untuk Akun Admin Dan Sertifikat SSL

Contoh Yang Dipakai Di Panduan Ini:

- Domain Panel: `panel.domainmu.com`
- IP VPS: `IP_VPS`

Ganti Dengan Data Milikmu Sendiri.

## Langkah 1: Login Dan Update Sistem

1. Login Ke VPS Lewat SSH:

```
ssh root@IP_VPS
```

2. Update Sistem:

```
apt update && apt upgrade -y
```

3. Reboot VPS Supaya Pembaruan Kernel Aktif:

```
reboot
```

4. Tunggu Sekitar 1 Menit, Lalu Login Lagi.

Catatan: Jangan Jalankan `do-release-upgrade`. Pterodactyl Paling Stabil Di Ubuntu 24.04.

## Langkah 2: Arahkan Domain Ke VPS

1. Buka Dashboard Cloudflare, Pilih Domain, Lalu Masuk Ke Menu DNS.
2. Tap Add Record Dan Isi:
   - Type: `A`
   - Name: `panel`
   - IPv4 Address: `IP_VPS`
   - Proxy Status: Matikan (DNS Only, Awan Abu-Abu)
3. Simpan Record.

Penting: Awan Harus Abu-Abu. Kalau Oranye, Pembuatan SSL Let's Encrypt Biasanya Gagal.

## Langkah 3: Install Pterodactyl Panel

1. Jalankan Installer:

```
bash <(curl -s https://pterodactyl-installer.se)
```

2. Pilih Opsi `0` (Install The Panel).
3. Pilih Panel Version `1` (Stable).
4. Isi Pertanyaan Satu Per Satu:
   - Database Name: Tekan Enter
   - Database Username: Tekan Enter
   - Database Password: Tekan Enter Untuk Acak Otomatis
   - Timezone: `Asia/Jakarta`
   - Email: Isi Email Aktif Milikmu
   - Username Admin: Bebas, Misalnya `admin`
   - First Name Dan Last Name: Bebas
   - Password Admin: Buat Password Kuat Dan Catat
   - FQDN: `panel.domainmu.com`
   - Konfigurasi UFW: `y`
   - Konfigurasi Let's Encrypt: `y`
   - Setuju HTTPS Request: `y`
   - Telemetry: `no`
5. Konfirmasi Ringkasan Dengan `y`.
6. Setujui Terms Of Service Let's Encrypt Dengan `Y`.
7. Tunggu 5 Sampai 15 Menit Sampai Muncul Tulisan **Panel Installation Completed**.
8. Buka `https://panel.domainmu.com` Dan Login Dengan Akun Admin.

## Langkah 4: Install Wings

Wings Adalah Daemon Yang Menjalankan Server Di Dalam Docker.

1. Jalankan Installer Lagi:

```
bash <(curl -s https://pterodactyl-installer.se)
```

2. Pilih Opsi `1` (Install Wings).
3. Jawab Pertanyaan:
   - Konfigurasi UFW: `y`
   - Konfigurasi User Database Host: `n`
   - Let's Encrypt Untuk Wings: `n`
   - Proceed With Installation: `y`
4. Tunggu Sampai Muncul Tulisan **Wings Installation Completed**.

## Langkah 5: Buat Location Dan Node

### Buat Location

1. Menu Admin, Pilih **Locations**, Lalu **Create New**.
2. Short Code: `sgp`. Description: `Singapore`.
3. Tap **Create**.

### Buat Node

1. Menu Admin, Pilih **Nodes**, Lalu **Create New**.
2. Isi Data Berikut:
   - Name: `node1`
   - Location: `sgp`
   - FQDN: `panel.domainmu.com`
   - Communicate Over SSL: Use SSL Connection
   - Behind Proxy: Not Behind Proxy
   - Total Memory: `8192` (Sesuaikan Dengan RAM VPS)
   - Memory Over-Allocation: `0`
   - Total Disk Space: `150000` (Sesuaikan Dengan Disk VPS)
   - Disk Over-Allocation: `0`
   - Daemon Port: `8080`
3. Tap **Create Node**.

Catatan: Kolom Memory Dan Disk Sering Tertukar. Kalau Muncul Error "The Disk Must Be At Least 1", Cek Lagi Kolom Total Disk Space.

## Langkah 6: Hubungkan Wings Ke Panel

1. Buka Node, Masuk Ke Tab **Configuration**.
2. Buat File Config Di VPS:

```
nano /etc/pterodactyl/config.yml
```

3. Salin Isi Kotak **Configuration File** Dari Panel, Lalu Tempel Ke Nano.
4. Simpan: Tekan `ctrl` + `o`, Enter, Lalu `ctrl` + `x`.
5. Tes Wings:

```
sudo wings
```

6. Kalau Tidak Ada Error Merah, Hentikan Dengan `ctrl` + `c`, Lalu Jalankan Sebagai Service:

```
systemctl enable --now wings
systemctl status wings
```

7. Cek Ikon Hati Di Halaman Node. Harus Berwarna Hijau.

Alternatif: Gunakan Tombol **Generate Token** Di Tab Configuration, Lalu Jalankan Perintah `wings configure` Yang Muncul Di Terminal VPS.

## Langkah 7: Buat Allocation

1. Buka Node, Masuk Ke Tab **Allocation**.
2. IP Address: `IP_VPS`.
3. Ports: Contoh `3000-3999`.
4. Tap **Submit**.

Catatan Penting:

- Maksimal 1000 Port Per Sekali Submit. Pecah Menjadi Beberapa Range.
- Hindari Port `2022` Dan `8080` Karena Dipakai Wings.

## Langkah 8: Buat Nest Dan Import Egg

1. Menu Admin, Pilih **Nests**, Lalu **Create New**.
2. Name: `Bots`. Description: `Bot WhatsApp`. Tap **Save**.
3. Download File `egg-node-js-generic.json` Dari Repo `parkervcp/eggs` Di GitHub (Folder `generic/nodejs`).
4. Buka Nest **Bots**, Tap **Import Egg**, Pilih File Tadi, Lalu **Import**.

### Menambah Versi Node.js Baru (Opsional)

1. Buka Egg, Masuk Ke Tab **Configuration**.
2. Tambahkan Baris Di Kolom Docker Images:

```
Nodejs 24|ghcr.io/parkervcp/yolks:nodejs_24
Nodejs 22|ghcr.io/parkervcp/yolks:nodejs_22
```

3. Tap **Save**.

Saran: Pilih Versi LTS (22 Atau 24) Supaya Library Seperti Baileys Lebih Stabil.

## Langkah 9: Buat Server Bot WhatsApp

1. Menu Admin, Pilih **Servers**, Lalu **Create New**.
2. Isi Data Berikut:
   - Server Name: `bot-wa`
   - Server Owner: `admin`
   - Node: `node1`
   - Default Allocation: `IP_VPS:3000`
   - Memory: `1024`
   - Disk: `5120`
   - CPU: `0`
   - Swap: `0`
   - Nest: `Bots`
   - Egg: `node.js generic`
   - Docker Image: `Nodejs 20` Atau Lebih Baru
3. Isi Variabel Egg:
   - GIT_ADDRESS: Link Repo GitHub Bot (Kosongkan Kalau Upload Manual)
   - MAIN_FILE: Nama File Utama Bot, Misalnya `index.js`
   - USER_UPLOAD: `1` Kalau Upload Manual, `0` Kalau Pakai Git
4. Tap **Create Server** Dan Tunggu Instalasi Selesai.

## Langkah 10: Perbaiki Startup Command

Egg Bawaan Punya Bug: Pengecekan `"${MAIN_FILE}" == "*.js"` Memakai Tanda Kutip Sehingga Selalu Gagal, Dan Egg Malah Menjalankan `ts-node` Yang Crash Dengan Error `Cannot read properties of undefined (reading 'fileExists')`.

Startup Command Disalin Ke Server Saat Server Dibuat, Jadi Harus Diubah Di Server Yang Sudah Ada.

1. Menu Admin, Pilih **Servers**, Lalu Tap Server **bot-wa**.
2. Buka Tab **Startup**.
3. Ganti **Startup Command Modification** Dengan:

```
if [ -f /home/container/package.json ]; then /usr/local/bin/npm install; fi; /usr/local/bin/npm start
```

4. Tap **Save Modifications**.
5. Kembali Ke Halaman Server, Tekan **Stop**, Lalu **Start**.

Kalau Bot Tidak Punya Script `start` Di `package.json`, Pakai Perintah Ini (Ganti `index.js` Sesuai File Utama):

```
if [ -f /home/container/package.json ]; then /usr/local/bin/npm install; fi; /usr/local/bin/node /home/container/index.js
```

Untuk Memperbaiki Egg Agar Server Baru Tidak Terkena Bug Yang Sama, Ubah Juga Startup Command Di Egg (Tab **Configuration**).

## Troubleshooting

| Masalah | Penyebab | Solusi |
| --- | --- | --- |
| SSL Gagal Dibuat | Awan Cloudflare Oranye | Ubah Ke DNS Only (Abu-Abu) |
| Wings: Configuration File Not Found | File Config Belum Dibuat | Ikuti Langkah 6 |
| Ikon Hati Node Merah | Port Diblokir Atau Wings Mati | Cek `ufw status` Dan `systemctl status wings` |
| Error Disk Must Be At Least 1 | Kolom Node Tertukar | Isi Total Disk Space Dengan Angka Valid |
| Gagal Tambah Allocation | Lebih Dari 1000 Port | Pecah Range Per 1000 Port |
| Error ts-node Saat Start | Bug Startup Command Egg | Ikuti Langkah 10 |

## Tips Keamanan

- Jangan Bagikan Token Node, Isi `config.yml`, Password Root, Atau Password Admin.
- Ganti Password Root VPS Dengan Perintah `passwd`.
- Jangan Bagikan Screenshot Yang Memuat Password.
- Hati-Hati Dengan Tema Atau Script Dari Sumber Tidak Dikenal.
- Jangan Upload Folder Session Atau File `.env` Bot Ke Repo Publik.

## Referensi

- Dokumentasi Resmi Pterodactyl: https://pterodactyl.io
- Installer Komunitas: https://pterodactyl-installer.se
- Repo Egg Komunitas: https://github.com/parkervcp/eggs
