# Portal Biro Keuangan dan BMN

Halaman depan `rokeubmn.id`, dibangun ulang sebagai HTML statis untuk
menggantikan versi Hostinger Website Builder.

```
index.html              seluruh halaman (CSS menyatu, tanpa JavaScript)
aset/logo-kemnaker.png  logo, disalin dari proyek meeting-room-display
```

## Kenapa dibangun ulang, bukan dipindahkan

Situs lama dibuat dengan **Hostinger Website Builder** (mesin Zyro). Itu
layanan, bukan berkas — tidak ada folder HTML yang bisa disalin ke server
sendiri. Satu-satunya jalan adalah membangun ulang, dan karena situsnya
hanya satu halaman, pekerjaannya kecil.

Logo disimpan lokal di `aset/`, tidak menautkan `assets.zyrosite.com`
seperti situs lama. Tautan CDN itu akan mati begitu langganan Hostinger
berhenti, dan halaman akan kehilangan logonya tanpa pemberitahuan.

## Seberapa mirip

Tata letaknya tidak dikira-kira dari tangkapan layar. Font, ukuran,
warna, dan posisi tiap elemen diukur langsung di situs aslinya lewat
`getComputedStyle`, lalu hasilnya dibandingkan kembali:

| Elemen | Lebar 1024 | Lebar 375 |
|---|---|---|
| Logo | tepat | tepat |
| BIRO KEUANGAN DAN BMN | tepat | tepat |
| KEMENTERIAN KETENAGAKERJAAN | meleset 1px | tepat |
| Ikon Instagram | tepat | meleset 1px |
| Garis pemisah | tepat | meleset 1px |
| Tombol | tepat | meleset 1px |

Nilai yang dipakai: judul **Bebas Neue** 68px dan 48px (`#1a1a1a`),
tombol 330x65 dengan sudut 48px dan garis tepi 1,6px hitam, teks
**Roboto** 500 20px, garis pemisah setebal 4px selebar 330px. Di bawah
992px seluruh jaraknya berbeda, bukan cuma fontnya — aturannya ditulis
terpisah, juga dari hasil pengukuran.

Garis pemisah ditiru sebagai `<line>` SVG, sama seperti aslinya, bukan
sebagai `border` biasa, supaya ujungnya sama persis.

Satu-satunya yang sengaja tidak ditiru: panel **"Powered by Hostinger AI
Builder"** di kaki halaman.

## Font

Bebas Neue dan Roboto diambil dari Google Fonts. Kalau nanti halaman ini
harus hidup tanpa bergantung ke Google — misalnya karena kebijakan
instansi — unduh kedua font itu ke `aset/font/`, lalu ganti tag `<link>`
di `index.html` dengan aturan `@font-face`. Tampilannya tidak berubah.

## Alamat tujuan tombol

Kedua tombol sudah memakai **sistem baru**:

| Tombol | Tujuan |
|---|---|
| Booking | `https://forms.gle/FUHFLUE8YF7AtTk27` |
| Kalender | kalender `c50f51d6...` milik `tatausaharokeu026@gmail.com` |

### Kenapa tautan kalendernya memakai `u/0`, bukan `u/3`

Angka setelah `/u/` memilih akun Google ke berapa **di browser pembaca**,
bukan akun pemilik kalender. Tautan yang disalin dari browser sendiri
sering membawa nomor akun pribadi — misalnya `u/3`, yang berarti "akun
keempat yang sedang masuk di browser ini".

Di halaman publik itu merugikan: pengunjung yang hanya punya satu akun
Google akan dibawa ke akun yang salah, atau ditolak Google. Karena itu
dipakai `u/0`, yang berarti "akun yang sedang aktif" dan benar untuk
semua orang. ID kalendernya sendiri sudah diperiksa — hasil dekode `cid`
memang menunjuk `c50f51d6...`.

Alamat lama, bila sewaktu-waktu perlu dikembalikan, tersimpan di komentar
`index.html` tepat di atas kedua tombol.

## Melihat hasilnya di komputer sendiri

```
cd portal-rokeubmn
python -m http.server 8777 --bind 127.0.0.1
```

Lalu buka `http://127.0.0.1:8777/`.

## Memasang di server

Salin folder ini ke server, lalu arahkan nginx kepadanya:

```nginx
server {
    listen 80;
    server_name rokeubmn.id www.rokeubmn.id;

    root /var/www/portal-rokeubmn;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Halaman ini statis murni: tanpa PHP, tanpa basis data, tanpa proses yang
perlu dijaga. Apa pun yang bisa menyajikan berkas sudah cukup.

## Yang perlu dipikirkan sebelum benar-benar pindah

Selama situs ada di Hostinger, ia tetap menyala meski listrik atau
internet kantor padam. Setelah pindah ke server internal, ketiga hal itu
— listrik, jaringan, dan server itu sendiri — langsung mematikan wajah
publik instansi. Untuk aplikasi internal risiko itu wajar; untuk halaman
publik, timbang dulu.

Kalau server tujuan tidak punya alamat IP publik, halaman ini baru bisa
diakses dari luar lewat Cloudflare Tunnel, dan itu mensyaratkan DNS
`rokeubmn.id` dikelola Cloudflare (sekarang masih di Hostinger,
`*.dns-parking.com`). Zonanya hampir kosong — hanya apex dan `www`, tanpa
MX maupun TXT — jadi pemindahannya berisiko rendah.
