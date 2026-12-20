# Nuvora — Satu Tempat, Semua Pembayaran.

**Nuvora** adalah aplikasi web frontend untuk simulasi pembayaran tagihan rutin, biaya kuliah, pulsa, dan paket data. Aplikasi ini dibuat sebagai proyek pembelajaran dengan tampilan modern, sederhana, dan responsif.

> **Penting:** Nuvora hanya menyediakan simulasi transaksi. Aplikasi tidak memproses pembayaran atau uang sungguhan.

## Daftar Isi

- [Tentang Nuvora](#tentang-nuvora)
- [Screenshot Aplikasi](#screenshot-aplikasi)
- [Fokus Desain](#fokus-desain)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Fitur Aplikasi](#fitur-aplikasi)
- [Struktur dan Arsitektur Aplikasi](#struktur-dan-arsitektur-aplikasi)
- [Cara Menjalankan](#cara-menjalankan)
- [Data Uji](#data-uji)
- [Demo Aplikasi](#demo-aplikasi)
- [Pengujian Aplikasi](#pengujian-aplikasi)
- [Library Eksternal](#library-eksternal)
- [Batasan Aplikasi](#batasan-aplikasi)

## Tentang Nuvora

Nuvora menggabungkan beberapa kebutuhan pembayaran dalam satu antarmuka, yaitu pembayaran tagihan, biaya pendidikan, pulsa, dan paket data. Pengguna dapat mencoba alur pengecekan tagihan, memilih layanan, melihat rincian pembayaran, menjalankan simulasi pembayaran, serta melihat riwayat transaksi.

## Screenshot Aplikasi

### Tampilan Desktop

[Dashboard]

<img width="1880" height="941" alt="image" src="https://github.com/user-attachments/assets/efc2a25e-37f4-4856-b68f-a1b080e812a6" />

[Profil Pengguna]

<img width="1882" height="937" alt="image" src="https://github.com/user-attachments/assets/43388801-8e54-4ccf-ac3e-55432b1731d7" />

[Tambah Saldo]

<img width="1911" height="895" alt="image" src="https://github.com/user-attachments/assets/3480adac-51c4-4abc-bed2-28d4f3df0fac" />


[Tagihan - Listrik]

<img width="1908" height="938" alt="image" src="https://github.com/user-attachments/assets/fec9acbf-c749-4370-b7a2-4e7e6533db03" />


[Cek Tagihan]

<img width="1897" height="973" alt="image" src="https://github.com/user-attachments/assets/0a4650e8-bd8a-42b7-b5e0-596240500c90" />

[Konfirmasi Pembayaran]




<img width="677" height="827" alt="image" src="https://github.com/user-attachments/assets/2d687ef1-cc4c-4cd6-afdc-dce7141b2f2f" />

[Metode Pembayaran - QRIS]

<img width="1383" height="702" alt="image" src="https://github.com/user-attachments/assets/a43cd27f-a7e5-4aa1-8747-fd1d917c6653" />

[Riwayat Pembayaran]




<img width="655" height="650" alt="image" src="https://github.com/user-attachments/assets/f0908a75-30d0-49f9-991e-4067671b54a8" />

[Cetak Struk]




<img width="543" height="838" alt="image" src="https://github.com/user-attachments/assets/33ab4e54-5193-4c50-8cce-348d9dbd9f45" />

[Riwayat Transaksi]

<img width="1743" height="957" alt="image" src="https://github.com/user-attachments/assets/f59b6471-9692-4e56-b465-dbaf69fa7b54" />

[Statistik Transaksi]

<img width="1755" height="967" alt="image" src="https://github.com/user-attachments/assets/c680d3c5-f68c-4127-9a28-3228d3ddeddb" />



### Tampilan Mobile

[Dashboard]




<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/4c325224-8c47-4931-8123-fdd3172721f9" />




[Profil Pengguna]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/b60def2f-f508-4319-99e1-5317a9e5ce1b" />

[Tambah Saldo]



<img width="736" height="1600" alt="image" src="https://github.com/user-attachments/assets/f5df81de-50d2-49f9-b9fd-34d053d879f8" />


[Tagihan - SPP]
-> Berdasarkan NIM




<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/78102198-e100-43a2-9040-e236e95e9004" />
<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/8edbc339-aa0a-4fc9-b901-f3fcf06e27aa" />


-> Berdasarkan Kode Tagihan



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/3420a41c-81ae-4499-b2c8-908614a2f173" />






[Cek Pembayaran]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/8a3a6938-62a9-4471-b424-2ce8289384a3" />




[Cek Tagihan]




<img width="736" height="1600" alt="image" src="https://github.com/user-attachments/assets/f86487e5-7d52-49aa-ba68-8664081dafff" />

[Konfirmasi Pembayaran]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/7664ca83-6c53-4131-a045-c0f467aec298" />

[Metode Pembayaran - VA]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/e976a364-5f79-4d02-96d0-396c2176e315" />

[Riwayat Pembayaran]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/3bd5bad3-d333-4cf0-92ed-8ca9513e9646" />

[Cetak Struk]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/1b8651a6-30cf-45f3-9f1b-50bf676cbf66" />

[Riwayat Transaksi]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/ce83ecb3-d50c-4db3-9b62-b03a83cb708a" />

[Statistik Transaksi]



<img width="589" height="1280" alt="image" src="https://github.com/user-attachments/assets/e4c22e2e-ec9c-46d8-b0c5-d539c56baf62" />


## Fokus Desain

Proyek ini menggunakan pendekatan **mobile-first** untuk mengutamakan kenyamanan pengguna perangkat mobile. Navigasi utama ditempatkan di bagian bawah layar agar mudah dijangkau, kartu layanan disusun dalam grid, dan formulir dibuat ringkas. Layout juga dirancang responsif agar tetap nyaman digunakan pada tablet maupun desktop.

Antarmuka menggunakan identitas visual Nuvora dengan warna utama teal, komponen berbentuk kartu, serta pilihan tema terang dan gelap.

## Teknologi yang Digunakan

- **HTML5** — menyusun struktur dan elemen halaman aplikasi.
- **CSS3** — mengatur tampilan, layout, responsivitas, dan tema.
- **JavaScript ES6+** — menangani interaksi pengguna, validasi, dan logika simulasi transaksi.
- **LocalStorage** — menyimpan data tertentu pada browser, seperti riwayat transaksi, status pembayaran SPP, saldo simulasi, dan preferensi tema.
- **Git dan GitHub** — mengelola versi serta menyimpan source code proyek.
- **GitHub Pages** — mempublikasikan aplikasi agar dapat diakses melalui browser.

## Fitur Aplikasi

- **Dashboard:** menampilkan saldo simulasi, akses cepat layanan, informasi, statistik pengeluaran, dan aktivitas terbaru.
- **Pembayaran tagihan:** simulasi pengecekan tagihan PLN, PDAM, internet, serta seminar/event menggunakan data dummy dan validasi input.
- **SPP dan biaya kuliah:** pencarian data berdasarkan NIM, daftar cicilan, pemilihan beberapa cicilan, perhitungan total otomatis, dan penyimpanan status pembayaran.
- **Pulsa dan paket data:** pilihan provider Telkomsel, XL, Indosat, Tri, Smartfren, dan Axis; pilihan nominal pulsa; nominal custom Rp5.000–Rp500.000; serta pilihan paket data.
- **Metode pembayaran simulasi:** Virtual Account (BCA, BNI, Mandiri, dan BRI), QRIS simulasi dengan hitung mundur, serta teller/kasir.
- **Alur pembayaran:** konfirmasi transaksi, instruksi pembayaran, indikator proses, notifikasi, dan bukti transaksi yang dapat dicetak sebagai PDF.
- **Saldo simulasi:** saldo berkurang setelah simulasi pembayaran berhasil.
- **Riwayat transaksi:** menampilkan transaksi yang tersimpan, filter riwayat, dan pengelolaan riwayat.
- **Pusat bantuan/FAQ:** informasi penggunaan layanan dan penjelasan mengenai simulasi.
- **Tampilan responsif:** layout mobile-first, navigasi bawah pada perangkat mobile, dan dukungan mode gelap.

## Struktur dan Arsitektur Aplikasi

Aplikasi menggunakan pendekatan **frontend-only**. Kode dipisahkan ke dalam beberapa file berdasarkan tanggung jawabnya:

- `index.html` — struktur halaman dan elemen antarmuka.
- `styles.css` — desain visual, layout, dan responsive design.
- `data.js` — data dummy layanan, nominal, paket, dan data pengujian.
- `app.js` — logika interaksi, validasi input, simulasi pembayaran, riwayat, dan penyimpanan lokal.

Seluruh logika utama berjalan pada sisi client di browser. Proyek ini tidak menggunakan backend atau database server.

## Cara Menjalankan

### Menjalankan secara lokal

1. Unduh atau clone repository Nuvora.
2. Buka folder proyek.
3. Pastikan file `index.html`, `styles.css`, `data.js`, dan `app.js` berada pada struktur folder yang benar.
4. Buka `index.html` melalui browser. Jika tersedia, kamu juga dapat menggunakan ekstensi server lokal pada editor kode.
5. Pastikan koneksi internet aktif untuk memuat font dan library eksternal melalui CDN.

Tidak diperlukan instalasi package atau konfigurasi backend untuk menjalankan versi frontend ini.

## Data Uji

Gunakan data berikut untuk mencoba fitur simulasi.

### Tagihan PLN

- `123456789012`
- `123456789013`
- `123456789014`
- `123456789015`
- `123456789016`

### Tagihan PDAM

- `880012340001`
- `880012340002`
- `880012340003`

### Tagihan Internet

- `770045670001`
- `770045670002`
- `770045670003`

### Seminar/Event

- `SEM2026A01`
- `WEB2026B02`
- `DEV2026C03`

### NIM

- `202310001001`
- `202310001002`
- `202310001003`

### Contoh Nomor HP untuk Pengujian

- Telkomsel: `081234567890`
- XL: `087812345678`
- Indosat: `085712345678`
- Tri: `089612345678`
- Smartfren: `088812345678`
- Axis: `083812345678`

## Demo Aplikasi

**Link demo:** [Nuvora — GitHub Pages](https://syafaauliya.github.io/No-Ra/)

**Repository:** [UAS-Pemrograman-Web-Nuvora](https://github.com/syafaauliya/No-Ra)

## Video Demo Singkat

** Link Video:** https://youtu.be/opRmqzIn0WQ?si=dQOZfXTv0qxcRRA8

## Pengujian Aplikasi

Berikut skenario pengujian manual yang dapat digunakan untuk memeriksa fungsi aplikasi. Tandai hasil pengujian setelah skenario benar-benar dijalankan.

| No. | Skenario pengujian | Hasil yang diharapkan |
|---:|---|---|
| 1 | Membuka aplikasi dan berpindah menu | Halaman/menu yang dipilih tampil dengan benar. |
| 2 | Memasukkan ID pelanggan yang valid | Data tagihan simulasi ditampilkan jika ID tersedia. |
| 3 | Memasukkan ID pelanggan yang tidak valid | Pesan validasi atau data tidak ditemukan ditampilkan. |
| 4 | Memasukkan NIM yang tersedia | Informasi mahasiswa dan daftar tagihan ditampilkan. |
| 5 | Memilih nominal pulsa atau paket data | Pilihan terpilih dan total pembayaran diperbarui. |
| 6 | Memasukkan nomor HP dengan provider yang tidak sesuai | Aplikasi menampilkan pesan validasi provider. |
| 7 | Menyelesaikan simulasi pembayaran | Transaksi tercatat dan saldo simulasi berkurang sesuai total transaksi. |
| 8 | Memuat ulang halaman | Data yang disimpan di LocalStorage tetap tersedia pada browser yang sama. |
| 9 | Mengganti tema terang dan gelap | Warna antarmuka berubah dan komponen tetap dapat digunakan. |
| 10 | Membuka aplikasi pada ukuran layar berbeda | Layout tetap terbaca dan dapat digunakan pada mobile maupun desktop. |

## Library Eksternal

Aplikasi memuat library eksternal melalui CDN sesuai kebutuhan implementasi:

- **Google Fonts** — memuat keluarga font yang digunakan pada antarmuka.
- **Font Awesome 6** — menyediakan ikon antarmuka.
- **QRCode.js** — menghasilkan QR untuk kebutuhan simulasi.
- **jsPDF** — menghasilkan bukti transaksi dalam format PDF.
- **Chart.js** — menampilkan visualisasi statistik pengeluaran.
- **Tailwind CSS** — tersedia melalui CDN apabila digunakan oleh halaman aplikasi.

QR yang ditampilkan bukan QR pembayaran sungguhan. Virtual Account, kode kasir, dan instruksi pembayaran juga hanya untuk demonstrasi.

## Batasan Aplikasi

Nuvora merupakan proyek frontend untuk pembelajaran dan demonstrasi. Aplikasi tidak terhubung ke bank, PLN, PDAM, operator seluler, maupun sistem kampus. Nomor pelanggan, NIM, saldo, tagihan, Virtual Account, QRIS, kode kasir, dan transaksi yang ditampilkan merupakan data simulasi. **Tidak ada uang sungguhan yang diproses.**

Data yang disimpan melalui `localStorage` hanya tersedia pada browser dan perangkat yang digunakan. Data tidak otomatis tersinkronisasi ke perangkat lain, dan dapat hilang apabila penyimpanan browser dihapus. Karena aplikasi tidak menggunakan backend, data simulasi tidak boleh dianggap sebagai catatan pembayaran resmi.
