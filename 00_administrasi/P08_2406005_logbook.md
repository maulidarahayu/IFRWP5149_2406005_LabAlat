# Logbook Praktikum P08 – Class Diagram Desain
Nama : Siti Maulida Rahayu | NIM: 2406005  |  Tanggal: ______

## 1. Alasan multiplisitas
| Ujung relasi | Multiplisitas | Alasan |
|---|---|---|
| Peminjaman → Peralatan | 1 | Tabel 5.1 langkah 1, 2, 6: satu pengajuan memilih satu peralatan. |
| Peralatan → Peminjaman | 0..* | Satu peralatan bisa dipinjam berulang setelah dikembalikan (LAB-UC11). |
| Peminjaman → Pengembalian | 1 | Pengembalian adalah kejadian atas tepat satu peminjaman. |
| Pengembalian → Peminjaman | 0..1 | Dicatat hanya bila status Dipinjam; berakhir Selesai. |
| Nilai MK → Mahasiswa (SIA) | 1 | Satu nilai milik satu mahasiswa. |
| Mahasiswa → Nilai MK (SIA) | 0..* | Satu mahasiswa punya banyak nilai dari mata kuliah yang diambil. |

## 2. Alasan jenis relasi
- **Association** Peminjaman–Peralatan: peralatan hidup mandiri (dilihat di LAB-UC01, dikelola di LAB-UC02 tanpa pengajuan).
- **Composition** Peminjaman◆–Pengembalian: pengembalian tidak bermakna tanpa peminjaman yang dikembalikannya (uji daur hidup).
- **Aggregation**: tidak ada; tidak ada pasangan keseluruhan–bagian longgar pada LAB.
- **Generalization**: tidak ada; generalization aktor/use case Pertemuan 4 tidak disalin menjadi generalization class.

## 3. Pemeriksaan checklist C.4 (LAB dan SIA)
- [x] Class tertelusur ke Tabel 7.2/7.3 P7 (LAB: Peralatan, Peminjaman, Pengembalian; SIA: Mahasiswa, Nilai Mata Kuliah)
- [x] Status Peminjaman 4 nilai, kondisi Peralatan 3 nilai, statusPublikasi 2 nilai
- [x] Method sama dengan label pesan sequence P7
- [x] Atribut private (-), method public (+)
- [x] Association & composition benar jenis dan arahnya
- [x] Multiplisitas lengkap dengan alasan
- [x] Tanpa generalization; Bukti Pengajuan, Laporan Peminjaman, KHS bukan class
- [x] Package LabAlat / Akademik + satu baris responsibility per class
- [ ] Nama file diganti ke NIM sendiri + PNG diekspor dari draw.io

## 4. Catatan revisi (Langkah 6)
| No | Yang diubah | Alasan |
|---|---|---|
| 1 | Diamond composition dipindah ke ujung Peminjaman | Peminjaman adalah keseluruhan |
| 2 | Label relasi dipindah agar tidak menimpa kotak class | Keterbacaan |
| 3 | Atribut Mahasiswa (nim, nama, programStudi) ditandai keputusan desain | Dokumen tidak merinci atribut |
| 4 | nomorPengajuan ditambah pada Peminjaman | Tabel 5.1 langkah 6 (tahap desain) |

> Sesuaikan catatan revisi dengan revisi yang benar-benar kamu lakukan.
