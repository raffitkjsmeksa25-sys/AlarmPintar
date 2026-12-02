# Aplikasi Alarm Pintar

## Deskripsi
SmartWake adalah aplikasi alarm pintar berbasis Python yang menggunakan kamera untuk mendeteksi kondisi mata pengguna. Alarm baru dapat dimatikan setelah sistem mendeteksi bahwa mata pengguna sudah terbuka.

## Fitur Utama
- Menambahkan alarm berdasarkan jam dan menit.
- Mengaktifkan dan menonaktifkan alarm.
- Menghapus alarm.
- Menyimpan data alarm menggunakan JSON.
- Memutar suara ketika waktu alarm tiba.
- Membuka kamera secara otomatis ketika alarm berbunyi.
- Mendeteksi kondisi mata menggunakan MediaPipe.
- Mengaktifkan tombol berhenti setelah mata terdeteksi terbuka.

## Teknologi yang Digunakan
- Python
- Kivy
- OpenCV
- MediaPipe
- JSON
- Git dan GitHub
- PyInstaller

## Struktur Proyek
- `main.py` – Program utama aplikasi.
- `screens/` – Berisi halaman utama, tambah alarm, dan kamera.
- `components/` – Berisi komponen tampilan alarm.
- `services/` – Berisi pengelolaan data dan waktu alarm.
- `sounds/` – Berisi suara alarm.
- `alarms.json` – Tempat penyimpanan data alarm.
- `face_landmarker.task` – Model deteksi landmark wajah.
- `test_eye_detection.py` – Program pengujian deteksi mata.

## Cara Menjalankan
1. Pastikan Python sudah terpasang.
2. Pasang library yang diperlukan: Kivy, OpenCV, dan MediaPipe.
3. Pastikan file `face_landmarker.task` dan folder `sounds` tersedia.
4. Buka folder proyek melalui VS Code.
5. Jalankan perintah berikut di terminal:

```bash
python main.py
```

Aplikasi juga telah dikemas menjadi aplikasi EXE menggunakan PyInstaller untuk dijalankan pada komputer Windows.

## Pembuat
Nama: [Nama lengkap]
Kelas: [Kelas]

## Tujuan Proyek
Membuat aplikasi alarm yang membantu pengguna bangun tidur dengan memanfaatkan deteksi kondisi mata melalui kamera.
