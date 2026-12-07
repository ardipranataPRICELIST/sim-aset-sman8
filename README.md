# SIM Aset Sekolah — SMAN 8 Pontianak

Aplikasi web statis untuk membantu administrasi aset dan inventaris sekolah. Dibuat agar dapat dipublikasikan melalui **GitHub Pages** tanpa proses build atau instalasi server.

## Fitur

- Dashboard ringkasan aset, nilai perolehan, KIB, dan lokasi.
- Database aset: tambah, ubah, cari, dan filter barang.
- KIB A–F serta input detail teknis untuk masing-masing golongan.
- Daftar ruangan dan cetak Kartu Inventaris Ruangan (KIR).
- Pemilihan dan pencetakan label inventaris dengan QR Code.
- Pembuatan draf BAST, surat usulan pemusnahan, berita acara pemusnahan, BA mutasi, peminjaman, pengembalian, dan stock opname.
- Pencatatan mutasi, pemeliharaan, stock opname, peminjaman, persediaan, rencana kebutuhan, dan penghapusan aset.
- Impor workbook Excel, ekspor Excel, backup JSON, dan pemulihan backup.
- Tampilan responsif untuk laptop, tablet, dan ponsel.

## Menjalankan secara lokal

1. Unduh dan ekstrak folder proyek ini.
2. Buka `index.html` melalui browser modern. Jika browser membatasi pembacaan file lokal, jalankan dengan ekstensi Live Server pada Visual Studio Code atau unggah ke GitHub Pages.
3. Buka menu **Impor & Backup**.
4. Pilih workbook `SIM_Aset_Terpadu_SMAN8_Pontianak_2026.xlsx` atau workbook aset yang memiliki sheet `Aset` dan impor.
5. Setelah data termuat, gunakan menu Data Aset, KIB, Label QR, Dokumen & BAST, dan menu transaksi lainnya.

> Pustaka SheetJS (Excel) dan QRCodeJS dimuat melalui CDN. Fitur impor/ekspor Excel dan pembuatan QR membutuhkan koneksi internet saat pustaka belum tersimpan di cache browser.

## Publikasi melalui GitHub Pages

1. Buat repository GitHub baru, misalnya `sim-aset-sman8`.
2. Unggah **isi folder proyek ini** ke direktori utama repository. Pastikan `index.html`, `app.js`, dan `styles.css` berada di root repository.
3. Buka **Settings → Pages** pada repository.
4. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. Buka alamat GitHub Pages yang ditampilkan pada halaman Settings → Pages.

## Penyimpanan dan keamanan data — penting

- Aplikasi ini menggunakan **IndexedDB pada browser/perangkat yang sedang digunakan**. Data yang diinput tidak dikirim ke server aplikasi dan tidak otomatis tersinkron ke komputer atau akun petugas lain.
- Setiap browser/perangkat memiliki database lokal sendiri. Untuk penggunaan bersama oleh banyak petugas dengan data yang sama, aplikasi perlu dikembangkan lagi memakai backend (misalnya Supabase/Firebase), autentikasi pengguna, pengaturan hak akses, dan pencatatan audit.
- Workbook sekolah **tidak disertakan** dalam repository ini. Impor workbook dari komputer pengguna setelah aplikasi dibuka. Ini mencegah daftar aset sekolah ikut terpublikasi hanya karena file sumber diunggah ke repository.
- Jangan mengunggah workbook, backup JSON, data NIP, atau dokumen internal ke repository publik. File backup dapat berisi informasi inventaris yang tidak untuk konsumsi umum.
- Buat backup JSON secara berkala melalui menu **Impor & Backup** dan simpan di media penyimpanan sekolah yang aman.

## Catatan dokumen

Template BAST, surat usulan pemusnahan, berita acara pemusnahan, dan dokumen lainnya merupakan **draf administratif yang dapat diedit**. Sebelum digunakan sebagai dokumen resmi, sesuaikan kop, redaksi, pejabat berwenang, nomor, dasar hukum, alur persetujuan, dan format dengan ketentuan terbaru Dinas Pendidikan/BPKAD Provinsi Kalimantan Barat serta kebijakan sekolah. Pembuatan berita acara pemusnahan tidak otomatis mengubah status aset. Status baru berubah melalui menu Penghapusan Aset setelah nomor SK/persetujuan dan dokumen yang diwajibkan diverifikasi.

## Struktur file

```text
sim-aset-github/
├── index.html
├── styles.css
├── app.js
├── assets/
│   └── favicon.svg
├── data/
│   └── README.md
├── .nojekyll
└── README.md
```
