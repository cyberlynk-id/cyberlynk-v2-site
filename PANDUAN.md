# CyberLynk V2.0 — Panduan & Laporan

## File
| File | Fungsi |
|---|---|
| `index.html` | Website lengkap (HTML, CSS, JS, encoder QR). Bisa langsung dibuka. |
| `robots.txt`, `sitemap.xml` | Opsional. Ganti `cyberlynk.vercel.app` dulu. |

## Fitur yang berfungsi di browser
- 13 section: Home, Our Ecosystem, Digital Products, Featured Showcase, CyberLynk Studio, Brand Identity, Owner Portfolio, Our Journey, Our Principles, Contact & Collaboration, Transparency Center, Share & QR, FAQ. Ditambah iklan geser dan footer.
- CyberLynk Studio (Creative Division): deskripsi, 5 kategori, tiga tombol (TikTok @cyberlynk.studio, Instagram @cyberlynk.studio, Let's Collaborate ke WhatsApp dengan pesan awal), mockup layar produksi, animasi ringan saat section muncul (hanya section ini). Mockup bersifat ilustrasi, bukan karya nyata; ganti dengan thumbnail asli bila sudah ada.
- Tombol Owner Portfolio mengarah ke Instagram https://www.instagram.com/zafransiswanto4.
- Katalog: pencarian, filter, popup detail.
- Showcase dengan filter dan popup.
- Share: menu share bawaan (bila browser mendukung), Copy Link, WhatsApp, Telegram. Link bagikan: `https://cyberlynk.vercel.app/`.
- QR: tetap (modul gelap di atas latar putih, koreksi error level H), berisi link bagikan di atas, unduh PNG dan SVG. Pengunjung tidak bisa mengubah warna.
- Dark/Light, toolbar kaca dengan satu tombol hamburger, Back to Top.
- Smart Search (pencarian kata di section, produk, FAQ; bukan AI).
- Pengaturan aksesibilitas (tombol di toolbar), Keyboard: `/` atau Ctrl+K cari, T tema, S share, A aksesibilitas, H ke atas, ? bantuan.
- Tautan kontak resmi, Website Credits.

## Dihapus atas permintaan
Wishlist, My Favorites, Recently Viewed, penyimpanan LocalStorage, form kontak, CyberLynk in Numbers, Daily Tip, Product of the Month, Recently Added.
Meet Ciro (widget, kuis, easter egg), Our Projects, Proyek di Owner Portfolio, Digital Dictionary, What's New, Future Roadmap, Community (Linktree), Official Links di Transparency Center, pertanyaan chatbot di FAQ, Aksesibilitas di footer, pilihan warna QR, bar sambutan merah, Surprise Me, efek scroll (reveal dan progress bar), dan tombol hamburger kedua di bawah.
Iklan geser Dunia Ciro tetap ada.
Tema dan pengaturan aksesibilitas kembali ke awal saat halaman dimuat ulang.

## Terbatas atau butuh API/backend
| Kebutuhan | Kondisi sekarang |
|---|---|
| Form pesan, akun, wishlist | Butuh backend atau penyimpanan. Tidak disertakan. |
| Pembayaran dan unduhan produk | Butuh platform/API. Bisa diisi tautan produk. |
| Berita & katalog diubah tanpa edit file | Butuh CMS. |
| Chatbot AI | Butuh API AI. Tidak disertakan. |
| PWA | Hanya manifest saat online. Mode offline tidak diaktifkan sesuai permintaan. |
| Open Graph image | Butuh file gambar di URL publik. |

## Yang masih kosong
Karya 2-4 di Showcase, tonggak berikutnya, iklan ke-3, dan alamat domain (canonical, gambar Open Graph, `robots.txt`, `sitemap.xml`).

## Mengganti gambar
Gambar tertanam di objek `IMG` (satu file, tanpa folder). Untuk mengganti, isi `ASSETS`, `image` pada `PRODUCTS`, `SHOWCASE`, atau `PROMOS` dengan path file atau data URI baru. `ASSETS.ciro` masih kosong (ilustrasi sementara). Favicon ada di `<head>`.

## Iklan geser
Edit array `PROMOS`: `label`, `title`, `text`, `cta`, `url` (`https://…` atau `#products`), `image` (opsional, 1200×440 px).

## Mengganti data produk
Edit array `PRODUCTS`:
```js
{ id: "id-unik", name: "Nama", category: "Template", desc: "Deskripsi",
  price: "", format: "", link: "", image: "assets/produk.jpg" }
```
- `id` harus unik.
- `link` harus diawali `https://`. Kolom kosong tampil "Belum diinformasikan".
- Kategori baru otomatis menjadi tombol filter.
- Galeri: isi `image` dan `desc` pada `SHOWCASE`.
- Gambar dari domain lain harus `https`.

## Laporan pengujian
Lingkungan: Chromium otomatis (Playwright), lewat server lokal dan `file://`. Hasil akhir: **136 dari 136 pemeriksaan lolos** (tes ditulis ulang untuk susunan baru), iklan geser 26 dari 26.

| No | Uji | Hasil |
|---|---|---|
| 1 | Navigasi (menu desktop & mobile, anchor) | Lolos |
| 2 | Tombol utama tiap fitur | Lolos |
| 3 | Pencarian & filter produk | Lolos |
| 4 | Dark/light | Lolos |
| 5 | Fitur yang dihapus tidak muncul; urutan 12 section; tidak ada anchor rusak | Lolos |
| 6 | Popup produk | Lolos |
| 7 | Share & Copy Link | Lolos; menu share bawaan diuji dengan tiruan (mock) |
| 8 | QR dibaca decoder OpenCV = `https://cyberlynk.vercel.app/` | Lolos |
| 9 | Unduh PNG & SVG, lalu dibaca ulang | Lolos |
| 10 | Lebar 320, 390, 768, 1024, 1100, 1440 px (terang & gelap), tanpa elemen meluber | Lolos |
| 11 | Console error/peringatan | Tidak ada pada skenario uji |
| 12 | Tautan eksternal | Alamat sesuai yang diberikan; **isi halaman tujuan belum dicek** (tidak bisa diakses dari lingkungan uji) |

Diperbaiki saat pengujian: header bertumpuk di layar HP dan gambar placeholder terpotong.

**Belum diuji:** HP asli, pindai QR dengan kamera, Safari/Firefox, aplikasi email, instal PWA, dan pembaca layar.

Website ini tidak menjamin peringkat di Google.

Pembaruan terakhir: penyortiran section, link bagikan baru, toolbar kaca. Tidak ada tombol menimpa logo pada lebar 320 sampai 1180 px.

## Pembaruan 30 Desember 2026
- Section Studio: carousel 3 video asli (Promotional Video, Motion Graphics, Campaign). Geser kiri/kanan (sentuh, drag mouse, panah, titik, atau tombol panah keyboard). Kartu yang terlihat memutar pratinjau tanpa suara; ketuk tombol putar untuk memutar dari awal dengan suara dan kontrol. Video berhenti saat digeser atau keluar layar.
- Video tertanam langsung di `index.html` (base64), jadi satu file cukup dan bisa dibuka dari penampil file HP tanpa folder lain. Ukuran file sekitar 3,8 MB.
- Menambah video: minta ke Claude (video harus dikompres dan ditanam ulang).
- Foto Owner dipasang di Owner Portfolio.
- Gambar share: `og-image.jpg` (1200x675). Setelah domain ada, ganti `cyberlynk.vercel.app` di `index.html`, `robots.txt`, dan `sitemap.xml`.

- Nama merek di teks website kini ditulis "CyberLynk.id" (logo, judul, deskripsi, FAQ, footer, meta). Tidak diubah: semua link/URL, handle, nama file unduhan, dan nama "CyberLynk Studio" (divisi kreatif dengan akun @cyberlynk.studio).

## Pembaruan 30 Desember 2026 (malam)
- Featured Showcase: hanya karya 1 (Main Website). Filter kategori otomatis tersembunyi selama kategori hanya satu.
- Our Journey: ditambah tonggak "11 Desember 2026 - CyberLynk Studio".
- Gambar share (og-image.jpg) dibuat ulang: menu atas disamakan dengan menu website (Ecosystem, Products, Showcase, Studio, Contact).
- Masih menunggu: alamat Vercel (untuk canonical, og:image, robots.txt, sitemap.xml; ganti semua `cyberlynk.vercel.app`).
- 1 Januari 2027: domain diisi `https://cyberlynk.vercel.app/` (canonical, og:url, og:image, twitter:image, robots.txt, sitemap.xml). twitter:card jadi summary_large_image. File `og-image.jpg` HARUS ada di folder utama Vercel, sejajar dengan `index.html`.
