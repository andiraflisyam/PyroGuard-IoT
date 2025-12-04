# 🔥 PyroGuard: IoT Smart Fire Detection System

![ESP32](https://img.shields.io/badge/Microcontroller-ESP32-blue)
![Platform](https://img.shields.io/badge/Platform-Blynk_IoT-green)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

**PyroGuard** adalah sistem pendeteksi dini kebakaran berbasis *Internet of Things* (IoT). Alat ini dirancang untuk memantau kondisi ruangan secara real-time dan memberikan peringatan dini melalui alarm fisik serta notifikasi langsung ke smartphone pengguna melalui platform Blynk, sehingga meminimalisir risiko kerugian akibat kebakaran.

![Alat IoT PyroGuard](https://via.placeholder.com/800x400?text=Foto+Rangkaian+Alat+IoT)

## 🌟 Fitur Utama (Key Features)

### 1. 📱 Real-time Mobile Monitoring
Terintegrasi penuh dengan aplikasi **Blynk**. Pengguna dapat memantau kadar asap dan grafik suhu ruangan kapan saja dan di mana saja melalui smartphone.

### 2. 🚨 Automatic Alarm System
Jika sensor mendeteksi asap di atas ambang batas (threshold) atau suhu naik drastis:
* **Buzzer** akan berbunyi keras sebagai peringatan lokal.
* **LED Merah** akan menyala sebagai indikator visual.

### 3. 📩 Instant Notification
Mengirimkan *Push Notification* "Bahaya Terdeteksi!" langsung ke HP pengguna saat kondisi darurat terjadi, sehingga tindakan bisa diambil segera.

### 4. 🌡️ Temperature & Smoke Analysis
Menggunakan sensor **TMP36** untuk pembacaan suhu presisi dan **MQ-2** untuk mendeteksi asap atau kebocoran gas LPG.

## 🛠️ Komponen & Teknologi (Tech Stack)

### Hardware:
* **Microcontroller:** ESP32 Development Board (Wi-Fi)
* **Gas Sensor:** MQ-2 (Smoke, LPG, CO)
* **Temp Sensor:** TMP36 (Analog Temperature Sensor)
* **Output:** Active Buzzer 5V, LED Indikator
* **Connectivity:** Kabel Jumper, Breadboard

### Software & Platform:
* **IDE:** Arduino IDE (C++)
* **IoT Platform:** Blynk IoT Cloud
* **Communication Protocol:** Wi-Fi (HTTP/MQTT)

## 🔌 Skema Rangkaian (Wiring Diagram)

![Wiring Diagram](https://via.placeholder.com/600x400?text=Skema+Rangkaian+Kabel)

| Komponen | Pin ESP32 |
| :--- | :--- |
| MQ-2 (A0) | VP (GPIO 36) |
| TMP36 (Vout) | VN (GPIO 39) |
| Buzzer (+) | GPIO 26 |
| LED (+) | GPIO 27 |

## 📸 Dashboard Blynk
![Blynk Dashboard](https://via.placeholder.com/300x500?text=Tampilan+Aplikasi+Blynk)

## 🚀 Cara Menjalankan (Installation)

1.  **Persiapan Hardware**
    * Rakit komponen sesuai skema rangkaian di atas.
2.  **Konfigurasi Blynk**
    * Buat project baru di Blynk App.
    * Tambahkan widget: *Gauge* (untuk Asap), *SuperChart* (untuk Suhu), dan *Notification*.
    * Dapatkan **Blynk Auth Token**.
3.  **Upload Kode**
    * Buka file `.ino` di repository ini menggunakan Arduino IDE.
    * Install library: `BlynkSimpleEsp32` dan `WiFi`.
    * Masukkan SSID, Password WiFi, dan Auth Token kamu di bagian konfigurasi kode.
    * Upload ke board ESP32.

## 🤝 Pengembangan Selanjutnya
* Menambahkan fitur pemadam api otomatis (relay + pompa air mini).
* Integrasi notifikasi ke Telegram Bot atau WhatsApp.

---
**Dibuat oleh [Nama Kamu]**
*Mahasiswa Teknik Informatika | IoT Enthusiast*
