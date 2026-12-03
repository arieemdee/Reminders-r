# Panduan Pengguna Pengingat Masa Aktif

Panduan ini menjelaskan cara menjalankan dan memakai Pengingat Masa Aktif untuk
mencatat tanggal kedaluwarsa nomor ponsel/SIM, STNK, PBB, domain, VPN, dan
keperluan lain.

## 1. Tentang aplikasi

Aplikasi ini menyimpan daftar pengingat pada komputer dan menampilkan sisa hari
menuju tanggal yang Anda masukkan. Nama dan jenis layanan bebas diisi sendiri.
Aplikasi **tidak** membayar tagihan, memperpanjang layanan, memeriksa tanggal ke
penyedia layanan, atau menghitung pajak. Pastikan tanggal yang dimasukkan benar
dan tetap periksa informasi resmi dari penyedia layanan.

Aplikasi berjalan sebagai server web lokal. Pengingat otomatis hanya berjalan
selama proses aplikasi aktif dan komputer menyala. Jika komputer mati atau
aplikasi ditutup, pengingat tidak berjalan selama waktu tersebut.

## 2. Menjalankan aplikasi

1. install
2. Open Reminders di destop

### Memilih port dan lokasi data

Secara default, server memakai port `3000`

## 3. Pertama kali dan keamanan

1. Klik **Pengaturan**.
2. Pastikan **Wajib login dengan PIN** aktif.
3. PIN bawaan adalah `123456`. Segera pilih **Ubah PIN**, masukkan PIN lama,
   lalu PIN baru 4–12 angka dua kali.
4. Jangan menonaktifkan login jika komputer digunakan bersama orang lain.

PIN melindungi akses melalui antarmuka aplikasi, tetapi **bukan enkripsi data**.
Berkas data di komputer tetap dapat dibaca oleh akun sistem yang memiliki akses
ke folder tersebut. Jangan membagikan folder data atau file cadangan yang berisi
nomor, alamat, atau informasi pribadi.

Server hanya mendengarkan pada komputer lokal (`127.0.0.1`). Jangan
mempublikasikannya melalui reverse proxy, tunnel, atau jaringan publik tanpa
memahami dan menambahkan perlindungan yang sesuai.

## 4. Melihat dan mencari pengingat

Halaman utama menampilkan nama, tanggal berakhir, sisa hari, durasi bawaan, dan
status pengingat. Warna status membantu mengenali tanggal yang dekat atau
terlewati. Badge status berkedip sangat halus jika masa aktif berakhir hari ini
atau sudah lewat; animasi ini tidak aktif jika perangkat mengatur pengurangan
gerakan. Kolom **Cari nama / nomor** mencari berdasarkan nama; pilihan
**Tampilkan** menyaring daftar menjadi:

- **Semua pengingat**
- **Sisa 7 hari atau kurang**
- **Pengingat sedang ditunda**
- **Pengingat dimatikan**
- **Belum diperbarui 30 hari / belum tercatat**

Data lama yang tidak memiliki catatan waktu perubahan akan masuk filter terakhir
sampai datanya diperbarui.

## 5. Menambah, mengubah, dan menghapus

### Menambah

1. Klik **+ Tambah Pengingat**.
2. Isi **Nama / Nomor** dengan label yang mudah dikenali, misalnya
   `SIM A - Budi`, `PBB Rumah`, atau `domaincontoh.id`.
3. Pilih **Tanggal masa aktif berakhir**.
4. Isi **Durasi bawaan isi pulsa (hari)**. Nilai ini menjadi pilihan awal saat
   memakai tombol **Sudah isi**; bukan perkiraan otomatis untuk layanan lain.
5. Klik **Simpan**.

Nama maksimal 50 karakter. Tanggal harus valid. Durasi harus bilangan bulat
antara 1 dan 3650 hari.

### Mengubah

Klik ikon edit pada kartu, ubah nama, tanggal, atau durasi, lalu klik **Simpan**.
Jika tanggal berakhir berubah, status tunda atau senyap sebelumnya direset.

### Menghapus

Klik ikon hapus pada kartu dan konfirmasi. Menghapus data tidak dapat dibatalkan
kecuali Anda memiliki file cadangan.

## 6. Mencatat perpanjangan/isi pulsa

Klik **Sudah isi** pada kartu. Fitur ini juga dapat dipakai untuk mencatat
perpanjangan layanan lain dengan mengisi jumlah hari secara manual.

1. Pilih jumlah hari cepat atau masukkan angka sendiri (1–3650).
2. Isi nominal rupiah jika ingin memasukkannya ke ringkasan pengeluaran; nominal
   boleh dikosongkan.
3. Pilih cara menghitung tanggal baru:
   - **Hitung mulai hari ini**: tanggal hari ini ditambah jumlah hari.
   - **Tambahkan ke tanggal berakhir saat ini**: tersedia jika tanggal yang ada
     masih di masa depan; jumlah hari ditambahkan ke tanggal tersebut.
4. Periksa pratinjau tanggal, lalu klik **Perpanjang**.

Tanggal transaksi dicatat otomatis sebagai hari ini. Tanggal masa aktif baru,
durasi, nominal (jika diisi), dan tanggal transaksi masuk ke **Riwayat** pada
kartu. Untuk layanan yang tanggal akhirnya tidak mengikuti penambahan hari
seperti pulsa, ubah tanggal secara manual dengan fitur edit.

## 7. Mengatur pengingat

Klik **Pengingat** pada kartu:

- **Tunda 1/3/7 hari** menghentikan pengingat sementara; pengingat aktif kembali
  otomatis setelah masa tunda lewat.
- **Jangan ingatkan lagi** mematikan pengingat untuk periode tanggal aktif saat
  ini.
- **Aktifkan pengingat lagi** membatalkan tunda atau status senyap.

Pengingat senyap akan aktif kembali saat masa aktif diperbarui lewat **Sudah
isi** atau saat tanggal diganti melalui edit.

## 8. Suara dan notifikasi WhatsApp

### Suara di komputer

Di **Pengaturan**, aktifkan **Bunyikan suara peringatan saat masa aktif tinggal
1 hari**. Pemeriksaan dilakukan saat aplikasi dimulai dan setiap hari sekitar
pukul 08.00 WIB. Pemutaran suara didukung di Windows dan memerlukan file
`peringatan.wav` di folder data aplikasi. Tanpa file tersebut, suara tidak
tersedia. Suara lokal tidak menggantikan pemeriksaan tanggal secara manual.

### WhatsApp

Notifikasi WhatsApp memerlukan layanan/gateway WhatsApp terpisah yang menyediakan
endpoint `POST /send-message` dan menerima JSON `number` serta `message`.
Masukkan alamat server gateway dan nomor tujuan di **Pengaturan**, aktifkan
notifikasi, lalu gunakan **Kirim tes**. Simpan pengaturan setelah tes.

Jika aktif, aplikasi mengirim satu pesan per hari setelah pengiriman berhasil.
Pesan berisi pengingat aktif yang masa berlakunya 7 hari atau kurang, termasuk
yang sudah lewat. Pengiriman diperiksa saat aplikasi mulai dan berkala antara
pukul 08.00–20.00 WIB; jika gateway gagal, aplikasi mencoba lagi pada
pemeriksaan berikutnya. Pengingat yang ditunda atau dimatikan tidak ikut
dikirim.

Gunakan hanya alamat gateway yang Anda percaya. Pesan tes menghubungi server
yang dikonfigurasi dan dapat mengirim pesan nyata ke nomor tujuan.

## 9. Riwayat dan ringkasan pengeluaran

Klik **Riwayat** pada suatu kartu untuk melihat transaksi pada nomor tersebut.
Klik **Pengeluaran** di bagian atas halaman untuk memilih bulan dan melihat
total nominal serta rincian per nomor. Transaksi tanpa nominal tetap dihitung
sebagai transaksi, tetapi tidak menambah total rupiah.

Ekspor CSV hanya berisi data pengingat utama (nama, tanggal aktif, dan durasi),
bukan riwayat transaksi. Gunakan cadangan JSON jika ingin memindahkan atau
memulihkan riwayat.

## 10. Cadangan, ekspor, dan pemulihan

Klik **Cadangan**:

- **Unduh cadangan** mengunduh file JSON untuk pemulihan penuh data pengingat
  beserta riwayat.
- **Ekspor CSV (Excel)** mengunduh data utama dalam format CSV.
- Aplikasi menyimpan satu snapshot otomatis terbaru setiap 24 jam di
  `backup\otomatis\pengingat-pulsa-terbaru.json`.
- Sebelum impor, aplikasi membuat cadangan lokal dari data saat ini (jika ada)
  di folder `backup`. Hingga 20 file cadangan impor disimpan.

Untuk memulihkan atau mengimpor, pilih file JSON/CSV dan lakukan pratinjau:

1. Pilih **Gabungkan** untuk menambah data baru dan memperbarui data yang
   namanya sama. Pencocokan nama tidak membedakan huruf besar/kecil.
2. Pilih **Ganti semua data** untuk mengganti seluruh daftar dengan isi file.
   Pastikan file benar sebelum melanjutkan.
3. Periksa jumlah data valid, baris yang dilewati, dan pratinjau.
4. Klik **Terapkan** hanya jika hasilnya sesuai.

CSV harus memiliki kolom nama dan tanggal aktif. Kolom yang disarankan:
`nama`, `tanggalAktif`, `durasiHari`. Pemisah koma atau titik koma didukung;
tanggal dapat berupa `2026-12-31` atau `31/12/2026`. Durasi boleh kosong dan
akan memakai 30 hari. Maksimal 5000 baris dapat diimpor sekaligus.

Simpan salinan unduhan cadangan secara berkala di media lain yang aman. Snapshot
otomatis hanya satu file terbaru dan tidak menggantikan cadangan terpisah.

## 11. Berkas data

Berkas utama dan runtime biasanya berada pada folder proyek atau folder yang
ditentukan oleh `APP_DATA_DIR`:

- `dataPulsa.json`: data pengingat dan riwayat isi.
- `pengaturan.json`: konfigurasi, termasuk PIN.
- `statusNotif.json`: tanggal pengiriman WhatsApp terakhir.
- `backup\`: cadangan sebelum impor dan snapshot otomatis.
- `peringatan.wav`: file suara opsional.

Jangan mengedit file JSON saat aplikasi sedang berjalan. Sebelum mengubah atau
memindahkan berkas secara manual, hentikan aplikasi dan buat salinan terlebih
dahulu.

## 12. Pemecahan masalah

- **Browser tidak terbuka:** salin alamat yang dicetak di terminal. Pengaturan
  buka browser berlaku pada startup berikutnya; `NO_BROWSER=1` menonaktifkan
  pembukaan otomatis untuk proses itu.
- **Port sudah dipakai:** hentikan instance aplikasi yang lama atau ubah port
  melalui `PORT` atau `server.port` pada `pengaturan.json`.
- **PIN bawaan tidak diterima / PIN terlupa:** setelah beberapa percobaan salah,
  login dikunci sementara. Jika PIN benar-benar terlupa, hentikan aplikasi dan
  minta bantuan orang tepercaya untuk mengubah `keamanan.pin` pada
  `pengaturan.json`; perubahan manual dilakukan dengan aplikasi berhenti.
- **Data tidak muncul:** pastikan aplikasi memakai folder data yang benar
  (`APP_DATA_DIR`) dan `dataPulsa.json` valid. Pulihkan dari cadangan JSON jika
  diperlukan.
- **WhatsApp gagal:** pastikan gateway aktif, alamat dan nomor benar, endpoint
  `/send-message` didukung, dan komputer dapat menghubungi gateway. Periksa
  pesan kesalahan pada aplikasi atau terminal.
- **Tidak ada suara:** pastikan Windows, suara di pengaturan, dan file
  `peringatan.wav` di folder data tersedia; suara hanya diputar ketika sisa
  masa aktif tepat satu hari pada waktu pemeriksaan.

---

Panduan ini mengikuti perilaku aplikasi versi saat ini. Tampilan atau langkah
dapat berubah pada versi berikutnya.
