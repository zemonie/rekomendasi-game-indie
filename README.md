# Sistem Rekomendasi Game Indie Steam

Aplikasi rekomendasi game indie berdasarkan genre, tag, dan batasan harga menggunakan Content-Based Filtering, pembobotan TF-IDF, dan Cosine Similarity.

## Hasil Pengolahan Data
- Data awal: 89.618 game
- Data akhir: 10.481 game indie
- Harga median: $9.99
- Game gratis: 284 game
- Evaluasi: 100 game uji
- Rata-rata Precision@5: 0,954 atau 95,4%

Rekomendasi pada evaluasi dianggap relevan apabila memiliki minimal satu genre utama yang sama selain Indie dan minimal tiga tag yang sama dengan game uji.

## Struktur Project
- `Steam_Indie_Recommender_Colab.ipynb` — notebook pengolahan data, pemodelan, dan evaluasi di Google Colab
- `app.py` — aplikasi Streamlit
- `requirements.txt` — library yang dibutuhkan
- `data/indie_games_clean.csv` — dataset bersih yang digunakan aplikasi
- `data/tahap_pembersihan_data.csv` — ringkasan jumlah data pada setiap tahap pembersihan
- `data/hasil_evaluasi_precision_at_5.csv` — hasil evaluasi 100 game uji

## Cara Kerja
1. Genre dan tag setiap game digabungkan menjadi fitur teks.
2. Fitur diberi bobot menggunakan TF-IDF.
3. Kemiripan antar game dihitung menggunakan Cosine Similarity.
4. Hasil rekomendasi disaring berdasarkan batas harga yang dipilih pengguna.
