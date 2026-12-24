# Menjalankan Bemisia AI di Gradio

Repositori terpisah berada di https://huggingface.co/spaces/liq30/bemisia_AI.
Untuk checkout baru, jalankan `git clone https://huggingface.co/spaces/liq30/bemisia_AI` di root aplikasi.
Model diambil saat startup dari commit GitHub yang ditetapkan di detector.py dan diverifikasi dengan SHA-256.
ONNX Runtime menggunakan CPU di komputer lokal dan CUDA di dalam fungsi ZeroGPU pada Space.
Uji POST /detect pada Space sebelum mengalihkan trafik karena /health tidak meminta alokasi GPU.

## Pengujian

Gunakan Python 3.12, instal `pip install gradio==6.34.0 -r requirements.txt` dari folder Space,
lalu jalankan `python test_api.py`. Variabel MODEL_FILE dapat menunjuk ke salinan lokal model.
Tes memakai foto sintetis dan mengganti operasi tulis Hugging Face dengan mock.
Jalankan `python app.py` untuk uji di port 7860.

## Migrasi

1. Publikasikan file Space setelah ditinjau. Periksa https://liq30-bemisia-ai.hf.space/health
   dan pastikan ok bernilai true. Endpoint deteksi bersifat publik. Uji dengan foto non-sensitif.
2. Untuk unggah opsional, di Settings Space tambahkan Secret HF_TOKEN khusus dengan akses tulis
   terbatas ke dataset liq30/bemisia-traps dan Secret UPLOAD_CODE acak minimal 16 karakter ASCII.
   Bagikan kode hanya kepada tim. Jangan memasukkan token ke aplikasi atau Git.
   HF_DATASET default adalah liq30/bemisia-traps. Tanpa secret fitur unggah dinonaktifkan.
3. Uji frontend yang telah diperbarui dengan VITE_AI_SERVER_URL=https://liq30-bemisia-ai.hf.space
   di .env.local dan buka http://localhost:5173. Periksa permintaan POST /detect di Network
   untuk memastikan hasil berasal dari server. Bandingkan hasil dengan ONNX lokal pada foto yang sama.
4. Setelah tes berhasil, atur Actions repository variable VITE_AI_SERVER_URL ke URL Space
   di GitHub dan deploy ulang frontend yang telah diperbarui. Supabase tetap memakai konfigurasi lama.
   Untuk kembali ke ONNX lokal, nonaktifkan opsi server di pengaturan aplikasi.
