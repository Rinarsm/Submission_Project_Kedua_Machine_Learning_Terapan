# Laporan Proyek Machine Learning: Sistem Rekomendasi Buku (Content-based Filtering)

---

## 1. Project Overview (Ulasan Proyek)

Di era digital ini, jumlah buku yang diterbitkan dan tersedia secara online sangatlah masif. Bagi seorang pembaca, menemukan buku yang sesuai dengan preferensi pribadi di antara jutaan pilihan dapat menjadi tugas yang melelahkan. Fenomena "oversupply" informasi ini seringkali mengakibatkan **informasi overload**, di mana pengguna kesulitan membuat keputusan karena banyaknya opsi.

Sistem rekomendasi menjadi solusi krusial untuk mengatasi masalah ini. Dengan menganalisis preferensi dan perilaku pembaca, sistem rekomendasi dapat menyajikan daftar buku yang relevan dan menarik, sehingga meningkatkan pengalaman pengguna dan mendorong minat membaca. Proyek ini bertujuan untuk membangun sebuah sistem rekomendasi buku yang mampu menyarankan buku-buku baru kepada pengguna berdasarkan minat mereka, khususnya dari kesamaan konten buku.

**Mengapa Proyek Ini Penting?**

* **Personalisasi Pengalaman:** Sistem rekomendasi memungkinkan pengalaman membaca yang sangat personal, menghilangkan kebutuhan pengguna untuk mencari secara manual dan menemukan buku yang mungkin terlewatkan.
* **Peningkatan Keterlibatan Pengguna:** Dengan menyajikan rekomendasi yang relevan, sistem dapat meningkatkan waktu yang dihabiskan pengguna di platform (misalnya, toko buku online, aplikasi membaca) dan mendorong mereka untuk membaca lebih banyak buku.
* **Discovery Baru:** Membantu pengguna menemukan penulis, genre, atau topik baru yang mungkin tidak mereka temukan secara mandiri.
* **Nilai Bisnis:** Bagi platform atau penerbit, sistem rekomendasi dapat meningkatkan penjualan, retensi pelanggan, dan loyalitas merek.

---

## 2. Business Understanding

### Problem Statements (Pernyataan Masalah)

1.  **Informasi Overload:** Pengguna kesulitan menavigasi dan menemukan buku yang relevan di antara jutaan judul yang tersedia.
2.  **Keterbatasan Penemuan:** Pengguna cenderung terpaku pada genre atau penulis yang sudah dikenal, sehingga membatasi eksplorasi mereka terhadap buku-buku baru yang potensial.
3.  **Pengalaman Pengguna yang Kurang Personal:** Tanpa rekomendasi yang disesuaikan, pengalaman pencarian buku bisa menjadi frustrasi dan tidak efisien.

### Goals (Tujuan)

1.  Membangun sistem rekomendasi **Content-based Filtering** yang mampu merekomendasikan **Top-N buku** yang relevan kepada pengguna.
2.  Meningkatkan **kepuasan pengguna** dengan menyajikan rekomendasi yang personal dan berkualitas.
3.  Mempermudah **penemuan buku baru** yang sesuai dengan preferensi pengguna.

### Solution Approach (Pendekatan Solusi)

Untuk mencapai tujuan tersebut, kami akan menggunakan pendekatan utama dalam membangun sistem rekomendasi:

1.  **Content-based Filtering:**
    * **Konsep:** Rekomendasi didasarkan pada kesamaan fitur antar item. Jika seorang pengguna menyukai buku tertentu, sistem akan merekomendasikan buku lain yang memiliki fitur serupa (misalnya, genre yang sama, penulis serupa, atau kata kunci deskripsi yang mirip).
    * **Cara Kerja:** Kami akan membuat representasi vektor untuk setiap buku berdasarkan atributnya (misalnya, judul, penulis, judul asli). Kemudian, menggunakan metrik kesamaan seperti **Cosine Similarity** untuk menemukan buku-buku yang paling mirip dengan buku yang disukai pengguna. Proses ini melibatkan konversi teks menjadi representasi numerik menggunakan **TF-IDF (Term Frequency-Inverse Document Frequency)**.
    * **Kelebihan:** Mampu merekomendasikan item baru yang belum pernah dirating oleh pengguna lain (**cold-start item problem**). Tidak memerlukan data rating dari banyak pengguna, cukup metadata item. Rekomendasi mudah dijelaskan karena didasarkan pada fitur konten yang jelas.
    * **Kekurangan:** Terbatas pada fitur-fitur item yang tersedia. Kurang mampu menangkap preferensi kompleks yang didasarkan pada perilaku pengguna lain (sering disebut *over-specialization*).

---

## 3. Data Understanding

Dataset yang digunakan dalam proyek ini adalah **Goodreads-10k**, yang diunduh dari Kaggle. Dataset ini berukuran sedang dan relatif bersih, sehingga cocok untuk tujuan pembelajaran dan implementasi sistem rekomendasi.

**Tautan Sumber Data:**
[Goodreads 10k Dataset](https://www.kaggle.com/datasets/zygmunt/goodbooks-10k)

### Informasi Data

Dataset ini akan menggunakan file utama:

1.  **`books.csv`**: Berisi informasi detail tentang buku-buku.
    * **Jumlah data:** Dataset ini memiliki **10.000 baris** (buku) dan **23 kolom**.
    * **Variabel/Fitur yang Tersedia dan Deskripsinya:**
        * `id`: ID internal unik untuk setiap entri buku dalam dataset ini.
        * `book_id`: ID unik yang digunakan oleh Goodreads untuk setiap buku.
        * `best_book_id`: ID dari edisi terbaik buku tersebut di Goodreads.
        * `work_id`: ID unik untuk 'karya' buku, yang mengelompokkan semua edisi dari satu buku.
        * `books_count`: Jumlah edisi berbeda dari buku tersebut yang ada di Goodreads.
        * `isbn`: International Standard Book Number (10 digit).
        * `isbn13`: International Standard Book Number (13 digit).
        * `authors`: Nama penulis buku.
        * `original_publication_year`: Tahun publikasi asli buku.
        * `original_title`: Judul asli buku, jika berbeda dari judul utama.
        * `title`: Judul utama buku.
        * `language_code`: Kode bahasa buku (misalnya, 'eng' untuk English).
        * `average_rating`: Rata-rata rating yang diberikan oleh pengguna Goodreads untuk buku ini.
        * `ratings_count`: Jumlah total rating yang diterima buku ini.
        * `work_ratings_count`: Jumlah total rating untuk semua edisi dari 'karya' buku ini.
        * `work_text_reviews_count`: Jumlah total ulasan teks untuk semua edisi dari 'karya' buku ini.
        * `ratings_1`: Jumlah rating dengan nilai 1.
        * `ratings_2`: Jumlah rating dengan nilai 2.
        * `ratings_3`: Jumlah rating dengan nilai 3.
        * `ratings_4`: Jumlah rating dengan nilai 4.
        * `ratings_5`: Jumlah rating dengan nilai 5.
        * `image_url`: URL gambar sampul buku ukuran standar.
        * `small_image_url`: URL gambar sampul buku ukuran kecil.
    * **Kondisi Data:** Mayoritas kolom numerik. Kolom teks seperti `authors`, `title`, dan `original_title` akan menjadi kunci untuk Content-based Filtering. Beberapa kolom seperti `isbn`, `isbn13`, `original_publication_year`, `original_title`, dan `language_code` memiliki nilai kosong yang akan ditangani dalam tahap Data Preparation.

### Exploratory Data Analysis (EDA) dan Insight

Setelah memuat data, kami melakukan eksplorasi awal untuk memahami karakteristik dataset.

Berikut adalah tampilan 5 baris data teratas dari `books.csv`:

![Tampilan 5 Baris Teratas](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/5%20teratas.png?raw=true)

**Pengecekan Missing Values:** Mengidentifikasi kolom mana yang memiliki nilai kosong sangat penting untuk tahap persiapan data.

![Missing Value](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/missingvalueriil.png?raw=true)

* **Insight:** Dari hasil pengecekan, terlihat adanya nilai kosong pada kolom `isbn`, `isbn13`, `original_publication_year`, `original_title`, dan `language_code`. Untuk model Content-based Filtering, kolom `original_title` adalah yang paling relevan untuk ditangani karena akan digunakan dalam fitur konten.

**Distribusi Rata-rata Rating:** Memvisualisasikan sebaran rata-rata rating buku memberikan gambaran umum tentang kualitas buku di dataset.

![Distribusi Rating](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/Distribusi%20Rating.png?raw=true)

* **Insight:** Plot histogram menunjukkan bahwa sebagian besar buku dalam dataset memiliki rata-rata rating di atas 3.5, dengan puncak di sekitar 4. Ini menandakan bahwa dataset cenderung berisi buku-buku yang umumnya disukai atau memiliki kualitas yang baik.

**Buku dengan Rating Tertinggi (Top Rated Books):** Melihat buku-buku yang memiliki rata-rata rating tertinggi dan jumlah rating yang signifikan membantu memvalidasi kualitas data.

![Buku Rating Tinggi](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/Buku%20Rating%20tinggi.png?raw=true)

* **Insight:** Hasil ini menunjukkan beberapa buku populer seperti seri "Calvin and Hobbes" dan "Harry Potter" yang memang dikenal memiliki rating tinggi dan banyak ulasan, memvalidasi bahwa data rating `average_rating` dan `ratings_count` cukup representatif.

---

## 4. Data Preparation

Pada tahap ini, kita akan fokus membersihkan dan mempersiapkan data `books_df` untuk model Content-based Filtering.

1.  **Menangani Missing Values:** Mengisi nilai yang hilang pada kolom teks yang akan digunakan sangat penting agar tidak ada *error* saat pemrosesan.

    * **Alasan:** Nilai `NaN` (Not a Number) akan menyebabkan *error* saat operasi string atau vectorization. Mengisi dengan string kosong atau judul yang ada memastikan data tetap konsisten dan tidak ada informasi yang hilang.

2.  **Menggabungkan Kolom Teks untuk Fitur Konten:** Kami menggabungkan kolom-kolom teks yang relevan (`title`, `authors`, `original_title`) untuk membentuk satu fitur representasi konten yang komprehensif.

    * **Alasan:** Menggabungkan kolom teks ini memungkinkan model untuk menangkap informasi konten yang lebih kaya dari buku, mencakup judul, penulis, dan judul aslinya sebagai satu kesatuan.

3.  **Normalisasi Teks (Preprocessing NLP):** Membersihkan teks untuk mengurangi variasi dan meningkatkan kualitas fitur.

    * **Alasan:** Preprocessing seperti mengubah ke *lowercase* dan menghilangkan karakter non-alfanumerik membantu standardisasi teks, sehingga kata "Book" dan "book" dianggap sama, dan tanda baca tidak memengaruhi perhitungan kesamaan. `strip()` menghilangkan spasi berlebih.

4.  **Vectorization (Representasi Fitur Teks):** Mengubah teks menjadi representasi numerik yang dapat dimengerti oleh algoritma Machine Learning.

    * **Alasan:** **TF-IDF (Term Frequency-Inverse Document Frequency)** adalah metode yang efektif untuk menilai seberapa penting sebuah kata dalam dokumen relatif terhadap korpus. Ini membantu model memahami relevansi kata-kata kunci dalam setiap buku. Penggunaan `stop_words='english'` akan menghapus kata-kata umum bahasa Inggris (seperti "the", "a", "is") yang tidak memberikan banyak informasi tentang konten buku. `max_features=5000` membantu mengelola dimensi matriks, fokus pada 5000 kata paling penting, yang mengurangi kompleksitas komputasi dan *noise*.

---

## 5. Modeling and Result

Pada tahap ini, kita akan membangun model Content-based Filtering menggunakan Cosine Similarity dan menyajikan hasilnya.

### 5.1. Content-based Filtering Model

**Algoritma:** Cosine Similarity

**Cara Kerja:**
Setelah matriks TF-IDF dari konten buku (`tfidf_matrix`) dibuat, kami menghitung kesamaan kosinus antara setiap buku. Kesamaan kosinus mengukur sudut antara dua vektor non-nol. Nilai Cosine Similarity berkisar dari 0 (tidak ada kesamaan) hingga 1 (kesamaan sempurna). Semakin tinggi nilai kesamaan kosinus (mendekati 1), semakin mirip kedua buku tersebut.

**Contoh Hasil Rekomendasi:**
Output lengkap dari rekomendasi berikut dapat dilihat pada file Jupyter Notebook (.ipynb).

* **Rekomendasi untuk buku "The Hobbit":**

![Rekomendasi Buku The Hobbit](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/The%20hobbit.png?raw=true)

* **Rekomendasi untuk buku "Pride and Prejudice":**

![Rekomendasi Buku Pride and Prejudice](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/Rekomendasi%20the%20habbit.png?raw=true)

* **Rekomendasi untuk buku "The Da Vinci Code":**

![Rekomendasi Buku The Da Vinci Code](https://github.com/Rinarsm/dicoding_assets_sistem_rekomendasi/blob/main/Vinci.png?raw=true)


**Kelebihan Pendekatan Content-based Filtering:**
* **Transparansi:** Rekomendasi mudah dijelaskan karena didasarkan pada fitur item yang jelas (misalnya, judul, penulis, kata kunci).
* **Mengatasi Cold-Start Item:** Mampu merekomendasikan buku baru yang belum memiliki rating dari pengguna, selama fitur kontennya tersedia.
* **Personalisasi Awal:** Memberikan rekomendasi yang spesifik berdasarkan preferensi eksplisit pengguna terhadap satu atau beberapa item.
* **Tidak Memerlukan Data Interaksi Pengguna:** Cukup dengan data metadata buku, tidak perlu data rating atau interaksi antar pengguna.

**Kekurangan Pendekatan Content-based Filtering:**
* **Over-specialization:** Cenderung merekomendasikan item yang sangat mirip dengan apa yang sudah disukai pengguna, yang dapat membatasi penemuan item baru yang beragam atau tidak terduga (*serendipity*).
* **Kualitas Fitur:** Kualitas rekomendasi sangat bergantung pada kekayaan dan akurasi fitur konten yang tersedia. Jika fitur konten kurang atau tidak representatif, rekomendasi bisa kurang relevan.
* **Membutuhkan Data Konten yang Baik:** Jika buku tidak memiliki deskripsi, genre, atau penulis yang jelas, maka sulit untuk membuat rekomendasi yang akurat.

---

## 6. Evaluation

### Metrik Evaluasi yang Digunakan

Untuk mengevaluasi kinerja model rekomendasi Content-based Filtering, kita akan menggunakan:

1.  **Top-N Recommendation (Kualitatif/Subjektif)**
    * **Cara Kerja:** Evaluasi ini dilakukan secara subjektif dengan melihat kualitas dan relevansi dari Top-N rekomendasi yang dihasilkan oleh model. Kami akan menganalisis apakah rekomendasi tersebut masuk akal dan sesuai dengan ekspektasi jika kami memahami konten buku yang dijadikan input.
    * **Alasan:** Untuk sistem rekomendasi berbasis konten murni, di mana tidak ada rating yang diprediksi untuk dibandingkan, evaluasi kualitatif adalah cara yang paling langsung untuk menilai seberapa baik model menemukan kesamaan semantik.

2.  **Precision@K (Kuantitatif)**
    * **Formula:** Precision@K = (Jumlah item relevan dalam Top-K rekomendasi) / K
    * **Cara Kerja:** Precision@K mengukur proporsi item relevan di antara K item teratas yang direkomendasikan. Dalam konteks Content-based Filtering tanpa data rating pengguna, 'relevansi' didefinisikan secara heuristik. Untuk proyek ini, buku-buku dianggap 'relevan' jika `average_rating` mereka lebih besar atau sama dengan 4.0. Metrik ini memberikan nilai kuantitatif tentang seberapa banyak rekomendasi teratas yang benar-benar relevan berdasarkan kriteria yang ditetapkan.
    * **Alasan:** Metrik ini diperlukan untuk memberikan penilaian yang lebih objektif dan terukur terhadap kinerja model, sesuai dengan persyaratan submission. Meskipun definisi 'relevan' adalah asumsi, ini memungkinkan kita untuk mengkuantifikasi relevansi rekomendasi model.

### Hasil Proyek Berdasarkan Metrik Evaluasi

Output lengkap dari perhitungan Precision@K dan contoh rekomendasi dapat dilihat pada file Jupyter Notebook (.ipynb).

**Untuk Content-based Filtering (Kuantitatif - Precision@K):**

Berdasarkan perhitungan Precision@K dengan K=10 (Top-10 rekomendasi) dan definisi relevansi (buku dengan `average_rating >= 4.0`), kami mendapatkan hasil sebagai berikut:

* **Precision@10 for 'The Hobbit': 0.6000** menunjukkan bahwa **6** dari 10 rekomendasi teratas untuk "The Hobbit" memiliki `average_rating` 4.0 atau lebih.
* **Precision@10 for 'Pride and Prejudice': 0.2000** menunjukkan bahwa **2** dari 10 rekomendasi teratas untuk "Pride and Prejudice" memiliki `average_rating` 4.0 atau lebih.
* **Precision@10 for 'The Da Vinci Code': 0.5000** menunjukkan bahwa **5** dari 10 rekomendasi teratas untuk "The Da Vinci Code" memiliki `average_rating` 4.0 atau lebih.
* **Precision@10 for 'Harry Potter and the Sorcerer's Stone': 1.0000** menunjukkan bahwa **10** dari 10 rekomendasi teratas untuk "Harry Potter and the Sorcerer's Stone" memiliki `average_rating` 4.0 atau lebih.
* **Precision@10 for 'The Great Gatsby': 0.6000** menunjukkan bahwa **6** dari 10 rekomendasi teratas untuk "The Great Gatsby" memiliki `average_rating` 4.0 atau lebih.
* **Average Precision@10 across evaluated books: 0.5800** menunjukkan rata-rata keseluruhan tingkat relevansi (berdasarkan `average_rating`) dari rekomendasi Top-10 yang dihasilkan oleh model.

Nilai Precision@K ini mencerminkan kemampuan model Content-based untuk merekomendasikan buku-buku yang tidak hanya serupa secara konten, tetapi juga secara umum dianggap 'berkualitas tinggi' oleh komunitas pembaca Goodreads. Ini memberikan bukti kuantitatif tambahan tentang kinerja model.

---

### Kesimpulan Evaluasi

Pendekatan **Content-based Filtering** berhasil membangun sistem rekomendasi buku yang efektif dalam menyarankan buku-buku berdasarkan kesamaan konten (judul dan penulis). Model ini mampu memberikan rekomendasi yang relevan dan logis, terutama untuk buku-buku yang memiliki seri atau penulis yang konsisten.

Meskipun model ini unggul dalam menangani *cold-start item* dan memberikan rekomendasi yang mudah dijelaskan, perlu dicatat bahwa potensinya terbatas pada informasi konten yang tersedia. Untuk sistem yang lebih kompleks, integrasi dengan fitur lain seperti genre atau deskripsi yang lebih detail dapat meningkatkan keberagaman rekomendasi. Namun, untuk tujuan proyek ini, Content-based Filtering terbukti menjadi solusi yang kuat dan memadai.

---