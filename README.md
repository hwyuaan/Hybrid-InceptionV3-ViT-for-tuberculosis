# 🫁 Tuberculosis Detection using Hybrid InceptionV3-ViT

## 📌 Dataset
https://www.kaggle.com/datasets/tawsifurrahman/tuberculosis-tb-chest-xray-dataset

## 📌 Deskripsi Proyek
Proyek ini merupakan repositori untuk penelitian skripsi yang mengusulkan arsitektur *Deep Learning* berjenis *Hybrid*—menggabungkan **InceptionV3** dan **Vision Transformer (ViT)**—untuk mendeteksi penyakit Tuberkulosis (TB) melalui analisis citra medis (X-Ray). Selain arsitektur model, proyek ini juga mencakup antarmuka aplikasi berbasis web (*website*) terintegrasi agar model dapat diuji dan digunakan secara interaktif.

## 🚀 Fitur Utama
* **Arsitektur Hybrid:** Memanfaatkan ekstraksi fitur spasial yang kuat dari InceptionV3 dikombinasikan dengan mekanisme atensi global (*global attention*) dari Vision Transformer.
* **Antarmuka Web Interaktif:** Aplikasi *front-end* yang memungkinkan pengguna mengunggah citra medis dan mendapatkan hasil prediksi secara *real-time*.
* **Evaluasi Terukur:** (Kamu bisa mengisi persentase akurasi akhir skripsimu di sini nanti, misal: *Mencapai akurasi 95% pada dataset uji*).

## 🛠️ Teknologi yang Digunakan
* **Machine Learning / Deep Learning:** Python, PyTorch (atau TensorFlow, silakan sesuaikan), Scikit-Learn.
* **Pengembangan Web:** HTML, CSS, JavaScript, (Sebutkan juga *framework* seperti Flask, React, atau Vite yang kamu gunakan).
* **Tools pendukung:** Git, Figma.

## 📂 Struktur Direktori Utama
```text
├── website/app/          # Source code untuk antarmuka web dan integrasi model
├── notebook/             # (Opsional) File Jupyter Notebook untuk eksperimen pelatihan model
├── .gitignore            # Daftar file/folder yang diabaikan oleh Git (termasuk file model .pth)
└── README.md             # Dokumentasi proyek
