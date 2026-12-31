# Portal Biro Keuangan dan BMN

Halaman depan portal, disajikan di `portal.rokeubmn.id` dari server Biro
sendiri (server-3) melalui Cloudflare Tunnel.

```
index.html              seluruh halaman (CSS menyatu, JavaScript hanya untuk jam)
aset/logo-kemnaker.png  logo, disalin dari proyek meeting-room-display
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

Dasbor satu kartu di tengah, dengan bilah atas berisi identitas, jam
berjalan, dan tautan Instagram. Warna pokoknya biru tua `#0f3a60` di atas
latar `#f8fafc`. Font **Plus Jakarta Sans** diambil dari Google Fonts.

Ada tiga titik putus untuk layar kecil: 768px, 640px, dan 380px.

### Jam di bilah atas

Waktu Jakarta dibaca lewat `Intl.DateTimeFormat` dengan
`timeZone: "Asia/Jakarta"`, lalu diambil per bagian dengan
`formatToParts`.

Cara yang umum dipakai, yaitu `new Date(waktu.toLocaleString("en-US",
{ timeZone }))`, sengaja **tidak** dipakai. Cara itu mengurai teks
tanggal menjadi objek `Date`, dan bentuk teks seperti
`12/31/2026, 11:09:00 AM` tidak dijamin dapat diurai oleh standar
JavaScript. Di Chrome berhasil, di peramban lain dapat menghasilkan
`Invalid Date` sehingga jam tampil sebagai `NaN`. Halaman ini publik dan
banyak dibuka dari ponsel, jadi dipakai cara yang pasti berlaku di semua
peramban.

## Font

Plus Jakarta Sans diambil dari Google Fonts. Kalau nanti halaman ini
harus hidup tanpa bergantung ke Google — misalnya karena kebijakan
instansi — unduh fontnya ke `aset/font/`, lalu ganti tag `<link>` di
`index.html` dengan aturan `@font-face`. Tampilannya tidak berubah.

## Alamat tujuan tombol

Ketiga tombol sudah memakai **sistem baru**:

| Tombol | Tujuan |
|---|---|
| Booking | `https://forms.gle/FUHFLUE8YF7AtTk27` |
| Kalender | kalender `c50f51d6...` milik `tatausaharokeu026@gmail.com` |
| Instagram | `https://www.instagram.com/rokeubmn_kemnaker/` |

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
