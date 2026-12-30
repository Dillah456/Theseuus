[[#Laporan 25 November 2026]]
[[#Laporan 26 November 2026]]
# Laporan 25 November 2026
Pada 25 November dicoba lagi pengembangan proyek :
1. Usulan Awal menggunakan Vercel sebagai lingkungan deploy utama setidaknya sampai fase berikutnya, dan menggunakan Hosting untuk menjadi penyedia Penyimpanan FTP dan Data dari Pohon.
   Usulan ini ditahan 
2. Alasan Usulan :
	1. Pengalaman di lingkungan pengembangan berbasis Typescript terlihat kalau Typescript termasuk Bahasa Pemprograman bertipe Script, Artinya proses nya terlalu kompleks
	2. Typescript pada dasarnya adalah bahasa yang dipakai untuk percepatan kebutuhan Website di lingkungan Enterprise, sehingga secara Use Case ia tidak tepat untuk melakukan fitur backend yang diantaranya
		1. Fitur Geo Tag
		2. Fitur Administrasi Digital
	3. Namun bukan berarti Typescript jelek, Pada dasarnya memisahkan proses adalah cara terbaik untuk kebutuhan yang cepat
		1. Typescript, Java Script digunakan untuk tampilan dinamis dan menarik
		2. Python, atau PHP digunakan untuk memproses backend process
	4. Memaksakan perubahan Ground up Lingkungan Typescript ( Vercel ) ke Hosting akan menjadi pilihan yang kurang tepat namun menjadikan Vercel sebagai area publik, dan area hosting sebagai area process adalah pilihan terbaik.
		1. Sebagian UseCase fitur tidak perlu satu Environment
		2. Berbeda Environment dan memanfaatkan API untuk komunikasi justru memberi efektivitas di proses Manajemen Proyek dengan Timeline yang menekan 
		3. Mengingat Marketing sangat tertekan oleh Waktu


# Laporan 26 November 2026
Melihat kondisi pada [[#Laporan 25 November 2026]]
1. Penyesuaian Paradigma Pemprograman
2. Manejemen waktu

Maka 'Saya', terpaksa mengambil inisiatif, kegiatan hari ini meliputi
1. Input Hasil Pendaatan Pohon oleh Agribisnis perihal kondisi Pohon
	1. Diketahui pengambilan data Ukuran ini dilakukan perbulan 
	2. Parameter pengukuran dimulai dari
		1. Potential Hidrogen (ph)
		2. Lebar Dahan (LD)
		3. Tinggi Batang (T)
		4. Keterangan Kondisi { Sakit, Ciri yang muncul }
2. Menggunakan Ai untuk membaca 'Data Schema.ts' dan membuat Model ulang
	1. Membentuk Entity Relationship Diagram dengan hasil
	2. Ditemukan 39 Entitas, yang jumlahnya sama dengan Primary Key
	3. 455 Kolom Atribut yang perlu diisi ( Dapat Dirampingkan )
3. Simpulan pengkajian dari kegiatan hari ini adalah bengkak nya jumlah Entitas, adalah tidak terdefinisinya mana Entitas yang mendapat data Turunan, dan Data Utama ( Atau Entitas Kuat dan Entitas Lemah ), Satu Fitur membutuhkan 1 entitas, hal tersebut bila mengambil kesimpulan paksa dari Model yang tersedia di Prisma.
		

Fitur yang sudah tersedia diantaranya 
1. Pertanian
2. Karyawan
3. dan Keuangan

Fitur yang diperlukan 
1. Geo Tag


# Simpulan
[[Perancangan Database]]