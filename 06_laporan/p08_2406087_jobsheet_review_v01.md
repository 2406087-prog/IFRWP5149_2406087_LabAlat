# LAPORAN REVIEW JOBSHEET PERTEMUAN 8 (MODUL 8)
**Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)  
**NIM:** 2406087  
**Materi:** Class Diagram Desain: Dari Kebutuhan dan Skenario ke Model Desain  

## 1. Ringkasan Pelaksanaan Praktikum
Pada Pertemuan 8 (baris Pertemuan 9 pada RPS Modul 8), model domain ditingkatkan menjadi **Class Diagram Desain** lengkap dengan notasi OMG UML 2.5.1:
- **Studi Kasus LAB (`Package: LabAlat`):** Memetakan class `Peralatan`, `Peminjaman` (dengan penambahan atribut desain `- nomorPengajuan: String` dari Tabel 5.1 langkah 6), dan `Pengembalian`, dilengkapi enumerasi `StatusPeminjaman` dan `KondisiPeralatan`, relasi *Association* (`0..*` ke `1`), serta relasi *Composition* (`1` ke `0..1`).
- **Tugas SIA (`Package: Akademik`):** Memetakan class `Mahasiswa` dan `Nilai Mata Kuliah`, enumerasi `StatusPublikasi` (`Belum Terpublikasi`, `Terpublikasi`), serta relasi *Association* `nilai milik mahasiswa` (`0..*` ke `1`).

## 2. Verifikasi Checklist Pertemuan 8 (Bagian C.4)
- [x] **Keterlusuran Class & Method:** Seluruh nama class dan method sama persis dengan tabel skenario dan label pesan Sequence Diagram Pertemuan 7.
- [x] **Notasi Tipe & Visibility:** Seluruh atribut ditulis private (`-`) dengan tipe data (`String`, `boolean`, `Date`, `int`, dan `enumeration`), sedangkan seluruh method ditulis public (`+`) dengan parameter dan tipe kembalian (`void`, `boolean`, `KondisiPeralatan`).
- [x] **Relasi & Uji Daur Hidup:** Association dan Composition beserta multiplisitasnya telah dilengkapi alasan tertulis; Aggregation dan Generalization tidak dipaksakan karena tidak relevan pada domain kasus.
- [x] **Larangan Class Dokumen Keluaran:** `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai kotak class; `Kalender Akademik` tetap dicatat sebagai keputusan terbuka.
- [x] **Package & Struktur Berkas:** Seluruh class berada dalam package `LabAlat` dan `Akademik` disertai satu baris *responsibility*, dan berkas `.drawio` beserta `.png` tersimpan rapi di `04_model_analisis/P08/LAB` dan `04_model_analisis/P08/SIA`.