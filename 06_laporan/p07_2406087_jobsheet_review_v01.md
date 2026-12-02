# LAPORAN REVIEW JOBSHEET PERTEMUAN 7
**Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)  
**NIM:** 2406087  
**Materi:** Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class  

## 1. Ringkasan Pelaksanaan Praktikum
Pada Pertemuan 7, dilakukan pemodelan interaksi objek ke dalam Sequence Diagram berdasarkan urutan langkah tabel skenario Pertemuan 5 dan daftar method pada kandidat class:
- **Studi Kasus LAB:** Menyusun sequence diagram untuk `LAB-UC03 Ajukan Peminjaman` (menggunakan fragmen `ref` untuk `LAB-UC04`, dua fragmen `alt`, pesan balasan, dan fragmen `opt` untuk `LAB-UC05`), `LAB-UC11 Catat Pengembalian Peralatan` (menggunakan fragmen `ref` `LAB-UC12`), serta tugas mandiri `LAB-UC06 Proses Keputusan Peminjaman`.
- **Tugas SIA:** Menyusun alur terpadu dari `SIA-UC08 Input Nilai Mata Kuliah` hingga `SIA-UC09 Lihat KHS` dengan melibatkan aktor `Dosen`, `Admin Akademik`, dan `Mahasiswa`, objek antarmuka `:Sistem Hasil Studi`, serta objek domain `:Nilai Mata Kuliah`.

## 2. Verifikasi Checklist Pertemuan 7 (Bagian C.4)
- [x] **Keterlusuran Lifeline & Aktor:** Seluruh lifeline objek (`:Peralatan`, `:Peminjaman`, `:Pengembalian`, `:Nilai Mata Kuliah`) memakai tanda titik dua dan sesuai dengan nama kandidat class; aktor sesuai dengan baris Aktor tabel skenario.
- [x] **Konsistensi Method:** Seluruh panggilan method (`periksaKetersediaan()`, `periksaKondisi()`, `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `inputNilai()`, `publikasikan()`) sesuai dengan kompartemen method class tujuan.
- [x] **Penggunaan Fragmen & Pesan:** Fragmen `ref`, `alt` (dua operand ber-guard), dan `opt` (dengan condition & extension point) telah terpasang sesuai aturan UML 2.5.1.
- [x] **Larangan Dokumen Keluaran:** `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai lifeline, melainkan sebagai pesan hasil kepada aktor.