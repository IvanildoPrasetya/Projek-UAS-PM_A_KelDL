# Chatbot RAG Pedoman Akademik, Skripsi, dan Magang (FTI UAJY)

Chatbot berbasis Retrieval-Augmented Generation (RAG) yang menjawab pertanyaan berdasarkan tiga dokumen:
- Pedoman Akademik Fakultas Teknologi Industri UAJY 2026-2027
- Pedoman Skripsi 2024
- Pedoman Magang 2025

Jawaban hanya berdasarkan isi dokumen. Jika informasi tidak ada, chatbot menolak menjawab. Jika pertanyaan ambigu, chatbot meminta klarifikasi.

## Tautan

- Aplikasi (Streamlit Cloud): https://projek-uas-pmakeldl.streamlit.app/
- Dataset (3 PDF korpus): https://drive.google.com/drive/folders/1J76xQPizBUR5RESW9mCgt6UJ9OKuyj_m?usp=sharing
- Repository: https://github.com/IvanildoPrasetya/Projek-UAS-PM_A_KelDL
  
## Struktur repository

```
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
2. Di https://share.streamlit.io pilih Create app, isi repository, branch `main`, dan Main file path `MainStreamlit_A_KelDL.py`.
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

- 73 dari 290 halaman Pedoman Akademik yaitu Pedoman Magang 3 dari 39, Pedoman Skripsi 1 dari 26 memiliki teks kurang dari 80 karakter yang lain berupa gambar atau halaman kosong sehingga tidak diindeks, dan tidak ada OCR.
- Perbaikan retrieval tidak merata. Soal font skripsi benar pada evaluasi awal tetapi salah setelah hybrid retrieval, karena pertanyaan memakai "dipakai untuk menulis" sedangkan dokumen memakai "jenis huruf". Soal IPK minimal pengambilan Tugas Akhir masih salah pada evaluasi dan penyebabnya belum diinvestigasi lebih lanjut.
- Jawaban LLM bisa bervariasi walau temperature 0.
- Satu chunk bisa memuat dua topik sekaligus misalnya Tabel A-3 dan bagian Kuliah Kerja Nyata, sehingga representasi embedding kurang fokus.
- Penilaian jawaban memakai satu LLM penilai sehingga skornya bisa tidak konsisten, pertanyaan ambigu yang dijawab dengan permintaan klarifikasi tetap diberi skor kebenaran rendah.
