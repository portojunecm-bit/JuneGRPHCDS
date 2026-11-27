# Portofolio Desain Grafis

Website portofolio satu halaman (HTML dan CSS). Gambar dekorasi sudah tertanam di `index.html`.

## Bagian
Cover, Profil, Pengalaman & Pendidikan, Layanan, Keahlian & Software, Karya, Proses Desain, Kontak.

## Cara Edit
Di GitHub: buka `index.html`, klik ikon pensil, ubah, lalu **Commit changes**.

| Yang diubah | Cara |
|---|---|
| Teks | Ubah langsung di antara tag. Ganti semua teks dalam [kurung] |
| Nama | Ubah di menu atas dan `<title>` |
| Warna utama | `:root` (warna pendukung ada di CSS masing-masing bagian) |
| Font | Link di `GANTI FONT`, lalu `--font-judul` dan `--font-isi` |
| Menu | `PILIHAN MENU` (biarkan `href` sesuai `id` bagian) |
| Ukuran elemen | Cari nama class, misalnya `.el-mahkota`, ubah `width` |
| Ganti elemen | Unggah gambar, lalu pada tag `img` ganti `data-el="..."` dengan `src="namafile.png"` |
| Hapus elemen | Hapus tag `img`-nya |
| Latar | Ubah `var(--gambar-keahlian)` atau `var(--gambar-kontak)` menjadi `url("namafile.jpg")` |
| Hapus bagian | Hapus dari `<section ...>` sampai `</section>`, beserta link menunya jika ada. Jika menghapus Proses Desain, hapus juga blok `SKRIP LINGKARAN WARNA` sampai `</script>` |

- **Foto profil:** ganti `Foto Anda` dengan `<img src="foto.jpg" alt="Foto saya">`.
- **Karya:** ganti `Gambar 1` dan seterusnya dengan `<img src="karya1.jpg" alt="Nama proyek">`.
- **Kontak:** ganti email contoh dan tanda `#` pada media sosial.
- **Teks contoh:** sesuaikan layanan, proses, label sifat, dan software dengan kemampuan Anda.
- **Stiker nama:** cari `STIKER NAMA`, lalu ganti `[Nama Anda]`.

Tulisan di dalam gambar tidak bisa diedit lewat kode. Jangan ubah blok `DATA GAMBAR ELEMEN` (kode panjang di bagian bawah).

Font dimuat dari Google Fonts, jadi butuh koneksi internet.

## Lingkaran Warna untuk Pengunjung
Di bagian Proses Desain, pengunjung bisa klik atau geser lingkaran warna, lalu memilih: Keduanya, Cover, atau Proses. Perubahan hanya tampil di layar mereka dan hilang saat halaman dimuat ulang. Daftar warna: cari `WARNA LINGKARAN`.

## Animasi
Cari `GLITCH & ANIMASI`. Hapus blok itu untuk mematikan gerakan. Animasi otomatis diam jika perangkat memakai pengaturan kurangi gerakan.

## Tempelan Bergerak dan Gaya Miring
- Posisi glitch, kursor, dan ikon tanya: cari `TEMPELAN BERGERAK` (pengaturan HP ada di `@media`).
- Ukuran kursor dan ikon tanya: cari `UKURAN TEMPELAN`.
- Ukuran glitch: cari `UKURAN GLITCH`. Ukuran untuk HP ada di `@media` di bawahnya.
- Setelah mengubah ukuran atau posisi, cek di HP agar tidak menutupi tulisan.
- Ingin tata letak lurus lagi: hapus blok `GAYA MIRING`, tetapi pertahankan baris `html,body{overflow-x:clip}` dan `header.pembuka{overflow:clip}`.

## GitHub Pages
**Settings → Pages → Deploy from a branch → main, / (root) → Save**

## Hak Pakai
Pastikan Anda punya izin memakai setiap gambar. Logo software adalah merek dagang pemiliknya.
