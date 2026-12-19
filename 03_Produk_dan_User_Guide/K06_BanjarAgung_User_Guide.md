# Panduan penggunaan Portal Kesehatan Posyandu Banjar Agung

**Desa Banjar Agung · Versi 1.0 · 23 November 2026**

Panduan ini membantu warga peserta Posyandu (Pengguna) melihat jadwal layanan dan membaca edukasi kesehatan, serta membantu perangkat desa dan kader Posyandu (Administrator) mengelola jadwal kegiatan, jadwal dokter, jurnal kesehatan, dan pengaturan portal menggunakan Portal Kesehatan Posyandu Banjar Agung.

## Persiapan

- Perangkat dan koneksi yang diperlukan — ponsel pintar, tablet, atau komputer balai desa dengan peramban modern (Google Chrome, Microsoft Edge, Safari, atau Mozilla Firefox) dan koneksi internet aktif. Tidak perlu memasang aplikasi tambahan.
- Hak akses — warga (Pengguna) dapat mendaftar atau masuk secara mandiri melalui halaman masuk (`/login`) menggunakan email atau akun Google. Hak akses Administrator bagi kader Posyandu dan perangkat desa diberikan oleh koordinator pengelola desa (Kepala Bidan Desa, Rini Kurniani, A.Md.Keb.). Jangan membagikan kata sandi akun di luar kanal resmi.
- Alamat aplikasi atau lokasi produk — `https://web-edukasi-kesehatan-zeta.vercel.app` (kode sumber publik: `https://github.com/faza017/web-edukasi-kesehatan`).

## Cara menggunakan Portal Kesehatan (Warga / Pengguna)

| Langkah | Tindakan pengguna | Hasil yang terlihat |
| --- | --- | --- |
| 1 | Buka `https://web-edukasi-kesehatan-zeta.vercel.app` pada peramban. Jika belum masuk, sistem mengarahkan ke halaman **Masuk** (`/login`); daftar akun baru atau masuk menggunakan email/Google. | Halaman **Beranda** (`/beranda`) tampil dengan bilah navigasi samping **PORTAL KESEHATAN** berisi menu **Beranda**, **Jurnal Kesehatan**, **Jadwal Dokter**, dan **Jadwal Kegiatan**. |
| 2 | Pilih menu **Jurnal Kesehatan** (`/jurnal`), lalu pilih artikel edukasi yang diinginkan (misalnya kategori Ibu Hamil/Bumil, Balita, Lansia, gizi seimbang, pencegahan stunting, hipertensi, atau diabetes). | Daftar artikel edukasi tampil rapi; saat salah satu kartu dipilih, halaman detail artikel (`/jurnal/[slug]`) terbuka dengan teks lengkap dan ilustrasi/gambar. |
| 3 | Pilih menu **Jadwal Dokter** (`/jadwal-dokter`) untuk memeriksa jadwal praktik tenaga kesehatan. | Informasi nama dokter, hari/tanggal praktik, jam mulai–selesai, lokasi/ruangan, kuota pasien, serta status jadwal ditampilkan secara terstruktur. |
| 4 | Pilih menu **Jadwal Kegiatan** (`/jadwal-kegiatan`) untuk melihat agenda Posyandu, imunisasi, penyuluhan, atau pemeriksaan desa beserta tautan lokasi Google Maps jika tersedia. | Daftar jadwal kegiatan terkini tampil lengkap sehingga warga dapat mencatat waktu dan lokasi kegiatan tepat waktu. |

## Cara mengelola jadwal dan jurnal kesehatan (Admin Posyandu / Perangkat Desa)

| Langkah | Tindakan pengguna | Hasil yang terlihat |
| --- | --- | --- |
| 1 | Buka halaman masuk (`/login`) dan masuk menggunakan akun Administrator yang telah diberikan oleh koordinator pengelola desa. | Sistem mengarahkan ke **Dashboard admin** (`/admin`) dengan bilah navigasi **PANEL ADMIN**: **Dashboard admin**, **Kelola jurnal**, **Kelola jadwal**, **Kelola kegiatan**, dan **Pengaturan**. |
| 2 | Untuk menambah jadwal Posyandu atau penyuluhan, pilih **Kelola kegiatan** (`/admin/kegiatan`) lalu buka formulir tambah. Isi **Nama Kegiatan** (contoh: *Kelas BUMIL & Kelas BALITA*), **Jenis Kegiatan**, **Penyelenggara**, **Tanggal Kegiatan**, **Waktu Mulai**, **Waktu Selesai**, **Nama Tempat / Lokasi Kegiatan**, **Kuota Peserta**, **Link Google Maps Lokasi**, dan **Deskripsi Kegiatan**. Tekan tombol **Simpan jadwal**. | Pesan berhasil muncul dan kegiatan baru tampil di daftar **Kelola Jadwal Kegiatan** serta langsung muncul pada halaman **Jadwal Kegiatan** warga. |
| 3 | Untuk memperbarui jadwal praktik dokter, pilih **Kelola jadwal** (`/admin/jadwal-dokter`) lalu tambah atau ubah data. Isi **Nama Dokter**, **Hari Praktik**, **Tanggal Praktik**, **Jam Mulai**, **Jam Selesai**, **Lokasi / Ruangan**, **Kuota Pasien**, dan **Status Jadwal**, lalu tekan **Simpan jadwal**. | Jadwal dokter terbaru tersimpan di basis data dan dapat langsung dilihat pada halaman **Jadwal Dokter** portal pengguna. |
| 4 | Untuk menerbitkan edukasi kesehatan, pilih **Kelola jurnal** (`/admin/jurnal`) lalu buka formulir tambah. Isi **Judul Jurnal** (contoh: *Panduan MPASI Bergizi Seimbang untuk Balita*), **Kategori Jurnal**, **Penulis**, **Deskripsi Singkat**, dan **Isi Artikel**. Bila perlu, unggah gambar melalui **Unggah Gambar Jurnal (Dari Perangkat)**, lalu simpan sebagai **draf** atau **terbitkan**. | Artikel yang disimpan sebagai draf tersimpan di daftar admin; artikel yang diterbitkan langsung tampil dan dapat dibaca warga di menu **Jurnal Kesehatan**. |
| 5 | Untuk memperbarui profil layanan desa, pilih **Pengaturan** (`/admin/pengaturan`). Ubah **Nama Fasilitas Kesehatan**, **Jam Pelayanan**, **Hari Pelayanan**, **Nomor Telepon**, **Nomor WhatsApp (Format 628...)**, **Teks Informasi**, atau tambah kategori jurnal baru, lalu tekan **Simpan pengaturan**. | Perubahan pengaturan portal tersimpan dan diperbarui di seluruh halaman terkait. |

## Jika terjadi kendala

| Kendala | Langkah penyelesaian |
| --- | --- |
| Produk tidak dapat dibuka | Periksa koneksi internet perangkat, pastikan penulisan alamat `https://web-edukasi-kesehatan-zeta.vercel.app` sudah benar, muat ulang halaman (`F5` atau tarik layar ke bawah pada ponsel), atau coba peramban lain. |
| Hasil atau jadwal terbaru tidak muncul | Pastikan perubahan sudah disimpan dengan menekan **Simpan jadwal** / **Simpan pengaturan** dan status jurnal sudah **terbit** (bukan **draf**). Muat ulang halaman portal pengguna setelah beberapa detik atau bersihkan tembolok (*cache*) peramban. |
| Gagal masuk atau lupa kata sandi | Periksa kembali ejaan alamat email dan huruf besar/kecil kata sandi. Jika lupa kata sandi, buka tautan lupa kata sandi (`/lupa-password`), masukkan email terdaftar, lalu tekan **Kirim tautan reset**. |
| Gambar jurnal gagal diunggah | Pastikan koneksi internet stabil dan berkas gambar berformat umum (JPG/PNG/WebP) dengan ukuran wajar. Jika masih gagal, simpan artikel sebagai draf terlebih dahulu dan coba unggah ulang. |

## Bantuan

Hubungi Kepala Bidan Desa Banjar Agung (Rini Kurniani, A.Md.Keb.) atau Sekretaris Desa Banjar Agung (Bapak Tri Wibowo) melalui kanal resmi Posyandu/Pemerintah Desa. Untuk kendala teknis aplikasi, laporan dapat disampaikan kepada tim pengembang Kelompok 6 Teknik Informatika ITERA melalui tab *Issues* pada repositori `https://github.com/faza017/web-edukasi-kesehatan`. Sertakan langkah terakhir yang dilakukan dan pesan kesalahan yang muncul tanpa membagikan kata sandi.

*Catatan: Informasi edukasi pada portal ini bersifat pendukung dan tidak menggantikan pemeriksaan atau konsultasi langsung dengan tenaga kesehatan.*
