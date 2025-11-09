## 🕌 ANALISIS ALGORITMA BERT UNTUK PENCOCOKAN AYAT AL QURAN BERDASARKAN UNGKAPAN PERASAAN PENGGUNA

Sistem ini dikembangkan sebagai bagian dari penelitian tugas akhir berjudul
**“Implementasi Algoritma BERT untuk Pencocokan Ayat Al-Qur’an Berdasarkan Ungkapan Perasaan Pengguna”**
oleh **Arih Adilah Hasan**, Jurusan Teknik Informatika, UIN Sunan Gunung Djati Bandung.

---

## 📘 Deskripsi Proyek

Proyek ini bertujuan untuk membantu pengguna Muslim menemukan **ayat Al-Qur’an yang relevan dengan kondisi emosional mereka**.
Sistem menggunakan pendekatan **Semantic Textual Similarity (STS)** berbasis **IndoBERT**, yaitu model bahasa transformer yang telah dilatih khusus untuk Bahasa Indonesia.

Pengguna dapat memasukkan ungkapan perasaan atau curhatan dalam bentuk teks, dan sistem akan menampilkan ayat Al-Qur’an yang paling sesuai secara **semantik dan kontekstual**.

---

## 🧠 Arsitektur Sistem

Proyek ini menggunakan arsitektur *transformer-based model* dengan tahapan berikut:

1. **Preprocessing**

   * Normalisasi teks
   * Tokenisasi menggunakan IndoBERT tokenizer
   * Padding & truncating

2. **Modeling**

   * Model dasar: `IndoBERT-base` dari Hugging Face
   * Fine-tuning pada dataset curhatan–ayat berjumlah 4.137 pasang data
   * Optimizer: AdamW (`lr=2e-5`, `batch_size=32`, `epoch=45`)
   * Evaluasi: Recall@K, Mean Reciprocal Rank (MRR), dan Cosine Similarity

3. **Output System**

   * Menampilkan daftar ayat teratas yang paling relevan dengan curhatan pengguna

---

## 📊 Hasil Eksperimen

Model terbaik dicapai pada skenario ke-5 dengan konfigurasi `epoch=45`, `batch_size=32`.

| Metrik            | Nilai  |
| ----------------- | ------ |
| Recall@1          | 0.8307 |
| Recall@3          | 0.8889 |
| MRR               | 0.8564 |
| Cosine Similarity | 0.7097 |

Hasil ini menunjukkan bahwa model mampu memahami hubungan semantik antara teks curhatan dan ayat terjemahan secara efektif.

---

## 📂 Struktur Folder

```
📁 QurEmotionMatch
│
├── data/
│   ├── ayat_quran.csv
│   ├── curhatan_dataset.csv
│
├── models/
│   ├── indoBERT_finetuned/
│
├── notebooks/
│   ├── training.ipynb
│   ├── evaluation.ipynb
│
├── app/
│   ├── main.py
│   ├── utils.py
│
└── README.md
```

---

## ⚙️ Instalasi

Pastikan Anda memiliki Python ≥ 3.8.
Lalu jalankan perintah berikut:

```bash
git clone https://github.com/arih-adilah/QurEmotionMatch.git
cd QurEmotionMatch
pip install -r requirements.txt
```

Daftar library utama:

```bash
transformers
torch
pandas
scikit-learn
numpy
```

---

## 🚀 Cara Menjalankan

Untuk menjalankan demo lokal:

```bash
python app/main.py
```

Untuk pelatihan model:

```bash
python notebooks/training.ipynb
```

---

## 🧩 Evaluasi Model

Tiga metrik evaluasi utama digunakan:

* **Recall@K** – mengukur seberapa banyak ayat relevan yang muncul di top-K hasil.
* **MRR (Mean Reciprocal Rank)** – menilai posisi relatif dari hasil yang paling relevan.
* **Cosine Similarity** – mengukur kedekatan semantik antar embedding curhatan dan ayat.

---

## 🕋 Dataset

Dataset terdiri dari:

* **6.236 ayat Al-Qur’an dan terjemahannya** (diambil dari [quran.com](https://quran.com))
* **4.137 pasang curhatan pengguna** dan ayat yang relevan (disusun manual)

Dataset tidak bersifat publik demi menjaga sensitivitas konten keagamaan, namun dapat disediakan untuk keperluan akademik.

---

## 🧑‍💻 Kontributor

* **Arih Adilah Hasan** – Peneliti & Pengembang Utama
* **Dr. Mohammad Irfan, M.T.** – Pembimbing I
* **Nur Lukman, M.Kom.** – Pembimbing II

---

## 📜 Lisensi

Proyek ini dilisensikan di bawah lisensi **MIT**.
Anda bebas menggunakan, memodifikasi, dan mendistribusikan ulang kode ini untuk keperluan riset dan pendidikan.

---

## 💡 Capaian Penelitian

* Mengimplementasikan IndoBERT dalam konteks Islamic NLP
* Menghadirkan sistem pencocokan ayat berdasarkan makna, bukan kata kunci
* Menjadi salah satu pendekatan awal penerapan semantic similarity dalam domain keagamaan
