# Phase 1 : Strukturisasi Informal
## Layer Database
1. Sediakan Entitas :
	1. Inventaris { Id, Nama Barang, Stock, Lokasi Terseimpan, Distribusi }
	2. Akun { Id, Nama }
	3. Pelanggan 
	4. user

## Layer Dynamic Data
1. File MOC akan dibuat menyesuaikan banyak Relasi data
2. Membuat Folder Archive dengan SubFolder
	1. Arsip Harian 
		1. MOC_DokumenHarian.json 
			1. Id
			2. Lampiran Id
			3. Path
			4. FileName
			5. FileSyze
			6. timestamp
		2. 
	2. Arsip Bulanan
		1. MOC_DokumenBulanan.json
		2. QEC_Bulanan.json
		3. QEC_Semester1.json
		4. QEC_Semester2.json
	3. Arsip Tahunan
		1. MOC_LampiranDokumen_Semester1.json
		2. MOC_LampiranDokumen_Semester2.json
	4. Arsip Lampiran
	
3. Identifikasi Dokumen 
	1. Faktur Pembelian 
		1. Lampiran Bukti Dokumen
		2. Detail dari Lampiran
	2. Detail pengiriman
		1. Lampiran Bukti Dokumen
		2. Detail dari Lampiran
	3. Dokumen Pembelian 
		1. Lampiran Bukti Dokumen 
		2. Detail dari Lampiran
	4. Dokumen Penjualan
		1. Dokumen Lampiran Penjuualan
		2. Dokumen Penjualan Item
		3. Lampiran bukti Dokumen
	5. Dokumen Pengiriman
		1. Lampiran Dokumen Penjualan
		2. lampiran Bukti Dokumen 
	6. Tabel Chart Of account
		1. Struktur :
			1. Id
			2. Kode
			3. Nama
			4. Kelompok
			5. Golongan
			6. Tipe
			7. Deskripsi
			8. isActive
			9. created by
			10. created at
			11. updated at
	7. Inventaris
		1. Asset
	8. Gudang
	9. Riwayat Gaji
	10. Detail Tagihan
	11. Transaksi
		1. Bukti Transaksi
	12. Detail Pelanggan

Logika Dasar
1. Dokumen MOC berfungsi sebagai Dokumen yang membentuk dan menyimpan Relasi antar dokumen
2. Dokumen QEC berfungsi sebagai Context provider, melakukan Dekomposisi dari MOC dengan menyediakan struktur program Question, Evidence, Logic

Ringkasan 
1. Dari Dokumen ini bisa dilihat banyak dokumen yang umumnya di kegiatan harian, bulanan dan tahunan
2. Untuk itu sebagian Entitas akan diubah ke json
3. Catatan utama selain dokumen berikut akan dijadikan Entitas
	1. Inventaris
	2. Asset
	3. Gudang
	4. Pelanggan
	5. Akun COA

Output Yang diharapkan 
1. Setiap file JSON yang dimaksud 
2. Struktur Folder yang dibutuhkan
3. SQL Entitas

# Phase 2 : Formal Logic
## Layer 1 : Akuntansi
1. Mengumpulkan Operasi Perhitungan oleh akuntansi
2. Membentuk Pipeline dari JSON ke Operasi perhitungan 
3. Untuk Perhitungan harian akan segera disimpan ke Archive harian
4. Memisahkan Proses perhitungan Harian, Bulanan, dan Tahunan
5. Controlling setiap Q1, Q2, Q3, Q4 dengan menampilkannya di Dashboard
6. Program Meliputi :
	1. Hitung Laba Rugi
	2. Manajemen Asset
	3. Manajemen Tagihan dan Pelunasan Tagihan
	4. Laporan Pengadaan ( Pembelian )
	5. Laporan Penjualan
	6. Detail Penjualan
7. Output yang diharapkan 
	1. 6 Program yang dimaksud dengan struktur :
		1. Segmen Controller
		2. Segmen Model
		3. Segmen View

## Layer 2 : Operasional

