# Monthly Bookkeeping & Bank Reconciliation

![Ringkasan laba rugi November 2026 dan dua angka kontrol](assets/bookkeeping-summary.png)

Simulasi pembukuan satu bulan (1–30 November 2026) untuk usaha jasa kebersihan dan perawatan gedung, dikerjakan di Microsoft Excel: pemeriksaan dokumen, jurnal umum, rekonsiliasi bank, neraca saldo, sampai laporan laba rugi dan laporan posisi keuangan.

> **Catatan penting**
> - Semua nama usaha, pihak, dokumen, dan angka adalah **fiktif** (CV Rawat Gedung, Gresik). Ini latihan mandiri, bukan pengalaman kerja.
> - Kasus latihan (data dan format lembar kerja) disiapkan dengan bantuan AI. Pemeriksaan dokumen, jurnal, rekonsiliasi, dan laporan dikerjakan sendiri.

## Hasil

Semua angka berikut ditarik dari workbook dan cocok dengan angka kontrol yang ditetapkan di awal.

| Pemeriksaan | Hasil |
|---|---|
| Dokumen transaksi diperiksa | 25 dokumen, 4 bermasalah |
| Jurnal disusun | 32 jurnal (D01–D25 tanpa duplikat, 4 jurnal penyesuaian, 4 jurnal rekonsiliasi) |
| Total debit jurnal D01–D25 | Rp98.005.000 |
| Saldo bank setelah disesuaikan | Rp50.527.000 (selisih rekonsiliasi Rp0) |
| Total pendapatan | Rp36.940.000 |
| Total beban | Rp26.188.000 |
| **Laba bersih** | **Rp10.752.000** |
| Total aset | Rp104.922.000 |
| Total liabilitas + ekuitas | Rp104.922.000 (selisih Rp0) |

## Skenario dan aturan pencatatan

- Basis akrual: pendapatan dan beban dicatat saat terjadi, bukan saat uang berpindah.
- Usaha bukan PKP, jadi tanpa PPN. Hanya pajak bunga di rekening koran yang dicatat.
- Barang habis pakai dicatat ke akun Perlengkapan saat dibeli.
- Aset tetap yang dibeli setelah tanggal 15 mulai disusutkan bulan berikutnya.
- Jika yang dibayar lebih kecil dari tagihan, sisanya menjadi utang.
- Saldo awal (1 November): Kas Kecil Rp2.500.000, Bank Rp45.000.000, Piutang Rp8.000.000, Perlengkapan Rp3.000.000, Sewa Dibayar di Muka Rp12.000.000, Peralatan Rp36.000.000, Akumulasi Penyusutan Rp6.000.000, Utang Usaha Rp5.500.000, Modal Rp95.000.000.

## Alur kerja

1. **Pemeriksaan dokumen** (sheet `Dokumen`, `Cek Dokumen`): setiap dokumen diberi status Lengkap, Kurang, Tidak cocok, atau Duplikat, lengkap dengan temuan dan tindak lanjut.
2. **Jurnal umum** (sheet `Jurnal`): dokumen D01–D25 dijurnal, dengan nama akun otomatis lewat `VLOOKUP` dan pemeriksaan debit = kredit.
3. **Buku besar bank dan rekonsiliasi** (sheet `BB Bank`, `Rekonsiliasi`): setiap baris dicocokkan dengan `Rekening Koran`.
4. **Jurnal hasil rekonsiliasi dan penyesuaian** (RK1–RK4, AJ1–AJ4).
5. **Neraca saldo** (sheet `Neraca Saldo`): mutasi ditarik dengan `SUMIFS` dari tabel jurnal.
6. **Laporan** (sheet `Laporan`): laba rugi, posisi keuangan, dan catatan singkat.

## Temuan pemeriksaan dokumen

| Ref | Dokumen | Status | Temuan | Penanganan |
|---|---|---|---|---|
| D08 | Nota pembelian Rp425.000 | Kurang | Nota tidak bernomor | Tetap dijurnal; minta nota bernomor atau konfirmasi ke toko |
| D15 | Tagihan PLN-1126 | Tidak cocok | Tagihan Rp1.850.000, dibayar Rp1.580.000 | Sisa Rp270.000 dicatat sebagai utang; konfirmasi ke PLN |
| D17 | Faktur PC-2210 | Duplikat | Nomor faktur, pihak, dan nilai sama dengan D10 | Tidak dijurnal; pastikan hanya dibayar sekali |
| D21 | Memo pemilik MM-261 (Rp2.000.000) | Kurang | Tidak ada bukti bayar | Dicatat sebagai Prive; konfirmasi bukti ke pemilik |

## Rekonsiliasi bank per 30 November 2026

| Sisi bank | Jumlah | Sisi buku | Jumlah |
|---|---:|---|---:|
| Saldo rekening koran | 47.127.000 | Saldo buku sebelum penyesuaian | 47.520.000 |
| + Setoran dalam perjalanan (D24) | 6.000.000 | + Penerimaan belum dicatat (RK4) | 3.000.000 |
| − Cek belum cair (D23) | 2.600.000 | + Bunga jasa giro (RK2) | 40.000 |
| | | − Biaya administrasi (RK1) | 25.000 |
| | | − Pajak bunga (RK3) | 8.000 |
| **Saldo setelah disesuaikan** | **50.527.000** | **Saldo setelah disesuaikan** | **50.527.000** |

Selisih antara kedua sisi: **Rp0**. Selisih karena waktu (D23, D24) menyesuaikan sisi bank, sedangkan transaksi yang belum dicatat (RK1–RK4) menyesuaikan sisi buku.

## Jurnal penyesuaian 30 November

| Ref | Penyesuaian | Perhitungan | Jumlah |
|---|---|---|---:|
| AJ1 | Beban Sewa | Rp12.000.000 ÷ 12 bulan | 1.000.000 |
| AJ2 | Beban Penyusutan Peralatan | Rp36.000.000 ÷ 48 bulan (garis lurus, tanpa nilai sisa) | 750.000 |
| AJ3 | Beban Perlengkapan | Saldo awal 3.000.000 + pembelian 4.855.000 − sisa fisik 1.800.000 | 6.055.000 |
| AJ4 | Beban Gaji (lembur belum dibayar) | Memo penyesuaian | 900.000 |

Mesin vacuum cleaner (D18, dibeli 23 November) tidak disusutkan bulan ini sesuai aturan tanggal 15.

## Ringkasan laporan

**Laba rugi, November 2026**

| Akun | Jumlah |
|---|---:|
| Pendapatan jasa | 36.900.000 |
| Pendapatan bunga | 40.000 |
| **Total pendapatan** | **36.940.000** |
| Beban gaji | 14.900.000 |
| Beban perlengkapan | 6.055.000 |
| Beban listrik dan internet | 2.300.000 |
| Beban sewa | 1.000.000 |
| Beban transportasi dan kendaraan | 925.000 |
| Beban penyusutan | 750.000 |
| Beban lain-lain | 225.000 |
| Beban administrasi bank | 25.000 |
| Beban pajak bunga | 8.000 |
| **Total beban** | **26.188.000** |
| **Laba bersih** | **10.752.000** |

**Posisi keuangan, 30 November 2026**

| Aset | Jumlah | Liabilitas dan ekuitas | Jumlah |
|---|---:|---|---:|
| Kas kecil | 3.745.000 | Utang usaha | 270.000 |
| Bank | 50.527.000 | Utang gaji | 900.000 |
| Piutang usaha | 4.400.000 | Modal pemilik | 95.000.000 |
| Perlengkapan | 1.800.000 | Laba bersih | 10.752.000 |
| Sewa dibayar di muka | 11.000.000 | Prive | (2.000.000) |
| Peralatan | 40.200.000 | | |
| Akumulasi penyusutan | (6.750.000) | | |
| **Total aset** | **104.922.000** | **Total liabilitas dan ekuitas** | **104.922.000** |

Piutang akhir Rp4.400.000 adalah sisa tagihan INV-103 kepada PT Gamma Contoh. Utang usaha akhir Rp270.000 adalah sisa tagihan listrik.

## Keterbatasan

- Kasus ini simulasi satu bulan dengan 25 dokumen. Tidak mencakup pajak penghasilan, PPN, atau pembukuan multi-periode.
- Laporan mengacu pada format sederhana SAK EMKM, bukan laporan yang diaudit.
- Dokumen fiktif tidak memiliki bukti fisik, jadi pemeriksaan dokumen hanya menilai kelengkapan, kesesuaian nominal, dan duplikasi.

## Isi repository

```
README.md
Latihan Pembukuan November 2026.xlsx   Workbook final (11 sheet, termasuk 1 sheet tersembunyi untuk dropdown)
assets/bookkeeping-summary.png         Gambar ringkasan untuk README
```

## Tools

Microsoft Excel: `VLOOKUP`, `SUMIFS`, Excel Table, data validation (dropdown cara bayar, bukti bayar, dan YA/TIDAK), dan pemeriksaan keseimbangan debit-kredit.

## Penulis

Mochamad Davit Firmansah, Mathematics (ITS).
