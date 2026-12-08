# Pengaruh Token Penanda Paralinguistik Tekstual terhadap Kinerja IndoBERT dalam Klasifikasi Emosi Ulasan Produk Tokopedia

Repositori ini berisi **kode eksperimen, *tuning*, evaluasi statistik, dan visualisasi** untuk penelitian skripsi S1 Informatika mengenai klasifikasi lima kelas emosi (*Anger*, *Fear*, *Happy*, *Love*, *Sadness*) pada ulasan produk Tokopedia berbahasa Indonesia menggunakan model pralatih `indobenchmark/indobert-base-p1`.

> Repositori ini **terpisah dari repositori aplikasi *deployment* (Streamlit)**. Untuk menjalankan antarmuka demo klasifikasi ulasan, lihat repositori *deployment*:
> **https://github.com/destadrns/streamlit-indobert-emotion**

---

## Ruang Lingkup Eksperimen

Penelitian menguji apakah penyisipan token penanda paralinguistik tekstual ke dalam teks masukan sebelum tokenisasi membantu IndoBERT (*uncased*) membedakan lima emosi ulasan produk pada dataset **PRDECT-ID** (`5.273` ulasan akhir setelah pembersihan karakter tidak wajar dan penghapusan duplikat/konflik label).

### Lima Jenis Token Penanda (*Regular Expression*)

| Token Penanda | Sinyal yang Dideteksi | Pola *Regular Expression* |
|---|---|---|
| `[KAPITAL]` | Kata berhuruf kapital penuh (minimal 4 huruf) | `\b[A-Z]{4,}\b` |
| `[SERU]` | Tanda seru tunggal | `(?<!!)!(?!!)` |
| `[SERU_TUMPUK]` | Tanda seru bertumpuk (minimal 2 kali) | `!{2,}` |
| `[TANYA]` | Tanda tanya tunggal | `(?<!\?)\?(?!\?)` |
| `[ULANG]` | Huruf yang diulang minimal 3 kali berturut-turut | `([A-Za-z])\1{2,}` |

### Tujuh Skenario Pengujian (70 Putaran)

Seluruh skenario dievaluasi pada pembagian *stratified 5-fold cross-validation* dengan dua *seed* (`42` dan `43`; 10 putaran per skenario) memakai konfigurasi pelatihan seragam hasil *tuning* (`LR 5e-6`, *batch size* `32`, *dropout* `0,2`, *weight decay* `0,1`, *label smoothing* `0,1`, `10 epoch`, *class weighting*):

1. **Baseline:** teks ulasan tanpa token penanda.
2. **Paralinguistik (semua penanda):** menyisipkan kelima jenis token penanda secara bersama-sama.
3. **Lima skenario ablasi satu penanda:** masing-masing hanya menyisipkan `[KAPITAL]`, `[SERU]`, `[SERU_TUMPUK]`, `[TANYA]`, atau `[ULANG]`.

---

## Ringkasan Hasil Utama

| Skenario | Macro-F1 | Weighted F1 | Akurasi | Selisih Macro-F1 vs Baseline |
|---|---:|---:|---:|---:|
| Baseline | 0,6677 ± 0,0119 | 0,6970 ± 0,0105 | 0,6973 ± 0,0101 | — |
| Semua penanda | **0,6790 ± 0,0111** | **0,7054 ± 0,0106** | **0,7055 ± 0,0105** | **+0,0112** (10/10 pasangan) |
| Hanya `[KAPITAL]` | 0,6777 ± 0,0114 | 0,7044 ± 0,0108 | 0,7045 ± 0,0108 | +0,0099 (10/10 pasangan) |
| Hanya `[SERU_TUMPUK]` | 0,6683 ± 0,0131 | 0,6968 ± 0,0126 | 0,6970 ± 0,0123 | +0,0005 (6/10 pasangan) |
| Hanya `[SERU]` | 0,6670 ± 0,0138 | 0,6964 ± 0,0119 | 0,6968 ± 0,0113 | −0,0007 (6/10 pasangan) |
| Hanya `[TANYA]` | 0,6663 ± 0,0121 | 0,6958 ± 0,0106 | 0,6962 ± 0,0100 | −0,0015 (4/10 pasangan) |
| Hanya `[ULANG]` | 0,6658 ± 0,0125 | 0,6953 ± 0,0117 | 0,6957 ± 0,0112 | −0,0019 (4/10 pasangan) |

- **Kenaikan terbesar per emosi:** kelas *Anger* naik **+0,0329** F1 (meningkat pada 9/10 pasangan pengujian), diikuti *Fear* (+0,0141).
- **Uji statistik (*Bayesian correlated t-test*, `ρ = 0,20`, `ROPE ±0,01`):** peluang selisih Macro-F1 positif mencapai `99,78%` dan peluang melampaui batas praktis `+0,01` sebesar `65,68%`.
- **Kontribusi per penanda:** `[KAPITAL]` menyumbang kenaikan terbesar karena memulihkan informasi kapitalisasi yang diseragamkan oleh *tokenizer uncased* IndoBERT (`71` perbaikan prediksi berbanding `16` kesalahan baru pada ulasan berkapital). Empat penanda lain paling mungkin berada dalam rentang kesetaraan praktis (`96,31%`–`99,59%`).

---

## Struktur Repositori

```text
indobert-paralinguistic-emotion/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/README.md               # tautan unduh dataset mentah PRDECT-ID (DOI)
│   └── processed/                  # 02_data_bersih.csv & 03_data_siap.csv (5.273 ulasan)
├── notebooks/
│   ├── 01_data_understanding.ipynb # EDA data mentah
│   ├── 02_persiapan_data.ipynb     # pembersihan karakter, duplikat/konflik, & stratified fold
│   ├── 03_penandaan_teks.ipynb     # penyisipan 5 token penanda & variasi 1-penanda
│   ├── 04_pelatihan.ipynb          # pelatihan final 7 skenario × 10 putaran (Google Colab T4)
│   ├── 05_evaluasi.ipynb           # metrik berpasangan, ablasi, & Bayesian correlated t-test
│   ├── 06_visualisasi.ipynb        # pembuatan seluruh grafik & tabel evaluasi
│   └── 07_model_demo.ipynb         # pelatihan ulang model tunggal untuk deployment Streamlit
├── tuning/
│   ├── T1_tuning_putaran1.ipynb    # penyetelan hyperparameter putaran 1–4 (Colab T4)
│   ├── T2_tuning_putaran2.ipynb
│   ├── T3_tuning_putaran3.ipynb
│   ├── T4_tuning_putaran4.ipynb
│   ├── T5_ringkasan_tuning.ipynb   # ringkasan kurva loss sebelum vs sesudah tuning
│   └── hasil/                      # seluruh log dan ringkasan CSV hasil tuning
└── outputs/
    ├── tables/                     # seluruh tabel hasil eksperimen (.csv)
    ├── figures/                    # grafik hasil EDA, pelatihan, evaluasi, & demo (.png)
    └── predictions/
        └── 04_prediksi.csv         # 73.822 prediksi uji (5.273 × 2 seed × 7 skenario)
```

---

## Cara Menjalankan

1. Pasang dependensi Python:
   ```bash
   pip install -r requirements.txt
   ```
2. Jika ingin menjalankan ulang dari tahap awal (`01_data_understanding.ipynb`), unduh `PRDECT-ID Dataset.csv` mengikuti petunjuk di `data/raw/README.md`.
3. Untuk mereplikasi evaluasi dan grafik langsung dari hasil prediksi tersimpan, jalankan berurutan:
   - `notebooks/05_evaluasi.ipynb`
   - `notebooks/06_visualisasi.ipynb`
4. Pelatihan final `notebooks/04_pelatihan.ipynb` (70 putaran, ±4 jam pada GPU NVIDIA Tesla T4 di Google Colab) dan `tuning/T1`–`T4` sudah menyimpan seluruh keluaran di `outputs/` dan `tuning/hasil/`.

### Lingkungan Eksperimen

- **Pelatihan final & *tuning*:** Google Colab (NVIDIA Tesla T4), Python `3.13.16`, PyTorch `2.14.1+cu130` (CUDA `13.0`), Transformers `5.22.1`, scikit-learn `1.6.1`, pandas `2.2.3`, NumPy `2.4.6`.
- **Penyiapan data, evaluasi, visualisasi, & pelatihan model demo:** Laptop Windows 11 (AMD Ryzen 7 7840HS, 16 GB DDR5, NVIDIA GeForce RTX 4060 Laptop GPU 8 GB), Python `3.13.3`, SciPy `1.17.0`, Matplotlib `3.10.8`.
- **Model pralatih:** `indobenchmark/indobert-base-p1` pada komit `c2cd0b51ddce6580eb35263b39b0a1e5fb0a39e2`.

---

## Sumber Dataset

R. Sutoyo, S. Achmad, A. Chowanda, E. W. Andangsari, and S. M. Isa, *"PRDECT-ID: Indonesian product reviews dataset for emotions classification tasks,"* Data in Brief, vol. 44, Art. no. 108554, 2022. DOI: https://doi.org/10.17632/574v66hf2v.1

---

**Penulis**  
Desta Adriyan Saputra (NIM 23.11.5731)  
Program Studi S1 Informatika, Universitas Amikom Yogyakarta
