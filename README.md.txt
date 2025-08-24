# ♟️ Analisis Strategi Pembukaan Catur

![GitHub last commit](https://img.shields.io/github/last-commit/renskiesql13/Analisis-Opening-Catur)
![License](https://img.shields.io/badge/License-MIT-green)

![Sebuah papan catur dengan bidak yang sudah tersusun](images/banner-catur.jpg)
*Foto oleh [Eugene Chystiakov](https://unsplash.com/id/@eugenechystiakov) di Unsplash*

Pernahkah Anda bertanya-tanya, apakah strategi pembukaan catur yang digunakan oleh para master benar-benar efektif untuk pemain pemula seperti kita? Proyek ini lahir dari rasa penasaran tersebut. Saya menganalisis lebih dari 20.000 data permainan catur untuk menemukan jawabannya.

---
## 📜 Daftar Isi
1.  [Tujuan Proyek](#-tujuan-proyek)
2.  [Dataset](#-dataset)
3.  [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
4.  [Cara Menjalankan Proyek](#-cara-menjalankan-proyek)
5.  [Alur Analisis & Temuan Kunci](#-alur-analisis--temuan-kunci)
6.  [Kesimpulan](#-kesimpulan)
7.  [Rencana Pengembangan](#-rencana-pengembangan-future-work)
8.  [Cara Berkontribusi](#-cara-berkontribusi)
9.  [Kontak](#-kontak)

---
## 🎯 Tujuan Proyek

Proyek ini bertujuan untuk menggali data dan menjawab beberapa pertanyaan kunci:
* **Pola Popularitas:** Pembukaan catur apa yang paling populer di setiap level keahlian (Pemula, Menengah, Mahir)?
* **Tingkat Efektivitas:** Apakah pembukaan yang populer juga ampuh untuk menang?
* **Menguji Hipotesis:** Apakah benar pembukaan yang rumit seperti *Sicilian Defense* lebih efektif jika dimainkan oleh pemain dengan rating tinggi?

---
## 📊 Dataset

Analisis ini menggunakan dataset publik "Chess Game Dataset" yang tersedia di Kaggle.

* **Sumber:** [Kaggle Chess Game Dataset](https://www.kaggle.com/datasets/datasnaek/chess)
* **Konten:** Berisi data lebih dari 20.000 permainan catur dari Lichess.
* **Fitur Utama:** `player ratings`, `opening_name`, `victory_status`, `winner`, dan `turns`.

Dataset `games.csv` disertakan di dalam folder `/data` untuk kemudahan reproduksi analisis.

---
## 💻 Teknologi yang Digunakan

Proyek ini dibangun menggunakan beberapa teknologi dan library populer di dunia data science:

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3776AB?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=seaborn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white)

---
## 🚀 Cara Menjalankan Proyek

Jika Anda ingin mencoba analisis ini di komputer Anda, ikuti langkah-langkah berikut:

1. 1.  **Clone repositori ini:**
    ```bash
    git clone [https://github.com/renskiesql13/Analisis-Opening-Catur.git](https://github.com/renskiesql13/Analisis-Opening-Catur.git)
    cd Analisis-Opening-Catur
    ```
2.  **Buat virtual environment (opsional, tapi sangat disarankan):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # Untuk Windows: venv\Scripts\activate
    ```
3.  **Instal semua library yang dibutuhkan:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Jalankan Jupyter Notebook:**
    Buka dan jalankan file `analisis_catur.ipynb` yang ada di dalam folder `notebooks/`.

---
## 📊 Alur Analisis & Temuan Kunci

Saya memulai dengan membersihkan data, lalu membaginya ke dalam tiga grup pemain. Dari situ, saya menemukan beberapa wawasan menarik:

### Temuan 1: Selera Pemain Berkembang Seiring Keahlian
Ternyata, pilihan pembukaan sangat berbeda di setiap level. Pemain **Pemula** cenderung memilih pembukaan yang aman dan simpel. Sebaliknya, pemain **Mahir** lebih sering menggunakan pembukaan yang kompleks dan tajam untuk mencari keunggulan.

![Grafik Popularitas Pembukaan](images/popularitas_menengah.png)
*Contoh popularitas pembukaan di level Menengah.*

### Temuan 2: Efektivitas adalah Kunci, Bukan Sekadar Popularitas
Tidak semua pembukaan populer itu efektif. Data menunjukkan:
* Untuk **Putih**, **Queen's Gambit** adalah pilihan solid yang konsisten memberikan peluang menang lebih tinggi.
* Untuk **Hitam**, **Sicilian Defense** menjadi senjata andalan untuk meredam serangan dan membalikkan keadaan.

![Grafik Efektivitas Pembukaan](images/efektivitas_mahir.png)
*Contoh efektivitas pembukaan di level Mahir.*

### Temuan 3: Hipotesis Terbukti!
Data secara jelas membuktikan bahwa tingkat kemenangan **Sicilian Defense** untuk Hitam **naik secara signifikan** seiring dengan rating pemain (dari ~47% di level Pemula hingga ~52% di level Mahir). Ini mengonfirmasi bahwa strategi yang kompleks memang membutuhkan keahlian tinggi.

---
## 🏁 Kesimpulan

Proyek ini menunjukkan bahwa dalam catur (dan mungkin banyak hal lain), tidak ada satu strategi "terbaik" yang mutlak. Strategi yang paling efektif adalah yang sesuai dengan level keahlian dan pemahaman kita.

---
## 🚀 Rencana Pengembangan (Future Work)

Proyek ini masih bisa dikembangkan lebih lanjut. Beberapa ide untuk masa depan:

* **Model Prediktif:** Membangun model *machine learning* untuk memprediksi pemenang pertandingan.
* **Analisis Waktu:** Menganalisis bagaimana kontrol waktu yang berbeda (*blitz*, *rapid*, *classical*) memengaruhi akurasi.
* **Dashboard Interaktif:** Membuat dashboard menggunakan Streamlit atau Plotly Dash agar pengguna bisa mengeksplorasi data secara interaktif.

---
## 🤝 Cara Berkontribusi

Saya sangat terbuka untuk masukan dan kontribusi! Jika Anda punya ide atau menemukan bug, silakan lihat panduan di [CONTRIBUTING.md](CONTRIBUTING.md).

---
## 📬 Kontak

Jika Anda punya pertanyaan, masukan, atau ingin berdiskusi, jangan ragu untuk menghubungi saya:

* **GitHub:** https://github.com/renskiesql13
* **LinkedIn:** https://www.linkedin.com/in/clive-moren-73705b294/
* **Email:** clivemoren13@gmail.com