```mermaid
flowchart TD
    A([Mulai]) --> B[Menjalankan SmartWake]
    B --> C[Menampilkan halaman utama]
    C --> D[Pengguna mengatur alarm]
    D --> E[Menyimpan alarm ke JSON]
    E --> F{Apakah waktu alarm tiba?}
    F -- Tidak --> F
    F -- Ya --> G[Memutar suara alarm]
    G --> H[Membuka kamera]
    H --> I[Mendeteksi titik mata dengan MediaPipe]
    I --> J[Menghitung nilai EAR]
    J --> K{Apakah mata terbuka?}
    K -- Tidak --> I
    K -- Ya --> L[Mengaktifkan tombol berhenti]
    L --> M[Mematikan alarm]
    M --> N([Selesai])
