# Chatbot RAG Pedoman Akademik, Skripsi, dan Magang (FTI UAJY)

Chatbot berbasis **Retrieval-Augmented Generation (RAG)** yang menjawab pertanyaan berdasarkan tiga dokumen:
- Pedoman Akademik Fakultas Teknologi Industri UAJY 2026-2027
- Pedoman Skripsi 2024
- Pedoman Magang 2025

Jawaban hanya berdasarkan isi dokumen. Jika informasi tidak ada, chatbot menolak menjawab. Jika pertanyaan ambigu, chatbot meminta klarifikasi.

## Tautan

- Aplikasi (Streamlit Cloud): https://projek-uas-pmakeldl.streamlit.app/
- Dataset (3 PDF korpus): https://drive.google.com/drive/folders/1J76xQPizBUR5RESW9mCgt6UJ9OKuyj_m?usp=sharing
- Repository: https://github.com/IvanildoPrasetya/Projek-UAS-PM_A_KelDL
- 
## Hasil evaluasi (test set 20 pertanyaan: 17 dalam cakupan, 3 di luar cakupan atau ambigu)

Recall dan Precision setelah deduplikasi dan hybrid retrieval:

| k | Recall@k | Precision@k |
| --- | --- | --- |
| 1 | 0,65 | 0,65 |
| 3 | 0,76 | 0,37 |
| 4 | 0,82 | 0,31 |
| 5 | 0,88 | 0,29 |
| 8 | 0,94 | 0,20 |
| 10 | 0,94 | 0,16 |

Perbandingan dengan evaluasi awal (embedding saja, tanpa deduplikasi, k = 4):

| Metrik | Awal | Sekarang |
| --- | --- | --- |
| Recall@4 | 0,71 | 0,82 |
| Recall@10 | 0,88 | 0,94 |
| Rata-rata kebenaran (0-5) | 3,30 | 4,35 |
| Rata-rata grounding (0-5) | 4,60 | 4,70 |

Evaluasi retrieval dihitung pada k = 1, 3, 4, 5, 8, 10. Generasi jawaban di notebook dan di aplikasi memakai k = 8. Analisis kegagalan lengkap ada di notebook (bagian 9).

## Struktur repository

```
.
Notebook_RAG_CHAT_A_KelDL.ipynb
MODEL_RAG_CHAT_KelDL.h5
MainStreamlit_A_KelDL.py
requirements.txt
predictions.json
test_set.json
README.md
```

## Menjalankan secara lokal

```
pip install -r requirements.txt
export GROQ_API_KEY="isi_api_key_groq"     # Windows PowerShell: $env:GROQ_API_KEY="..."
streamlit run MainStreamlit_A_KelDL.py
```

API key gratis dari https://console.groq.com. Alternatifnya, isi di kolom sidebar aplikasi. Saat pertama kali dijalankan, model embedding diunduh otomatis.

## Deploy di Streamlit Cloud

1. Unggah semua berkas di atas ke repository GitHub publik (folder PDF tidak perlu diunggah).
2. Di https://share.streamlit.io pilih **Create app**, isi repository, branch `main`, dan Main file path `MainStreamlit_A_KelDL.py`.
3. Di Advanced settings: pilih Python 3.12, lalu di Secrets isi:
   ```
   GROQ_API_KEY = "api keynya"
   ```
4. Deploy. Build pertama beberapa menit karena PyTorch dan model embedding diunduh.

## Fitur aplikasi

- Chat multi-turn yaitu riwayat percakapan tersimpan selama sesi; pertanyaan lanjutan ditulis ulang menjadi pertanyaan mandiri sebelum pencarian
- Menampilkan sumber dokumen yaitu nama file, halaman, skor gabungan, dan cuplikan teks di tiap jawaban
- Slider top-k dan tombol skenario uji di sidebar

## Keterbatasan

- 73 dari 290 halaman Pedoman Akademik (Pedoman Magang 3 dari 39, Pedoman Skripsi 1 dari 26) memiliki teks kurang dari 80 karakter (kemungkinan berupa gambar atau halaman kosong) sehingga tidak diindeks; tidak ada OCR.
- Perbaikan retrieval tidak merata. Soal font skripsi benar pada evaluasi awal tetapi salah setelah hybrid retrieval, karena pertanyaan memakai "dipakai untuk menulis" sedangkan dokumen memakai "jenis huruf". Soal IPK minimal pengambilan Tugas Akhir masih salah pada evaluasi dan penyebabnya belum diinvestigasi lebih lanjut.
- Jawaban LLM bisa bervariasi walau temperature 0 (lihat skenario 1).
- Satu chunk bisa memuat dua topik sekaligus (misalnya Tabel A-3 dan bagian Kuliah Kerja Nyata), sehingga representasi embedding kurang fokus.
- Penilaian jawaban memakai satu LLM penilai sehingga skornya bisa tidak konsisten; pertanyaan ambigu yang dijawab dengan permintaan klarifikasi tetap diberi skor kebenaran rendah.
