# Portal Biro Keuangan dan BMN

Halaman depan portal, disajikan di `portal.rokeubmn.id` dari server Biro
sendiri (server-3) melalui Cloudflare Tunnel.

```
index.html              seluruh halaman (CSS menyatu, tanpa JavaScript)
aset/foto-sampul.png    foto hero, gedung Kemnaker diolah jadi poster 6 warna
aset/logo-kemnaker.png  logo, dipakai sebagai favicon
aset/font/*.woff2       Manrope, disalin dari proyek gajihub
```

## Riwayat singkat

Halaman ini mula-mula dibangun sebagai tiruan persis situs lama yang
dibuat dengan **Hostinger Website Builder** (mesin Zyro). Situs lama itu
berupa layanan, bukan berkas, sehingga tidak ada folder HTML yang bisa
disalin ke server sendiri — satu-satunya jalan adalah membangun ulang.

Pada 31 Desember 2026 tampilannya dirombak oleh Arief menjadi dasbor
kartu, bukan lagi tiruan situs lama. Jadi kemiripan dengan situs lama
tidak lagi menjadi tujuan, dan tabel pengukuran piksel yang dulu ada di
berkas ini sudah dihapus karena tidak lagi berlaku.

Logo disimpan lokal di `aset/`, tidak menautkan `assets.zyrosite.com`
seperti situs lama. Tautan CDN itu akan mati begitu langganan Hostinger
berhenti, dan halaman akan kehilangan logonya tanpa pemberitahuan.

## Tampilan sekarang

Gaya *link in bio*: satu kartu selebar ponsel, ditengahkan di layar besar.

**Hero** berisi foto tegak hitam-putih memenuhi lebar kartu, digelapkan di
bagian bawah dengan gradien bernada navy (bukan hitam netral, supaya
menyatu dengan palet), nama instansi, keterangan, garis aksen kuning
tipis, lalu tiga ikon media sosial: Instagram, YouTube, WhatsApp.

**Panel putih** di bawahnya berisi judul "Layanan Kami" dan tiga tombol
bertumpuk, dua navy dan satu bergaris, lalu nama domain di kaki.

### Palet

Diambil dari lembar Color Palette instansi:

| Peran | Nilai |
|---|---|
| Navy, warna utama | `#123B5D` |
| Navy pekat, untuk hover | `#0D2C46` |
| Biru, aksen kedua | `#3473A7` |
| Latar halaman | `#F6F6F6` |
| Kuning, aksen | `#FFD52E` |

Nilainya nyaris sama dengan palet gajihub (`#13416B` / `#3F72AF` /
`#F9F7F7`), jadi kedua produk tetap terlihat sekeluarga. Yang dipakai di
sini adalah nilai lembar resmi.

Kuning dipakai **sangat hemat**, hanya sebagai garis aksen selebar 46px
di hero. Kalau dipakai lebih banyak, halaman kehilangan watak navy-nya.

Di bawah 420px kartunya memenuhi layar tanpa sudut membulat, supaya di
ponsel terasa seperti halaman biasa, bukan kartu mengambang.

### Foto sampul

`aset/foto-sampul.png` adalah foto gedung Kemnaker RI yang diolah menjadi
**poster enam warna**, seluruhnya dari keluarga palet instansi: navy
pekat, navy, biru, biru muda, krim, putih.

Cara membuatnya, bila suatu saat perlu mengolah foto lain dengan gaya
yang sama:

1. Skalakan ke lebar 1400.
2. `ImageFilter.ModeFilter(9)` untuk meratakan jadi bidang-bidang rata.
   ModeFilter, bukan MedianFilter: MedianFilter mengaburkan tepi sehingga
   kaca gedungnya jadi berbintik.
3. `autocontrast` pada versi abu-abunya, lalu bagi rentang 0-255 ke enam
   tingkat dan tukar tiap tingkat dengan warna palet di atas.
4. Garis tepi dari Sobel dengan blur 1,2 dan ambang 30, diwarnai navy
   pekat. Sobel memberi garis jauh lebih bersih daripada
   `ImageFilter.FIND_EDGES` bawaan.

Disimpan sebagai **PNG berpalet**, bukan JPEG. Karena warnanya hanya
enam, berkasnya jadi 85 KB -- sepertiga ukuran JPEG yang 301 KB -- dan
garis-garisnya tetap tajam tanpa cacat pemampatan.

Empat gaya lain dicoba dan ditolak: kartun berwarna penuh memunculkan
cokelat kehijauan di luar palet; blueprint garis terang di atas navy
bagus sendirian tetapi gedungnya tenggelam begitu tertimpa teks halaman;
halftone titik membuat papan nama sulit terbaca; duotone lembut nyaris
tak berbeda dari foto asli. Penilaiannya dilakukan di dalam hero
sungguhan, bukan dari gambar datar.

Bila menggantinya:

- Foto **tidak** dibuat abu-abu lewat CSS. Warnanya sudah menyatu sejak
  dari berkas, jadi foto biasa yang belum diolah akan terlihat mencolok
  sendiri.
- Sepertiga bawah tertutup gradien navy dan tertimpa nama serta ikon.
- `object-position: 50% 34%` menahan papan "KEMNAKER RI" tetap terlihat
  saat hero menyempit. Foto dengan komposisi berbeda mungkin butuh nilai
  lain.

### Halaman dikunci tanpa gulir

Permintaan user: halaman tidak boleh bisa digulung. Caranya:

- `html, body` diberi `overflow: hidden` dan tinggi tetap setinggi layar;
- kartu memakai `display: flex` arah kolom. Panel memakai setinggi isinya
  (`flex: 0 0 auto`), sisanya diserap hero (`flex: 1 1 auto`);
- hero wajib punya `min-height: 0`. Tanpa itu sebuah flex item menolak
  menyusut di bawah tinggi isinya, dan kartunya melewati batas layar lagi;
- ukuran huruf, tinggi tombol, dan jarak memakai `clamp()` bersatuan
  `vh`, sehingga ikut mengecil di layar pendek.

Dipakai `100dvh`, bukan `100vh`. Di ponsel, `100vh` dihitung seolah bilah
alamat peramban tersembunyi, sehingga kartunya lebih tinggi dari ruang
yang benar-benar terlihat dan bagian bawah terpotong.

Ada aturan tambahan untuk jendela setinggi 560px ke bawah, misalnya
ponsel yang dimiringkan: keterangan, garis aksen, dan baris hak cipta
disembunyikan, tombol dan ikon dikecilkan. Tanpa itu nama instansi
terpotong di bagian atas hero.

Diuji pada 320x568, 375x812, 390x844, 667x375, 768x1024, 844x390,
1366x768, dan 1920x1080: tidak ada gulir tegak maupun mendatar.

**Kalau nanti ada tombol keempat ditambahkan**, periksa lagi layar
pendek. Setiap tombol memakan sekitar 50px, dan ruang hero yang
tersisalah yang berkurang.

## Font

**Manrope**, disalin dari proyek gajihub supaya tampilan antarproduk Biro
seragam. Berkasnya variabel (bobot 200-800), jadi dua berkas `.woff2`
sudah mencukupi semua ketebalan yang dipakai.

Font ini **di-host sendiri** di `aset/font/`, sengaja tidak diambil dari
`fonts.googleapis.com`. Alasannya tiga:

- halaman tidak bergantung pada layanan luar, tetap tampil benar bila
  Google diblokir atau lambat;
- tidak ada alamat IP pengunjung yang terkirim ke pihak ketiga hanya
  untuk mengambil font;
- sama dengan cara gajihub melakukannya, jadi tidak ada dua kebiasaan
  berbeda di dua proyek.

Kalau suatu saat perlu versi Manrope yang lebih baru, salin ulang dari
`gajihub/public/fonts/`.

## Alamat tujuan tombol

| Tempat | Tujuan |
|---|---|
| Tombol Booking | `https://forms.gle/FUHFLUE8YF7AtTk27` |
| Tombol Kalender | kalender `c50f51d6...` milik `tatausaharokeu026@gmail.com` |
| Tombol WhatsApp | `https://wa.me/6285122777026` (0851-2277-7026) |
| Ikon Instagram | `https://www.instagram.com/rokeubmn_kemnaker/` |
| Ikon YouTube | `https://www.youtube.com/@KemnakerRI` |
| Ikon WhatsApp | sama dengan tombol WhatsApp |

Tautan booking dan kalender sudah memakai **sistem baru**, bukan form dan
kalender lama.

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
`index.html` tepat di atas tombol-tombol itu.

## Melihat hasilnya di komputer sendiri

```
cd portal-rokeubmn
python -m http.server 8777 --bind 127.0.0.1
```

Lalu buka `http://127.0.0.1:8777/`.

## Cara halaman ini disajikan sekarang

Berkasnya ada di `/var/www/portal-rokeubmn` pada server-3
(`192.168.63.22`), disajikan nginx di port 8090:

```nginx
server {
    listen 8090;
    server_name _;

    root /var/www/portal-rokeubmn;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Port 8090 itu tidak terbuka ke internet. Yang menghubungkannya ke luar
adalah **Cloudflare Tunnel**: layanan `cloudflared` di server-3 membuka
sambungan keluar ke Cloudflare, lalu nama `portal.rokeubmn.id`
diarahkan ke `http://127.0.0.1:8090` lewat sebuah route.

Dengan begitu server tidak perlu alamat IP publik dan tidak ada port yang
perlu dibuka di router. Uraian lengkapnya ada di berkas
`Laporan-Portal-rokeubmn.pdf`, yang sengaja **tidak** ikut disimpan di
repositori ini karena memuat rincian jaringan internal, sedangkan
repositori ini publik.

### Memperbarui isinya di server

```
rm -rf ~/portal-tmp
git clone -q https://github.com/rifqisyekhi/portal-rokeubmn.git ~/portal-tmp
sudo cp ~/portal-tmp/index.html /var/www/portal-rokeubmn/index.html
sudo cp -r ~/portal-tmp/aset /var/www/portal-rokeubmn/
sudo chown -R www-data:www-data /var/www/portal-rokeubmn
rm -rf ~/portal-tmp
```

Tidak perlu memuat ulang nginx: halaman ini statis murni, tanpa PHP,
tanpa basis data, tanpa proses yang perlu dijaga.

## Yang perlu diingat

Selama situs ada di Hostinger, ia tetap menyala meski listrik atau
internet kantor padam. Setelah pindah ke server internal, ketiga hal itu
— listrik, jaringan, dan server itu sendiri — langsung mematikan halaman
ini.

Karena itu alamat lama `rokeubmn.id` sengaja **tidak** dipindahkan dan
masih dilayani Hostinger. Yang berjalan dari server Biro hanya
`portal.rokeubmn.id`.

Lalu lintas yang melewati tunnel dapat dibaca Cloudflare, karena
penyandiannya berakhir di sana sebelum disandikan ulang menuju server.
Untuk halaman publik ini tidak berdampak. **Aplikasi pemesanan ruang
rapat dan notulen tidak boleh ditambahkan ke tunnel ini**, karena isi
rapat internal akan melewati pihak ketiga.
