# Panduan Konfigurasi Reverse Proxy Nginx

Dokumentasi Lengkap Untuk Menghubungkan Domain Ke Aplikasi Yang Berjalan Di Port Tertentu Menggunakan Nginx Sebagai Reverse Proxy.

---

## Prasyarat

- Akses Root Atau Sudo Ke Server
- Nginx Sudah Terpasang Dan Berjalan
- Aplikasi Target Sudah Berjalan Di Port 2000 (Contoh: Express / Node.js)
- Domain Sudah Diarahkan Ke IP Server Melalui Cloudflare

---

## Langkah 1: Buat File Konfigurasi Baru

Buat File Konfigurasi Di Direktori sites-available.

sudo nano /etc/nginx/sites-available/cloud

Tempel Konfigurasi Berikut Di Dalamnya:

server {
    listen 80;
    server_name cloud.ryuichi.my.id;
    client_max_body_size 25m;

    location / {
        proxy_pass http://IP_ADDRESS:2000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

Sesuaikan IP_ADDRESS Dengan IP Server Anda Dan server_name Dengan Domain Yang Diinginkan.

Simpan File Dengan Menekan Ctrl+O, Lalu Enter, Dan Keluar Dengan Ctrl+X.

---

## Langkah 2: Aktifkan Konfigurasi Dan Reload Nginx

Buat Symlink Ke Direktori sites-enabled Agar Konfigurasi Aktif.

sudo ln -s /etc/nginx/sites-available/cloud /etc/nginx/sites-enabled/

Uji Konfigurasi Nginx Untuk Memastikan Tidak Ada Kesalahan Sintaks, Lalu Reload Layanan.

sudo nginx -t && sudo systemctl reload nginx

---

## Langkah 3: Verifikasi Konfigurasi

Tes Apakah Nginx Sudah Meneruskan Permintaan Ke Port 2000 Dengan Perintah Berikut.

curl -I -H "Host: domain.com" http://127.0.0.1

Jika Output Menunjukkan HTTP/1.1 200 OK Atau 301/302 Dari Panel, Berarti Nginx Sudah Berhasil Meneruskan Permintaan Ke Port 2000.

---

## Langkah 4: Konfigurasi Cloudflare

Pastikan Pengaturan Berikut Sudah Diterapkan Di Dashboard Cloudflare.

- Record A Untuk Domain Diarahkan Ke 209.97.174.168
- Status Proxy Diaktifkan (Awan Oranye / Proxied)
- Mode SSL Diatur Ke Flexible

Setelah Semua Pengaturan Selesai, Buka Domain Melalui Browser:

https://domain.com

---

## Catatan Penting

- Gunakan Mode SSL Flexible Hanya Jika Aplikasi Backend Berjalan Di HTTP. Untuk Produksi, Disarankan Menggunakan Full Atau Full (Strict) Dengan Sertifikat SSL Di Server.
- Jangan Lupa Menyesuaikan server_name Dan IP_ADDRESS Sesuai Kebutuhan.
- Jika Terjadi Error 502 Bad Gateway, Periksa Apakah Aplikasi Target Sudah Berjalan Di Port Yang Benar.
- Untuk Melihat Log Error Nginx, Gunakan Perintah Berikut.

sudo tail -f /var/log/nginx/error.log