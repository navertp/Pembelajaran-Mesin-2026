---
title: Day vs Night Classifier
emoji: ☀️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---

# Day vs Night Classifier (JS15 - Praktikum 2)

Aplikasi web Flask + Docker untuk klasifikasi citra **Day (Siang)** vs **Night (Malam)** menggunakan ekstraksi fitur **HOG** (`StandardScaler`) dan **Neural Network (Keras)**.

## Menjalankan Secara Lokal
```bash
python app.py
```
Buka `http://localhost:7860` di browser.

## Panduan Deployment ke Hugging Face Spaces
1. Login ke [Hugging Face](https://huggingface.co/) → **New Space** → SDK: **Docker**, Visibility: **Public**.
2. Buat Access Token (Settings → Access Tokens → permission **Write**).
3. Clone repository Space Anda lalu salin seluruh isi folder `daynight-project/` (`app.py`, `Dockerfile`, `requirements.txt`, `README.md`, `day_night_model.h5`, `scaler.pkl`):
   ```bash
   git clone https://huggingface.co/spaces/<USERNAME_ANDA>/<NAMA_SPACE>
   cd <NAMA_SPACE>
   git add .
   git commit -m "Deploy Day vs Night Classifier ke Hugging Face Spaces"
   git push
   ```
4. Saat diminta kredensial, masukkan username Hugging Face dan paste **Access Token (Write)** sebagai password.
5. Buka tab **App** pada Space dan tunggu status berubah dari **Building** menjadi **Running**.
