# Market

IP Address: 157.245.54.85
Port: 3003

---

## Daftar Isi

1. Setup DNS di Cloudflare
2. Masuk ke VPS lewat Termius (APK Android)
3. Cek Aplikasi Berjalan
4. Cek dan Siapkan Nginx
5. Buat Konfigurasi Nginx
6. Aktifkan Konfigurasi
7. Pasang SSL dengan Let's Encrypt
8. Verifikasi
9. Troubleshooting
10. Catatan Keamanan

---

## 1. Setup DNS di Cloudflare

1. Buka https://dash.cloudflare.com dan login.
2. Pilih domain yang dipakai, lalu buka menu **DNS** → **Records**.
3. Klik **Add record**, isi:
   - **Type**: `A`
   - **Name**: `market` (subdomain)
   - **IPv4 address**: `157.245.54.85`
   - **Proxy status**: klik ikon awan sampai berwarna **abu-abu** (DNS only)
   - **TTL**: Auto
4. Klik **Save**.

Kenapa proxy harus mati dulu: kalau awan oranye (proxied) aktif, Cloudflare menerima koneksi lebih dulu dan verifikasi SSL dari Let's Encrypt bisa gagal.

Setelah SSL berhasil dan semuanya berjalan, proxy boleh diaktifkan lagi. Lalu buka **SSL/TLS** → **Overview** dan set mode ke **Full (strict)**.

Cek DNS sudah aktif (dari VPS nanti):

```bash
nslookup market.ryuichi.cv
```

Hasilnya harus menampilkan `157.245.54.85`. Jika belum, tunggu beberapa menit lalu coba lagi.

---

## 2. Masuk ke VPS lewat Termius (APK Android)

1. Install **Termius** dari Play Store, lalu buka.
2. Tap **+** atau **New Host**.
3. Isi:
   - **Label**: bebas, misalnya `Market VPS`
   - **Address**: `157.245.54.85`
   - **Port**: `22`
   - **Username**: `root` (atau user yang kamu buat)
   - **Password**: password VPS, atau pilih SSH Key jika pakai key
4. Tap **Save**, lalu tap nama host untuk connect.
5. Kalau pertama kali connect, terima fingerprint dengan **Continue** atau **Trust**.
6. Kalau berhasil, muncul prompt seperti `root@nama-server:~#`.

Tips di Termius:

- Untuk menempel perintah panjang, gunakan fitur paste (tahan layar lalu pilih **Paste**). Jangan diketik manual.
- Tombol `Ctrl` ada di toolbar keyboard Termius. Tekan dulu, lalu huruf yang diinginkan.

---

## 3. Cek Aplikasi Berjalan

Di panel Pterodactyl, buka server Market dan pastikan statusnya **running**. Console harus menampilkan:

```
Ryuichi Market Berjalan Di Port 3003
```

Dari Termius, tes aplikasi:

```bash
curl -I http://157.245.54.85:3003
```

Hasil yang benar: `HTTP/1.1 200 OK`.

> `ss -tlnp | grep 3003` mungkin tidak menampilkan apa-apa, karena port dikelola Docker. Itu normal. Yang penting `curl` berhasil.

Jangan lanjut sebelum `curl` berhasil.

---

## 4. Cek dan Siapkan Nginx

```bash
nginx -v
```

Kalau belum terpasang:

```bash
sudo apt update
sudo apt install nginx -y
```

Cek config yang sudah ada:

```bash
ls /etc/nginx/sites-available/
ls /etc/nginx/sites-enabled/
```

---

## 5. Buat Konfigurasi Nginx

```bash
sudo nano /etc/nginx/sites-available/market.ryuichi.cv
```

Tempel isi berikut. `proxy_pass` harus memakai IP `157.245.54.85` dan port `3003`:

```nginx
server {
    listen 80;
    server_name market.ryuichi.cv;

    location / {
        proxy_pass http://157.245.54.85:3003;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Simpan di nano:

1. Tekan `Ctrl+O`, lalu `Enter`.
2. Tekan `Ctrl+X` untuk keluar.

Jangan pakai `127.0.0.1:3003` di `proxy_pass`. Docker mem-bind port ke IP publik, sehingga loopback tidak bisa diakses.

---

## 6. Aktifkan Konfigurasi

```bash
sudo ln -sf /etc/nginx/sites-available/market.ryuichi.cv /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Hasil `nginx -t` yang benar:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Cek config aktif dan pastikan tidak ada `default_server` yang bentrok:

```bash
sudo ls -l /etc/nginx/sites-enabled/
sudo grep -R "listen\|server_name\|default_server" /etc/nginx/sites-enabled/
```

Tes HTTP sebelum SSL:

```bash
curl -I -H "Host: market.ryuichi.cv" http://127.0.0.1/
```

Hasil yang benar: `HTTP/1.1 200 OK`. Kalau masih 404:

```bash
sudo tail -n 20 /var/log/nginx/error.log
```

---

## 7. Pasang SSL dengan Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d market.ryuichi.cv
```

Jawab pertanyaan:

- **Email**: isi email untuk notifikasi perpanjangan.
- **Terms of Service**: ketik `Y`, lalu Enter.
- **Share email** (opsional): ketik `N`, lalu Enter.
- **Redirect**: pilih opsi redirect HTTP ke HTTPS.

Kalau berhasil: `Successfully deployed certificate` dan `Congratulations`.

Setelah itu, kembali ke Cloudflare dan nyalakan proxy (awan oranye) untuk record `market`, lalu set SSL/TLS ke **Full (strict)**.

---

## 8. Verifikasi

```bash
sudo nginx -t
curl -I https://market.ryuichi.cv
```

Hasil yang benar: `HTTP/1.1 200 OK` atau `HTTP/2 200`.

Cek perpanjangan otomatis:

```bash
sudo certbot renew --dry-run
```

---

## 9. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `curl 127.0.0.1:3003` gagal connect | Port di-bind ke IP publik | Pakai `157.245.54.85:3003` |
| `ss -tlnp \| grep 3003` kosong | Port dikelola Docker | Normal, cek dengan `curl` |
| Certbot error `404` | Config belum aktif atau `proxy_pass` salah | Cek symlink dan `nginx -t` |
| Certbot error karena Cloudflare | Proxy masih aktif | Matikan proxy sementara |
| Termius tidak bisa connect | IP, port, atau password salah | Cek Address `157.245.54.85`, Port `22` |
| Server Market mati | Aplikasi tidak berjalan | Start dari panel Pterodactyl |

Perintah log berguna:

```bash
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/letsencrypt/letsencrypt.log
```

---

## 10. Catatan Keamanan

- Gunakan HTTPS untuk akses publik, bukan `http://157.245.54.85:3003`.
- Tutup port `3003` dari akses publik dan biarkan hanya Nginx yang mengaksesnya. Cek dengan `sudo ufw status`.
- Jangan membagikan password atau SSH key VPS.
