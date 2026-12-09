### A. Tujuan Praktikum

Tujuan praktikum pertemuan 9 adalah menyusun component diagram dari class dan package Pertemuan 8 serta objek antarmuka sequence Pertemuan 7, meliputi komponen, provided dan required interface, port, assembly connector, dan dependency.

### B. Dasar Teori

Component diagram menggambarkan bagian perangkat lunak sebagai komponen, layanan yang disediakan dan dibutuhkan, serta ketergantungan antar komponen.

| Unsur | Fungsi |
|---|---|
| Component | Bagian perangkat lunak, diberi stereotype <<component>> |
| Provided interface (bola) | Layanan yang disediakan |
| Required interface (soket) | Layanan yang dibutuhkan |
| Assembly connector | Menghubungkan soket dengan bola |
| Port | Titik interaksi pada batas komponen |
| Dependency | Panah putus-putus dari pemakai ke penyedia |

### C. Hasil Praktikum

Diagram dibuat dalam format draw.io pada folder 04_model_analisis/P09.

1. LAB: komponen Antarmuka Peminjaman, Pengelola Peminjaman, dan Pengelola Peralatan.
   - Layanan Peminjaman: ajukan(), prosesKeputusan(), catatPengembalian().
   - Layanan Peralatan: tambah(), ubah(), hapus(), periksaKetersediaan(), periksaKondisi().
   - Port pada Pengelola Peminjaman dan dua dependency.
2. SIA: komponen Antarmuka Hasil Studi, Pengelola Mahasiswa, dan Pengelola Nilai.
   - Layanan Mahasiswa: tambah(), ubah(), hapus().
   - Layanan Nilai: inputNilai(nilai: int), publikasikan().
   - Port pada Pengelola Nilai dan dua dependency dari Antarmuka Hasil Studi.

### D. Analisis

- Peminjaman dan Pengembalian disatukan karena terikat composition; Peralatan dipisah karena dikelola mandiri.
- Mahasiswa dan Nilai Mata Kuliah dipisah karena tanggung jawabnya berbeda.
- Dependency ke Pengelola Mahasiswa merupakan keputusan desain; sequence P07 tidak memuat pesan ke class Mahasiswa.
- Sequence P07 memanggil periksaKetersediaan() langsung dari :Sistem Peminjaman ke :Peralatan, berbeda dengan susunan component diagram pada jobsheet.
- Class diagram P08 menulis PeriksaKetersediaan(), sedangkan component diagram memakai periksaKetersediaan().
- KHS tidak digambar sebagai komponen. Kalender Akademik masih keputusan terbuka.
- Diagram LAB masih perlu diperbaiki pada stereotype, penulisan nama, dan ekspor PNG.

### E. Kesimpulan

Component diagram mengelompokkan class menjadi bagian perangkat lunak yang saling berhubungan melalui interface. Pengelompokan, nama interface, dan arah dependency perlu disertai alasan yang dapat ditelusuri ke dokumen.
