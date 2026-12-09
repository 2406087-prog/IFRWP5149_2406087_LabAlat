Review Jobsheet Praktikum Pertemuan 9 — Component Diagram
Mata Kuliah / Praktikum: IFRWP5149 — Praktikum Analisis dan Desain Berorientasi Objek
NIM: 2406087
Topik: Component Diagram: Dari Class dan Package ke Komponen Perangkat Lunak (OMG UML 2.5.1)

1. Ringkasan Pemahaman & Kaidah Utama Jobsheet

Penurunan Komponen dari Dokumen Acuan: Component diagram diturunkan dari package dan class diagram Pertemuan 8, objek antarmuka sequence diagram Pertemuan 7, serta rujukan tanggung jawab skenario Pertemuan 5 tanpa mengarang class, method, fungsi, atau atribut baru.

Notasi & Konektor (OMG UML 2.5.1):

Komponen ditulis dengan stereotype <<component>>, nama komponen, ikon komponen di kanan atas, serta isi class / sumber dokumen dan package.

Provided interface digambar sebagai bola (lingkaran kecil) pada sisi komponen penyedia; required interface digambar sebagai soket (setengah lingkaran) pada sisi komponen pemakai dengan nama interface yang sama persis.

Assembly connector menghubungkan soket required interface ke bola provided interface pasangannya tanpa soket yang menggantung.

Port digambar sebagai kotak kecil pada batas komponen pada titik interaksi interface yang dilaluinya.

Dependency digambar terpisah sebagai garis panah putus-putus berlabel <<dependency>> dengan arah panah dari komponen pemakai ke komponen penyedia.

Unsur yang Tidak Digambar: Dokumen keluaran hasil baca/cetak (Bukti Pengajuan, Laporan Peminjaman, dan KHS) bukan komponen. Kalender Akademik tetap keputusan terbuka dan tidak digambar sebagai komponen pada tugas SIA. <<artifact>>, <<manifest>>, dan delegation connector juga tidak digambar pada diagram final pertemuan ini.

2. Checklist Verifikasi Penilaian :
Setiap komponen tertelusur ke package dan class Pertemuan 8 atau
objek antarmuka sequence Pertemuan 7, tanpa fungsi baru yang
dikarang (Indikator 9.1).
✓ Setiap komponen ditulis dengan stereotype <<component>>, nama
komponen, ikon komponen, dan isi class atau sumber dokumennya
(Indikator 9.1).
✓ Pengelompokan class ke dalam komponen mempunyai alasan tertulis
yang tertelusur ke tanggung jawab class pada dokumen (Indikator 9.1).
✓ Provided interface digambar sebagai bola dan required interface
sebagai soket, dengan nama interface yang sama persis pada
pasangan kebutuhan dan penyediaannya (Indikator 9.1).
✓ Operasi setiap interface sama persis dengan nama method class
Pertemuan 8, termasuk parameter inputNilai(nilai: int) pada tugas SIA
(Indikator 9.1).
Institut Teknologi Garut S1 Teknik Informatika
Praktikum Analisis dan Desain Berorientasi Objek | 159
✓ Assembly connector menghubungkan setiap soket ke bola
pasangannya, dan tidak ada soket yang menggantung tanpa penyedia
(Indikator 9.2).
✓ Dependency digambar putus-putus berlabel <<dependency>> dari
komponen pemakai ke komponen penyedia, dengan alasan tertulis
untuk setiap dependensi (Indikator 9.2).
✓ Port digambar sebagai kotak kecil pada batas komponen penyedia
utama dan dilalui garis interface yang bersangkutan (Indikator 9.2).
✓ Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar
sebagai komponen, dan Kalender Akademik tidak digambar sebagai
komponen pada tugas SIA (Indikator 9.1).
✓ Artifact, manifestation, dan delegation connector tidak digambar pada
diagram final pertemuan ini (Indikator 9.1 dan 9.2).
✓ Nama berkas dan folder penyimpanan sesuai pola P09, dan ekspor
PNG menyertai setiap berkas .drawio.