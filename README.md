## Perbandingan Model Deep Learning untuk Deteksi Intrusi Jaringan Menggunakan CIC-IDS2017# Perbandingan Model Deep Learning untuk Deteksi Intrusi Jaringan Menggunakan CIC-IDS2017
 
## Deskripsi Penelitian
Repository ini merupakan dokumentasi penelitian UAS Deep Learning yang membandingkan empat arsitektur deep learning untuk mendeteksi intrusi jaringan (Intrusion Detection System/IDS).

## Dataset
Penelitian menggunakan dataset CIC-IDS2017 dari Canadian Institute for Cybersecurity.

Sumber dataset:
https://www.unb.ca/cic/datasets/ids-2017.html

Dataset diproses menggunakan teknik sampling untuk menyesuaikan kapasitas komputasi Google Colab.

- Data setelah sampling dan pembersihan: 28.746 baris
- Jumlah fitur: 70
- Kelas: BENIGN dan ATTACK

Dataset asli tidak disertakan dalam repository ini.

## Metode
Empat model yang dibandingkan:
1. Artificial Neural Network (ANN)
2. Convolutional Neural Network (CNN)
3. Long Short-Term Memory (LSTM)
4. CNN-LSTM

## Hasil Evaluasi

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| ANN | 98.21% | 94.07% | 96.13% | 95.09% |
| CNN | 96.94% | 91.07% | 92.01% | 91.54% |
| LSTM | 95.32% | 81.26% | 96.13% | 88.08% |
| CNN-LSTM | 92.02% | 71.51% | 92.53% | 80.67% |

ANN memperoleh F1-Score tertinggi sebesar 95.09% pada eksperimen ini.

## Struktur Repository

- `UAS_Deep_Learning_Faza_Lailan.ipynb` — Notebook eksperimen Google Colab.
- `README.md` — Dokumentasi penelitian.
- `LICENSE` — Lisensi repository.
- `.gitignore` — Daftar file yang diabaikan Git.

## Teknologi
- Python
- Google Colab
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Cara Menjalankan
1. Unduh notebook dari repository.
2. Buka Google Colab.
3. Upload notebook atau buka melalui GitHub.
4. Siapkan dataset CIC-IDS2017 sesuai petunjuk notebook.
5. Jalankan setiap sel secara berurutan.

## Penulis
Faza Lailan

## Lisensi
MIT License

## Referensi Dataset
Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization. *ICISSP*.
