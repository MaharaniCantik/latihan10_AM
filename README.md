# 🔔 Notification API

Aplikasi backend untuk mengelola data pengguna, perangkat, dan pengiriman notifikasi menggunakan Firebase Cloud Messaging (FCM).

Project ini menyediakan API untuk mengelola perangkat pengguna, menyimpan riwayat notifikasi, serta melakukan pengujian request dan response menggunakan Postman.

## 🚀 Features

- **User Management** — Mengelola data pengguna.
- **Device Management** — Mengelola perangkat yang terdaftar.
- **FCM Integration** — Integrasi Firebase Cloud Messaging untuk pengiriman push notification.
- **FCM Token Management** — Menggunakan token perangkat sebagai identitas tujuan notifikasi.
- **Notification Management** — Mengelola data dan riwayat notifikasi.
- **Postman Collection** — Pengujian API menggunakan HTTP request.

## 🛠️ Tech Stack

- Python
- MySQL
- Firebase Cloud Messaging (FCM)
- Firebase Admin SDK
- Postman
- HTML, CSS

## 📁 Project Structure

```text
notification_api/
│
├── postman/
│   └── postman.postman_collection.json
│
├── routes/
│
├── screenshots/
│   ├── datauser.png
│   ├── device.png
│   ├── notif.png
│   ├── request_response.png
│   └── riwayat.png
│
├── static/
├── templates/
│
├── .env.example
├── .gitignore
├── app.py
├── schema.sql
└── requirements.txt
```

*Catatan: Struktur di atas merupakan gambaran direktori utama. File seperti `schema.sql` dan `requirements.txt` dicantumkan apabila tersedia di project.*

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/notification_api.git
```

Masuk ke direktori project:

```bash
cd notification_api
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Aktifkan virtual environment pada Windows:

```powershell
venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Environment Configuration

Buat file `.env` berdasarkan `.env.example`.

```powershell
Copy-Item .env.example .env
```

Sesuaikan konfigurasi database dan Firebase dengan environment masing-masing.

### 5. Database Configuration

Project menggunakan MySQL dengan nama database:

```sql
kampus_notif
```

Buat database:

```sql
CREATE DATABASE kampus_notif;
```

Import file `schema.sql` untuk membuat struktur tabel database.

Tabel utama:

- `users`
- `devices`
- `notifications`
- `notification_recipients`

Pastikan konfigurasi koneksi database pada `.env` sudah sesuai.

### 6. Firebase Configuration

Untuk menggunakan Firebase Cloud Messaging:

1. Buka Firebase Console.
2. Pilih project Firebase yang digunakan.
3. Masuk ke Project Settings.
4. Buka tab Service Accounts.
5. Generate private key menggunakan Firebase Admin SDK.
6. Simpan file credential sebagai `service-account.json` pada lokasi yang sesuai dengan konfigurasi aplikasi.

**Important:** Jangan pernah mengunggah file `service-account.json` ke repository publik.

### 7. Run Application

Pastikan virtual environment sudah aktif, kemudian jalankan:

```bash
python app.py
```

Aplikasi akan berjalan sesuai konfigurasi host dan port pada project.

## 📱 Firebase Cloud Messaging (FCM)

Firebase Cloud Messaging digunakan untuk mengirimkan push notification ke perangkat yang telah terdaftar.

### FCM Token

FCM Token merupakan token unik yang diberikan Firebase kepada suatu instance aplikasi pada perangkat.

Token ini digunakan sebagai tujuan pengiriman notifikasi.

Alur penggunaan:

1. Perangkat mendapatkan FCM Token melalui Firebase Messaging.
2. Token dikirimkan ke backend melalui API.
3. Backend menyimpan informasi perangkat dan token.
4. Backend menggunakan token tersebut untuk mengirimkan notifikasi melalui Firebase Admin SDK.
5. Perangkat menerima push notification jika konfigurasi dan kondisi pengiriman terpenuhi.

**Note:** FCM Token dapat berubah. Aplikasi perlu menangani pembaruan token agar data perangkat tetap valid.

## 📮 Postman API Testing

Project ini menyediakan Postman Collection untuk mempermudah pengujian endpoint API.

### Import Collection

1. Buka aplikasi Postman.
2. Klik tombol **Import**.
3. Pilih file berikut:

```text
postman/postman.postman_collection.json
```

4. Tunggu sampai collection berhasil diimpor.
5. Jalankan request sesuai kebutuhan.

### API Testing

Postman digunakan untuk melakukan pengujian:

- HTTP GET
- HTTP POST
- HTTP PUT
- HTTP DELETE (jika tersedia)

Pengujian meliputi pengelolaan data pengguna, perangkat, dan notifikasi sesuai endpoint yang tersedia.

## 📸 Application Screenshots

### 1. User Management

![User Management](screenshots/datauser.png)

### 2. Device Management

![Device Management](screenshots/device.png)

### 3. Notification Management

![Notification Management](screenshots/notif.png)

### 4. API Request & Response

![API Request Response](screenshots/request_response.png)

### 5. Notification History

![Notification History](screenshots/riwayat.png)

## 🔐 Security

Beberapa file dan direktori yang tidak boleh diunggah ke repository:

```gitignore
.env
service-account.json
venv/
__pycache__/
```

Gunakan `.env.example` sebagai template konfigurasi tanpa menyertakan credential asli.

## 👨‍💻 Development

Project ini dikembangkan sebagai implementasi backend API dengan integrasi Firebase Cloud Messaging dan database MySQL.

---

**Notification API**  
*Backend API | Firebase Cloud Messaging | Python | MySQL*