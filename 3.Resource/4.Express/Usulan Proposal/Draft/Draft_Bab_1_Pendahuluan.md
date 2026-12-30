# BAB I PENDAHULUAN

## 1.1 Latar Belakang

Sektor pertanian global dan nasional saat ini menghadapi tantangan multidimensional yang sangat kompleks akibat perubahan iklim ekstrem, anomali sirkulasi angin muson, keterbatasan sumber daya air, serta penyusutan dan degradasi kualitas lahan secara masif. Fenomena iklim global seperti El Niño dan La Niña telah memicu ketidakpastian siklus tanam dan lonjakan risiko kegagalan panen (*puso*) di berbagai kawasan sentra produksi pertanian. Sebagai gambaran di tingkat regional ASEAN, anomali iklim dan kekeringan di Cekungan Sungai Mekong serta intrusi air laut (*salinization*) di Delta Mekong telah memangkas produksi pangan dan merusak struktur kimia tanah secara drastis. Kondisi ini mempertegas bahwa pendekatan budidaya konvensional yang mengandalkan intuisi dan kalender musim tradisional tidak lagi memadai untuk menjaga ketahanan pangan yang berkelanjutan.

Di Indonesia, tantangan utama dalam budidaya tanaman hortikultura dan pangan tidak hanya bersumber dari faktor iklim mikro, tetapi juga dari praktik pemupukan dan pengelolaan hara tanah yang belum berbasis data (*data-driven*). Kebijakan pemupukan petani pada umumnya masih bersifat reaktif dan mengaplikasikan dosis rata-rata secara seragam tanpa mempertimbangkan variabilitas spasial maupun status nutrisi riil tanah. Penggunaan pupuk kimia sintetis (seperti Urea, SP-36, dan MOP) yang tidak seimbang serta berlebihan tidak hanya memicu pemborosan biaya produksi, melainkan juga merusak keseimbangan ekosistem tanah, menurunkan aktivitas mikroba tanah, dan memicu kerentanan tanaman terhadap serangan Organisme Pengganggu Tanaman (OPT) dan penyakit patogen tanah. Tanaman yang mengalami defisiensi atau kelebihan unsur hara utama—seperti Nitrogen (N), Fosfor (P), dan Kalium (K)—akan mengalami stres fisiologis, klorosis, dan penurunan daya tahan alami terhadap infeksi cendawan maupun bakteri tanah.

Selain unsur hara makro, keberadaan unsur hara mikro esensial seperti Besi (Fe) dan Mangan (Mn) memainkan peran yang sangat krusial dalam pembentukan klorofil, fotosintesis, dan aktivasi enzim ketahanan tanaman. Ketersediaan bentuk aktif unsur hara mikro di dalam tanah sangat dipengaruhi oleh dinamika derajat keasaman (pH) dan potensial redoks (Eh). Perubahan nilai pH dan Eh yang tidak terdeteksi dapat menyebabkan pengendapan besi larut ($Fe^{2+}$) menjadi bentuk hidroksida ($Fe(OH)_3$) yang tidak dapat diserap oleh akar, sehingga memicu defisiensi nutrisi meskipun kuantitas total unsur di dalam tanah mencukupi. Namun demikian, metode pengujian status hara tanah tradisional yang mengandalkan analisis laboratorium kimia membutuhkan waktu penyelesaian yang lama, biaya operasional yang mahal, serta tidak mampu menyediakan informasi serapan nutrisi secara *real-time* di lapangan.

Perkembangan teknologi Pertanian Presisi (*Precision Agriculture*) berbasis *Internet of Things* (IoT) dan *Wireless Sensor Network* (WSN) menghadirkan paradigma baru dalam pemantauan kondisi lingkungan dan kesehatan tanah secara konstan. Melalui integrasi modul sensor hara multi-parameter (seperti sensor *7-in-1* yang mengukur N, P, K, pH, *Electrical Conductivity* / EC, kelembapan, dan suhu tanah) dengan jaringan komunikasi nirkabel (seperti LoRaWAN atau Wi-Fi) serta *cloud database* (seperti Firebase dan ThingSpeak), akuisisi data variabel fisik dan kimia tanah dapat dilakukan secara konstan dan otomatis. Pengukuran nilai EC dan pH secara presisi menjadi indikator agregat ketersediaan ion hara dan tingkat salinitas tanah yang menjadi pijakan awal evaluasi status nutrisi.

Meskipun akuisisi data sensor berbasis IoT telah berkembang pesat, keberadaan data semata belum cukup untuk menghasilkan keputusan strategis tanpa adanya pemodelan analitik preskriptif. Di sinilah peran kecerdasan buatan (*Artificial Intelligence*) dan *Machine Learning* (ML) menjadi sangat krusial. Algoritma pembelajaran mesin seperti *K-Nearest Neighbors* (KNN) mampu memproses vektor atribut tanah multi-parameter dan mencocokkannya dengan profil kebutuhan nutrisi optimal tanaman. Melalui algoritma KNN, sistem tidak hanya dapat memberikan rekomendasi komoditas tanaman yang paling sesuai dengan kondisi tanah (*crop recommendation*), tetapi juga mampu menghitung selisih deviasi hara ($\Delta X = X_{referensi} - X_{sensor}$) secara *real-time* untuk menghasilkan instruksi pemupukan presisi (*fertilizer recommendation*) yang disesuaikan dengan fase pertumbuhan vegetatif, pembungaan, dan pembuahan.

Beberapa penelitian terdahulu telah menerapkan sistem pemantauan IoT dan pembelajaran mesin di sektor pertanian. Namun demikian, sebagian besar penelitian tersebut masih bersifat terpisah, di mana sistem pemantauan hara hanya berfokus pada pemetaan statis tanpa memberikan arahan Dosis Pemupukan Presisi yang adaptif terhadap fase pertumbuhan tanaman, atau hanya berfokus pada kontrol irigasi tanpa mempertimbangkan dinamika geokimia tanah dan hara mikro. Selain itu, akurasi sensor hara murah di lapangan sering kali diragukan jika tidak melalui prosedur kalibrasi dan regresi yang ketat terhadap standar laboratorium.

Untuk mengatasi celah penelitian (*research gap*) tersebut, penelitian ini mengembangkan dan mengimplementasikan sistem **UG-AgroPlan**, sebuah *Decision Support System* (DSS) terintegrasi berbasis IoT dan algoritma *K-Nearest Neighbors* (KNN). Sistem ini menggabungkan modul sensor hara tanah *7-in-1* yang telah dikalibrasi presisi dengan pemodelan ML untuk memberikan rekomendasi tanaman dan dosis pupuk secara *real-time*. Kebaruan (*novelty*) penelitian ini terletak pada pengintegrasian akuisisi data hara tanah multi-parameter, estimasi ketersediaan hara mikro berbasis hubungan pH-Eh, serta modul kalkulasi surplus/defisit hara otomatis yang terbukti meningkatkan kualitas hasil panen sekaligus menghemat penggunaan pupuk sintetis secara signifikan.

Berdasarkan latar belakang tersebut, penelitian ini mendokumentasikan proses perancangan, kalibrasi, integrasi software-hardware, serta uji validasi lapangan sistem UG-AgroPlan guna mewujudkan ekosistem pertanian cerdas yang tangguh, efisien, dan berkelanjutan.

---

## 1.2 Identifikasi Masalah

Berdasarkan uraian latar belakang di atas, masalah-masalah yang dapat diidentifikasi dalam penelitian ini adalah sebagai berikut:
1. Pengambilan keputusan pemupukan dan irigasi oleh petani konvensional masih didominasi oleh jadwal statis dan intuisi, yang memicu ketidakseimbangan hara tanah, efisiensi biaya yang rendah, dan peningkatan kerentanan tanaman terhadap serangan penyakit patogen tanah.
2. Pengujian sampel tanah melalui laboratorium kimia memerlukan biaya yang tinggi dan waktu analisis yang lama, sehingga tidak dapat menyediakan data status hara tanah secara *real-time* untuk pengambilan keputusan yang cepat di lapangan.
3. Ketersediaan unsur hara mikro esensial (seperti Fe dan Mn) sangat sensitif terhadap perubahan pH dan potensial redoks (Eh) tanah, tetapi pemantauan kondisi geokimia ini jarang terintegrasi dalam perangkat *smart farming* portabel.
4. Sistem pemantauan pertanian cerdas yang ada saat ini sebagian besar hanya menyajikan data pemantauan deskriptif tanpa dilengkapi dengan pemodelan kecerdasan buatan preskriptif yang mampu memberikan rekomendasi penyesuaian dosis pupuk secara otomatis dan adaptif.
5. Adanya potensi galat pengukuran (*sensor error*) pada modul sensor tanah berbiaya terjangkau yang memerlukan metode kalibrasi matematis dan algoritma koreksi regresi agar memiliki tingkat akurasi yang mendekati standar pengukuran laboratorium.

---

## 1.3 Rumusan Masalah

Berdasarkan identifikasi masalah yang telah dipaparkan, rumusan masalah dalam penelitian ini disajikan dalam bentuk pertanyaan penelitian sebagai berikut:
1. Bagaimana merancang dan mengintegrasikan modul perangkat keras sensor tanah *7-in-1* berbasis IoT yang terkalibrasi presisi untuk mengukur parameter Nitrogen (N), Fosfor (P), Kalium (K), pH, *Electrical Conductivity* (EC), kelembapan, dan suhu tanah secara *real-time*?
2. Bagaimana formulasi pemodelan regresi matematis untuk mengoreksi galat sensor dan memperkirakan potensial redoks (Eh) serta ketersediaan bentuk aktif unsur hara mikro esensial Fe ($Fe^{2+}$ vs $Fe(OH)_3$) dan Mn ($Mn^{2+}$) berbasis indikator pH dan EC tanah?
3. Bagaimana kinerja dan akurasi algoritma *K-Nearest Neighbors* (KNN) dalam mengklasifikasikan kesesuaian lahan untuk rekomendasi tanaman (*crop recommendation*) serta menghitung selisih deviasi nutrisi untuk rekomendasi dosis pupuk presisi (*fertilizer recommendation*) pada platform UG-AgroPlan?
4. Seberapa besar tingkat efisiensi penggunaan pupuk, peningkatan kualitas hasil panen (seperti tingkat kemanisan °Brix dan bobot buah), serta stabilitas sistem yang dihasilkan dari penerapan strategi pemupukan presisi terotomatisasi berbasis UG-AgroPlan dibandingkan dengan metode pemupukan konvensional di lapangan?

---

## 1.4 Tujuan Penelitian

Tujuan dari penelitian ini dirancang secara sistematis untuk menjawab setiap rumusan masalah yang ditetapkan, yaitu:
1. Membangun dan mengintegrasikan prototipe perangkat keras sensor tanah *7-in-1* berbasis mikrokontroler dan sistem komunikasi IoT untuk akuisisi data hara makro dan parameter lingkungan tanah secara *real-time*.
2. Memformulasi model regresi kalibrasi untuk meminimalkan galat pengukuran sensor hingga mencapai akurasi tinggi (>95%) serta mengembangkan algoritma estimasi potensial redoks (Eh) untuk mendeteksi ketersediaan bentuk kimia unsur hara mikro Fe dan Mn.
3. Menerapkan dan menguji kinerja algoritma *K-Nearest Neighbors* (KNN) pada platform web UG-AgroPlan dalam menghasilkan rekomendasi kesesuaian komoditas tanaman dan kalkulasi dosis pupuk penyesuaian (Urea, SP-36, dan MOP) secara presisi.
4. Mengukur dan menganalisis efektivitas penerapan sistem UG-AgroPlan melalui uji coba lapangan (*field trial*) pada budidaya tanaman uji (seperti Melon Uzbekistan) terhadap parameter efisiensi penggunaan pupuk, peningkatan mutu hasil panen, dan penekanan risiko kerentanan penyakit tanaman.

---

## 1.5 Batasan Masalah

Untuk menjaga fokus dan kedalaman pembahasan, penelitian ini dibatasi oleh beberapa ketentuan sebagai berikut:
1. **Objek dan Lahan Penelitian**: Penelitian dan uji coba lapangan dilaksanakan pada plot percobaan pertanian cerdas di Technopark Universitas Gunadarma (UGTP), Desa Cikalong/Mande, Kabupaten Cianjur, Jawa Barat, serta lokasi sampel pembanding di wilayah Depok dan sekitarnya.
2. **Parameter Tanah yang Diukur**: Parameter utama yang diuji secara otomatis mencakup tujuh variabel tanah yaitu Nitrogen (N), Fosfor (P), Kalium (K), pH tanah, *Electrical Conductivity* (EC), kelembapan tanah, dan suhu tanah. Variabel iklim mikro tambahan seperti curah hujan diperoleh melalui integrasi data *Automatic Weather Station* (AWS) BMKG.
3. **Komoditas dan Tanaman Uji**: Pemodelan klasifikasi rekomendasi tanaman mencakup dataset 18 jenis komoditas pertanian, dengan validasi eksperimen lapangan difokuskan pada budidaya Melon Uzbekistan (*Cucumis melo*) sebagai indikator sensitivitas nutrisi.
4. **Algoritma dan Platform Software**: Algoritma pembelajaran mesin yang diterapkan untuk klasifikasi utama adalah *K-Nearest Neighbors* (KNN) yang diintegrasikan ke dalam antarmuka aplikasi web UG-AgroPlan berbasis *cloud database* (Firebase / ThingSpeak).
5. **Jenis Pupuk Rekomendasi**: Kalkulasi dosis pupuk presisi difokuskan pada jenis pupuk tunggal utama penyedia hara makro, yaitu Urea (sumber N), SP-36 (sumber P), dan MOP/KCl (sumber K).

---

## 1.6 Manfaat Penelitian

Penelitian ini diharapkan dapat memberikan kontribusi dan manfaat yang signifikan, baik secara teoretis maupun praktis:

### 1.6.1 Manfaat Teoretis
1. Pengayaan khazanah ilmu pengetahuan di bidang Pertanian Presisi (*Precision Agriculture*), *Smart Farming*, serta penerapan kecerdasan buatan (*Machine Learning*) dalam pengelolaan geokimia dan nutrisi tanah.
2. Menyediakan kerangka metodologi integrasi sensor multi-parameter, algoritma kalibrasi regresi, dan pemodelan hubungan pH-Eh untuk estimasi ketersediaan hara mikro esensial yang dapat dijadikan rujukan bagi peneliti selanjutnya.

### 1.6.2 Manfaat Praktis
1. **Bagi Petani dan Pelaku Agribisnis**: Membantu efisiensi biaya produksi melalui pengurangan penggunaan pupuk yang berlebihan (hingga 18%), mengoptimalkan kualitas hasil panen (°Brix dan bobot produk), serta menyederhanakan pengambilan keputusan teknis pemupukan.
2. **Bagi Kelompok Tani dan Pengelola Urban Farming**: Menyediakan perangkat pembantu (*Decision Support System*) yang mudah digunakan melalui smartphone untuk mengatasi keterbatasan tenaga kerja dan waktu dalam pemantauan kesehatan tanaman.
3. **Bagi Institusi dan Pemerintah**: Menjadi model rujukan penerapan teknologi agroteknologi tepat guna dalam mendukung program ketahanan pangan nasional dan adaptasi sektor pertanian terhadap perubahan iklim global.

---

## 1.7 Sistematika Penulisan

Sistematika penulisan dalam Laporan Penelitian / Usulan Penelitian ini disusun secara runtut dalam lima bab sebagai berikut:

* **BAB I PENDAHULUAN**  
  Bab ini menguraikan latar belakang masalah, identifikasi masalah, rumusan masalah, tujuan penelitian, batasan masalah, manfaat penelitian teoretis dan praktis, serta sistematika penulisan laporan.

* **BAB II STUDI PUSTAKA**  
  Bab ini menyajikan landasan teori dan kajian literatur yang relevan, mencakup konsep Pertanian Cerdas (*Smart Farming*), *Decision Support System* (DSS) pertanian, dinamika geokimia hara tanah (makronutrien NPK dan mikronutrien Fe/Mn berbasis pH-Eh), teknologi *Wireless Sensor Network* (WSN) dan IoT, serta algoritma pembelajaran mesin *K-Nearest Neighbors* (KNN) dan pemodelan regresi.

* **BAB III METODOLOGI PENELITIAN**  
  Bab ini menjelaskan kerangka kerja penelitian yang komprehensif, meliputi alur perancangan perangkat keras (*hardware* sensor 7-in-1), perancangan perangkat lunak (antarmuka web UG-AgroPlan dan integrasi *cloud*), metode pengumpulan data primer dan sekunder, prosedur kalibrasi sensor terhadap alat laboratorium, pemodelan algoritma KNN, serta skenario pengujian lapangan (*field trial*).

* **BAB IV GAMBARAN UMUM PENYELESAIAN MASALAH**  
  Bab ini membahas gambaran umum mengenai solusi yang dibangun, analisis arsitektur sistem UG-AgroPlan, hasil pengujian kalibrasi dan validasi sensor, performa akurasi pemodelan klasifikasi KNN, serta evaluasi komparatif hasil panen dan efisiensi pemupukan di lapangan.

* **BAB V SIMPULAN SEMENTARA**  
  Bab ini memuat kesimpulan sementara berdasarkan hasil perancangan dan pengujian awal sistem, serta memberikan saran-saran akademis dan praktis untuk pengembangan sistem lebih lanjut pada masa mendatang.
