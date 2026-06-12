# FaceClean – Denoising Autoencoder
FaceClean merupakan aplikasi berbasis Artificial Intelligence yang digunakan untuk mengurangi noise pada citra wajah menggunakan model Convolutional Autoencoder (CAE). Sistem ini bertujuan untuk meningkatkan kualitas gambar wajah dengan tetap mempertahankan detail penting seperti mata, hidung, dan bibir. Hasil denoising dapat digunakan sebagai tahap pra-pemrosesan sebelum citra digunakan pada sistem pengenalan wajah (Face Recognition) maupun aplikasi pengolahan citra lainnya.

## Fitur Utama
- Landing page modern dengan penjelasan singkat sistem dan tombol Start.
- Halaman denoising:
  - Upload / drag & drop gambar wajah (JPG, JPEG, PNG).
  - Proses denoising melalui endpoint `/api/denoise`.
  - Tampilkan perbandingan Input (Noisy) dan Output (Denoised).
  - Tombol download hasil denoising.
- Arsitektur terpisah:
  - `backend/` untuk API model autoencoder.
  - `frontend/` untuk UI (Next.js App Router).

## Komponen yang Digunakan
## Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS

## Backend
- Python
- Flask
- TensorFlow / Keras
- NumPy
- Pillow (PIL)

## Model Artificial Intelligence
- Convolutional Autoencoder (CAE)
- Encoder Layer
- Decoder Layer
- Skip Connection
- Gaussian Noise Augmentation

## Alur Kerja Sistem
1. Pengguna mengunggah gambar wajah melalui halaman denoising.
2. Frontend mengirim gambar ke endpoint API.
3. Backend menerima dan melakukan preprocessing gambar.
4. Model Convolutional Autoencoder memproses gambar untuk mengurangi noise.
5. Backend mengirim hasil denoising kembali ke frontend.
6. Frontend menampilkan perbandingan gambar sebelum dan sesudah denoising.
7. Pengguna dapat mengunduh hasil gambar yang telah diproses.

## Menjalankan Backend
1. Masuk ke folder backend
2. pip install -r requirements.txt
3. python app.py


## Menjalankan Frontend
1. Di terminal baru, masuk ke folder `frontend`
2. Install dependency
3. Jalankan development server: npm run dev
4. Buka browser
    - `/`          → Landing page FaceClean.
    - `/denoise`   → Halaman upload & denoising.

    Pastikan backend sudah berjalan agar endpoint `/api/denoise` bisa merespons dengan benar.

## Konfigurasi Endpoint API
Secara default, route frontend `/api/denoise` di `frontend/app/api/denoise/route.ts` meneruskan request ke backend Python. Jika port backend berbeda, sesuaikan URL di file tersebut.

## Cara Pakai Aplikasi
1. Buka `http://localhost:3000`.
2. Klik tombol **Start** untuk menuju halaman denoising.
3. Upload atau drag & drop gambar wajah ber‑noise (JPG/PNG).
4. Klik **Upload & Denoise**.
5. Tunggu proses selesai, lalu lihat perbandingan Input dan Output.
6. Klik **Download** untuk menyimpan hasil citra yang sudah dibersihkan.

Link collab untuk Training:
https://colab.research.google.com/drive/1fI8DbDtjAGXTbbZHLj74x8eKDIAAf24H?usp=sharing
