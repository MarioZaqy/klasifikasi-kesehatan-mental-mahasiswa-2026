# Klasifikasi Tingkat Keparahan Depresi dan Kecemasan pada Data Survei Mahasiswa Indonesia 2026

**Project Akhir Mata Kuliah Kecerdasan Artifisial**  
Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya (UNESA)

**Kelas 2025E – Kelompok 1**
1. **Revaldo Meisya Nadin Rifai** (25031554064) — Pengumpulan & pengolahan data, EDA, praproses awal, proposal & laporan.
2. **Mario Zaqy Astamar Putra** (25031554179) — Pemodelan (praproses lanjutan/pipeline, baseline, KNN), pengujian & analisis hasil, bahan presentasi & koordinator laporan akhir.
3. **Hafizh Akmalian Putra Pambudi** (25031554104) — Pemodelan & evaluasi (Regresi Logistik, Soft Voting, evaluasi akhir), interpretasi hasil, proposal & laporan.

**Dosen Pengampu:** Kartika Chandra Dewi, S.Si., M.Si.

---

## Ringkasan Project
Project ini membangun dan membandingkan model klasifikasi multikelas untuk mengelompokkan 10.000 data survei mahasiswa Indonesia ke dalam empat tingkat keparahan yang berurutan: **Minimal (0)**, **Ringan (1)**, **Sedang (2)**, dan **Berat/Kritis (3)**.

- **Dataset:** [Kesehatan Mental Mahasiswa Gen-Z Indonesia 2026 (Kaggle)](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-kesehatan-mental-gen-z-akademik-2026) — 10.000 responden × 29 kolom (0 *missing value*, 0 duplikat; kelas tidak seimbang: Sedang 53,7%, Ringan 22,2%, Berat/Kritis 14,4%, Minimal 9,7%).
- **Anti-*Data Leakage* Ketat:**
  - 4 kolom bocor (`penalaran_psikologis_cot`, `posterior_confidence`, `indeks_beban_stres_kumulatif`, `skor_resiliensi_psikologis`) dikeluarkan berdasarkan makna kolom & bukti eksplisit teks `penalaran_psikologis_cot` sebelum pembagian data, lalu dikonfirmasi pada 8.000 data latih menggunakan korelasi Spearman dan rentang nilai per kelas.
  - 38 provinsi kampus dikelompokkan ke 6 wilayah geografis baku → tersisa 21 fitur (14 numerik, 7 kategori; 54 kolom sesudah One-Hot Encoding).
  - Seluruh praproses lanjutan (`CappingIQR` pada 5 fitur kontinu → `StandardScaler` → `[SMOTENC di S2]` → `OneHotEncoder`) dijalankan di dalam `ImbPipeline` pada setiap lipatan *5-fold Stratified Cross-Validation*.
- **Model & 3 Skenario Penanganan Imbalance (*Pair-to-Pair*):**
  - **Baseline tunggal:** `DummyClassifier(strategy='most_frequent')`.
  - **Model utama:** K-Nearest Neighbors (KNN), Regresi Logistik Multinomial, dan Soft Voting Ensemble (`LR + KNN`).
  - **S1 (Tanpa Penanganan):** Data latih asli.
  - **S2 (SMOTENC — *Level Data*):** `SMOTENC(k_neighbors=5)` di dalam `ImbPipeline` sebelum OHE.
  - **S3 (Class Weighting — *Level Algoritma*):** Bobot kelas $w_c = n / (K \cdot n_c)$ tanpa data sintetis (`class_weight='balanced'` pada LR, wrapper `KNNBerbobotKelas` pada KNN, dan gabungannya pada Soft Voting).

---

## Ringkasan Hasil Utama (2.000 Data Uji)

| Model | Macro F1 | Balanced Acc. | QWK | Accuracy | Recall Berat/Kritis |
|---|---:|---:|---:|---:|---:|
| **LR S1 (Tanpa)** | **0,8340** | 0,8280 | **0,8720** | **0,8490** | 0,9024 |
| **Voting S1 (Tanpa)** | 0,8310 | 0,8162 | 0,8678 | 0,8485 | 0,8850 |
| **Voting S3 (Class Weight)** | **0,8287** | **0,8725** | 0,8669 | 0,8360 | **0,9652** |
| LR S2 (SMOTENC) | 0,8279 | 0,8534 | 0,8629 | 0,8360 | 0,9373 |
| Voting S2 (SMOTENC) | 0,8272 | 0,8587 | 0,8640 | 0,8355 | 0,9408 |
| LR S3 (Class Weight) | 0,8268 | 0,8672 | 0,8639 | 0,8330 | 0,9617 |
| KNN S1 (Tanpa) | 0,7194 | 0,6860 | 0,7975 | 0,7810 | 0,6829 |
| KNN S3 (Class Weight) | 0,6913 | 0,7748 | 0,7789 | 0,7070 | 0,9408 |
| KNN S2 (SMOTENC) | 0,6343 | 0,7380 | 0,7463 | 0,6405 | 0,9686 |
| Dummy (Baseline) | 0,1747 | 0,2500 | 0,0000 | 0,5370 | 0,0000 |

**Temuan Kunci:**
- **Regresi Logistik** jauh mengungguli KNN di seluruh skenario (+0,11 hingga +0,19 Macro F1).
- **Soft Voting S3** (`LR : KNN = 2 : 1`) mencapai rata-rata Macro F1 validasi silang tertinggi (`0,8286 ± 0,0072`) serta **Balanced Accuracy tertinggi (`0,8725`)** dan **recall kelas Berat/Kritis `0,9652`** pada data uji.
- **S3 (Class Weighting, *level algoritma*)** secara konsisten lebih efektif dan efisien dibandingkan **S2 (SMOTENC, *level data*)**.
- Faktor paling berpengaruh: **frekuensi keluhan somatik mingguan**, **skor kecemasan akademik**, **golongan UKT**, dan **durasi tidur harian** (protektif).

---

## Struktur Repositori
- `Kecerdasan_artifisial.ipynb` — Notebook lengkap Google Colab (EDA, praproses anti-leakage, pipeline, baseline, tuning 3 skenario, evaluasi & interpretasi).
- `Proposal_v17_bersih.docx` — Proposal final (revisi v17).
- `Laporan_Akhir_final.docx` — Laporan akhir lengkap beserta visualisasi hasil.

> *Catatan:* Seluruh hasil pada repositori ini ditujukan untuk keperluan analisis akademik dan **tidak dimaksudkan sebagai alat diagnosis klinis**.
