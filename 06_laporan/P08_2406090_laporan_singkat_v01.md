### A. Tujuan Praktikum

Tujuan praktikum pertemuan 8 adalah menyusun class diagram desain berdasarkan kebutuhan, skenario use case, dan sequence diagram, meliputi class, atribut, method, visibility, relasi, multiplisitas, package, dan tanggung jawab class.

### B. Dasar Teori

Class diagram desain menggambarkan class yang membangun sistem, data dan perilaku tiap class, serta hubungan antar class.

| Unsur | Fungsi |
|---|---|
| Visibility | Hak akses; atribut private (-), method public (+) |
| Association | Hubungan antar class yang daur hidupnya mandiri |
| Composition | Bagian tidak bermakna tanpa keseluruhannya |
| Multiplisitas | Jumlah objek pada setiap ujung relasi |
| Enumeration | Daftar nilai tetap |
| Package | Pengelompokan class yang berkaitan |

### C. Hasil Praktikum

Diagram dibuat dalam format draw.io pada folder 04_model_analisis/P08.

1. LAB (package LabAlat): class Peralatan, Peminjaman, dan Pengembalian, dikerjakan dalam tiga tahap.
   - Association Peminjaman - Peralatan: 0..* di ujung Peminjaman dan 1 di ujung Peralatan.
   - Composition Peminjaman - Pengembalian: 1 di ujung Peminjaman dan 0..1 di ujung Pengembalian.
2. SIA (package Akademik): class Mahasiswa dan Nilai Mata Kuliah.
   - Association "nilai milik mahasiswa": 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah.

### D. Analisis

- Pengembalian memakai composition karena tidak bermakna tanpa peminjaman. Peralatan memakai association karena tetap ada tanpa peminjaman.
- Kasus LAB tidak memiliki aggregation maupun generalization class.
- KHS tidak dibuat sebagai class karena merupakan keluaran sistem. Kalender Akademik masih keputusan terbuka.
- Status "Disetujui" pada P05 dan P07 berbeda dengan empat status P08; class diagram memakai ketentuan P08.
- Class diagram P07 LAB kosong, sehingga konsistensi multiplisitas dengan keputusan P07 belum dapat diverifikasi.
- Rincian atribut Mahasiswa belum ditetapkan, sehingga dataMahasiswa dipakai sebagai penampung.

### E. Kesimpulan

Class diagram desain menghubungkan skenario dan sequence diagram dengan struktur sistem. Pemilihan relasi dan multiplisitas perlu disertai alasan yang dapat ditelusuri ke dokumen, dan perbedaan antar dokumen perlu dicatat.
