### A. Tujuan Praktikum

Tujuan praktikum pertemuan 10 adalah menyusun deployment diagram dari komponen Pertemuan 9, meliputi node, execution environment, artifact, manifestation, deployment relation, dan communication path.

### B. Dasar Teori

Deployment diagram menunjukkan lingkungan implementasi: komponen dijalankan di mana, dalam bentuk artifact apa, dan node mana yang harus saling bertukar pesan.

| Unsur | Fungsi |
|---|---|
| Node | Sumber daya komputasi tempat artifact ditempatkan |
| Device | Node perangkat keras, stereotype <<device>> |
| Execution environment | Lingkungan perangkat lunak di dalam node |
| Artifact | Berkas hasil implementasi |
| Manifestation | Panah <<manifest>> dari artifact ke komponen |
| Deployment relation | Panah <<deploy>> dari artifact ke node |
| Communication path | Garis penghubung antar node |

### C. Hasil Praktikum

Diagram dibuat dalam format draw.io pada folder 04_model_analisis/P10.

1. LAB: Perangkat Pengguna, Server Aplikasi (dengan Lingkungan Eksekusi Aplikasi), dan Server Basis Data sebagai contoh keputusan desain.
   - Artifact: Antarmuka Peminjaman, Layanan Peminjaman, Layanan Peralatan, dan Basis Data LabAlat.
2. SIA: Perangkat Pengguna dan Server Aplikasi.
   - Artifact: Antarmuka Hasil Studi, Layanan Mahasiswa, dan Layanan Nilai, masing-masing bermanifestasi ke satu komponen P9.
   - Satu communication path dari Perangkat Pengguna ke Server Aplikasi.

### D. Analisis

- Node pemakai diturunkan dari komponen antarmuka, node penyedia dari komponen pengelola.
- Dokumen tidak menetapkan penyimpanan persisten, sehingga node basis data pada LAB hanya contoh keputusan desain dan tidak digambar pada SIA.
- Nama node, nama artifact, dan topologi adalah keputusan desain; protokol tidak ditulis.
- KHS bukan artifact. Kalender Akademik tetap keputusan terbuka.
- Diagram P9 LAB milikku masih perlu diperbaiki (stereotype dan penulisan nama) agar konsisten dengan komponen yang ditempatkan.

### E. Kesimpulan

Deployment diagram menempatkan komponen Pertemuan 9 pada lingkungan implementasi. Penempatan dan nama perlu disertai alasan tertulis, dan keputusan yang tidak ditetapkan dokumen perlu ditandai sebagai keputusan desain.
