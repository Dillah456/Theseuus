# BAB II STUDI PUSTAKA

**PETUNJUK:** Konsep dari sumber rujukan diutamakan ditulis dengan parafrase. Buku teks paling lama 10 tahun terakhir; artikel jurnal dan prosiding paling lama 5 tahun terakhir. Blog, Wikipedia, Medium, Dicoding, dan hasil keluaran AI generatif tidak boleh dijadikan sumber.

## 2.1 Kajian Keislaman

**PETUNJUK:** Muat ayat Al-Qur\'an dan/atau hadis yang relevan, disertai terjemahan, sumber tafsir atau kitab hadis, dan uraian keterkaitannya dengan penelitian.

Allah Swt. berfirman dalam Q.S. Al-\'Alaq ayat 1 sampai 5 yang memerintahkan manusia untuk membaca dan menuntut ilmu \... uraikan keterkaitannya dengan penelitian.

**2.1.1 Kajian dari Al-Quran**

**2.1.2 Kajian dari Hadits**

## 2.2 Landasan Teori

**PETUNJUK:** Setiap konsep, metode, algoritma, atau perangkat diuraikan dalam sub-subbab tersendiri (2.2.1, 2.2.2, dan seterusnya). Penomoran paling banyak tiga tingkat.

### 2.2.1 Machine Learning

*Machine learning* merupakan cabang kecerdasan artifisial yang memungkinkan sistem mempelajari pola dari data tanpa diprogram secara eksplisit (Nugraha et al., 2023). Salah satu definisi yang banyak dirujuk menyatakan bahwa *machine learning* adalah \"kemampuan komputer untuk meningkatkan kinerjanya pada suatu tugas melalui pengalaman\" (Pratama, 2024).

Kutipan langsung yang panjang ditulis terpisah dari paragraf seperti contoh berikut.

Model yang baik tidak hanya akurat pada data latih, tetapi juga mampu mempertahankan kinerjanya pada data baru yang belum pernah dilihat. Oleh karena itu, evaluasi model harus dilakukan pada data uji yang terpisah dan representatif terhadap kondisi penggunaan sebenarnya. (Sari & Wijaya, 2022)

**CONTOH KUTIPAN:** Kutipan langsung pendek (kurang dari tiga baris): menyatu dengan paragraf, di antara tanda petik, dengan halaman sumber.

Kutipan langsung panjang (tiga sampai lima baris): paragraf tersendiri ber-style Kutipan Panjang (spasi 1, menjorok 1 cm, tanpa tanda petik).

Kutipan langsung digunakan terbatas; utamakan parafrase.

### 2.2.2 \...\...\...\...\...\...\...\...\...\....

\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\.....

**2.2.3 \...\...\...\...\...\...\...\...\...\...\...\...\...\...**

\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\....

### 2.2.4 Evaluasi Model

Kinerja model klasifikasi diukur menggunakan akurasi sebagaimana ditunjukkan pada Persamaan (2.1).

$Akurasi = \frac{TP + TN}{TP + TN + FP + FN}$ (2.1)

dengan:

1.  *TP* adalah jumlah data positif yang diklasifikasikan benar;

2.  *TN* adalah jumlah data negatif yang diklasifikasikan benar;

3.  *FP* adalah jumlah data negatif yang diklasifikasikan sebagai positif; dan

4.  *FN* adalah jumlah data positif yang diklasifikasikan sebagai negatif.

Kesalahan prediksi pada model regresi diukur menggunakan *Root Mean Square Error* (RMSE) pada Persamaan (2.2).

$RMSE = \sqrt{\frac{1}{n}\sum_{i = 1}^{n}{(y_{i} - ŷ_{i})}^{2}}$ (2.2)

dengan *n* adalah jumlah data, *y*ᵢ adalah nilai aktual data ke-*i*, dan *ŷ*ᵢ adalah nilai prediksi data ke-*i*.

**CONTOH PERSAMAAN:** Persamaan disisipkan melalui Insert \> Equation pada paragraf ber-style Persamaan (tab tengah untuk persamaan, tab kanan untuk nomor).

Nomor persamaan terdiri atas nomor bab dan nomor urut, di dalam kurung dan rata kanan, contoh (2.1).

Variabel ditulis miring dan setiap variabel dijelaskan setelah persamaan. Rujuk persamaan di dalam naskah, contoh: Persamaan (2.1).

## 2.3 Penelitian Terdahulu

**PETUNJUK:** Sajikan paling sedikit 5 penelitian terdahulu dari jurnal atau prosiding 5 tahun terakhir dalam tabel, kemudian uraikan perbandingannya.

Penelitian terdahulu yang relevan dengan penelitian ini disajikan pada Tabel 2.1.

Tabel 2.1 Penelitian Terdahulu

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **No**   **Peneliti dan Tahun**   **Metode dan Data**                                   **Hasil Utama**   **Keterbatasan**               **Keterkaitan dengan Penelitian**
  -------- ------------------------ ----------------------------------------------------- ----------------- ------------------------------ -----------------------------------
  1        Pratama (2024)           *Random Forest*; data harga harian 2019 sampai 2023   Akurasi 0,87      Belum memakai variabel cuaca   Metode dijadikan pembanding

  2        Sari dan Wijaya (2022)   LSTM; data harga mingguan                             RMSE 1.250        Data satu komoditas            Arsitektur LSTM diadopsi

  3        \...                     \...                                                  \...              \...                           \...

  4        \...                     \...                                                  \...              \...                           \...

  5        \...                     \...                                                  \...              \...                           \...
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Keterangan: RMSE = *Root Mean Square Error*; LSTM = *Long Short-Term Memory*.

**CONTOH TABEL:** Judul tabel di atas tabel (style Judul Tabel): tebal, rata tengah, bernomor bab.urut, contoh Tabel 2.1.

Isi tabel 10 pt spasi 1 (style Isi Tabel); judul kolom tebal dan rata tengah; tabel rata tengah.

Garis horizontal pemisah baris dan garis batas bawah wajib ada; garis vertikal hanya bila perlu.

Keterangan dan sumber di bawah tabel (style Keterangan Tabel), rata kiri. Sumber hanya untuk data sekunder, format: Sumber: (Penulis, Tahun).

Tabel yang berlanjut ke halaman berikutnya: blok baris judul, klik kanan \> Table Properties \> Row \> Repeat as header row.

Setiap tabel dirujuk dan dijelaskan dalam naskah sebelum atau sesudah tabel.

Berdasarkan Tabel 2.1, uraikan perbandingan penelitian terdahulu. \...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\... \...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\..... \...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\...\.....

## 2.4 Posisi dan Kebaruan Penelitian

**PETUNJUK:** Tegaskan celah dari Subbab 2.3, aspek pembeda penelitian ini (objek, data, metode, kombinasi metode, atau konteks penerapan), dan pernyataan kebaruan. Dapat dilengkapi matriks seperti Tabel 2.2.

Posisi penelitian ini terhadap penelitian terdahulu disajikan pada Tabel 2.2.

Tabel 2.2 Matriks Posisi Penelitian

  -------------------------------------------------------------------------------------------------------------------
  **Penelitian**           **Data Multikomoditas**   **Variabel Cuaca**   **Perbandingan Model**   **Aplikasi Web**
  ------------------------ ------------------------- -------------------- ------------------------ ------------------
  Pratama (2024)                                                          ✓                        

  Sari dan Wijaya (2022)                             ✓                                             

  **Penelitian ini**       ✓                         ✓                    ✓                        ✓
  -------------------------------------------------------------------------------------------------------------------

Uraikan pernyataan kebaruan penelitian.

