# 🌤️ Aplikasi Ramalan Cuaca (Weather App)

Aplikasi mobile untuk mengecek informasi cuaca terkini berdasarkan nama kota di seluruh dunia. Proyek ini dibuat menggunakan **React Native (Expo)**, **TypeScript**, dan **Open-Meteo API** sebagai bagian dari tugas mata kuliah **Pemrograman Mobile**.

## 📋 Daftar Isi

- [Fitur Utama](#-fitur-utama)
- [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
- [Struktur Proyek](#-struktur-proyek)
- [Prasyarat Instalasi](#-prasyarat-instalasi)
- [Cara Menjalankan Proyek](#-cara-menjalankan-proyek)
- [API yang Digunakan](#-api-yang-digunakan)
- [Dokumentasi / Screenshot](#-dokumentasi--screenshot)
- [Identitas Pengembang](#-identitas-pengembang)

## ✨ Fitur Utama

- **Pencarian Cuaca Berdasarkan Kota:** Pengguna dapat mencari kondisi cuaca di berbagai kota secara *real-time*.
- **Data Cuaca Terkini:** Menampilkan suhu udara (°C), deskripsi kondisi cuaca (*Cerah*, *Berawan*, *Berkabut*, *Hujan*, *Badai Petir*), serta kecepatan angin (km/j).
- **Ikon Cuaca Dinamis:** Ikon otomatis menyesuaikan kode cuaca WMO (*World Meteorological Organization*) dari API.
- **Penanganan State Lengkap:** Dilengkapi indikator *loading* saat mengambil data dari server serta pesan *error* apabila nama kota tidak ditemukan atau koneksi bermasalah.
- **Tampilan Modern (Dark UI):** Antarmuka gelap yang nyaman di mata dan responsif di berbagai ukuran layar ponsel.

## 🛠️ Teknologi yang Digunakan

- **React Native** — Framework pengembangan aplikasi mobile lintas platform.
- **Expo & Expo Router** — Platform dan sistem navigasi untuk membangun serta menjalankan aplikasi React Native dengan cepat.
- **TypeScript** — *Static typing* untuk meminimalkan *bug* dan menjaga struktur kode tetap rapi.
- **@expo/vector-icons (Ionicons)** — Kumpulan ikon antarmuka aplikasi.
- **Open-Meteo API** — Penyedia layanan *Geocoding* dan data prakiraan cuaca gratis tanpa memerlukan *API Key*.

## 📂 Struktur Proyek

~~~text
APK_RAMALAN_CUACA/
├── Foto_Progress/                  # Dokumentasi tangkapan layar pengerjaan & hasil aplikasi
├── weather-app/                    # Direktori utama proyek React Native Expo
│   ├── assets/                     # Aset gambar, ikon aplikasi, dan splash screen
│   ├── services/
│   │   └── weatherApi.ts           # Service integrasi Open-Meteo Geocoding & Weather API
│   ├── src/
│   │   └── app/
│   │       ├── _layout.tsx         # Konfigurasi layout navigasi Expo Router
│   │       └── index.tsx           # Halaman utama tampilan & logika pencarian cuaca
│   ├── app.json                    # Konfigurasi aplikasi Expo
│   ├── package.json                # Daftar dependensi & skrip proyek
│   └── tsconfig.json               # Konfigurasi TypeScript
└── README.md                       # Dokumentasi utama repository
~~~

## 💻 Prasyarat Instalasi

Sebelum menjalankan proyek ini secara lokal, pastikan perangkat Anda telah terinstal:

1. **Node.js** (disarankan versi LTS).
2. **Git** untuk melakukan *clone repository*.
3. **Aplikasi Expo Go** di perangkat Android/iOS (unduh melalui Google Play Store atau Apple App Store), atau **Android Emulator**.

## 🚀 Cara Menjalankan Proyek

1. **Clone repository ini** *(sesuaikan URL di bawah dengan link repository GitHub Anda)*:

   ~~~bash
   git clone https://github.com/ridho-maulana/aplikasi-ramalan-cuaca.git
   ~~~

2. **Masuk ke direktori proyek `weather-app`:**

   ~~~bash
   cd aplikasi-ramalan-cuaca/weather-app
   ~~~

3. **Instal seluruh dependensi:**

   ~~~bash
   npm install
   ~~~

4. **Jalankan server pengembangan Expo:**

   ~~~bash
   npx expo start
   ~~~

5. **Buka aplikasi di perangkat Anda:**
   - **Perangkat Fisik (HP):** Buka aplikasi **Expo Go**, pilih **Scan QR Code**, lalu arahkan kamera ke QR Code yang tampil di terminal. *(Pastikan HP dan laptop terhubung pada jaringan Wi-Fi yang sama).*
   - **Android Emulator:** Tekan tombol `a` pada terminal setelah emulator berjalan.

## 🌐 API yang Digunakan

Aplikasi ini menggunakan dua *endpoint* publik dari **Open-Meteo**:

1. **Geocoding API** — Mengonversi nama kota menjadi koordinat (*latitude* & *longitude*):

   ~~~http
   GET https://geocoding-api.open-meteo.com/v1/search?name={cityName}&count=1&language=id&format=json
   ~~~

2. **Weather Forecast API** — Mengambil data cuaca terkini berdasarkan koordinat:

   ~~~http
   GET https://api.open-meteo.com/v1/forecast?latitude={latitude}&longitude={longitude}&current_weather=true
   ~~~

## 📸 Dokumentasi / Screenshot
<img width="720" height="1600" alt="01-CekCuaca_Bandung" src="https://github.com/user-attachments/assets/f049d6c0-f67f-4052-9ba4-2d8b52bd17e4" />
<img width="720" height="1600" alt="02-CekCuaca_Baleendah" src="https://github.com/user-attachments/assets/e0b6d473-8ba3-4255-99ac-28fc884031f9" />
<img width="720" height="1600" alt="04-MenuSetting" src="https://github.com/user-attachments/assets/0fed5787-baae-4a1f-8518-41ac8cb4094d" />
