# 🚀 pam-2026-p9-ifs23036-be-main-

Repositori ini adalah backend API berbasis framework **Flask** Python.  
Aplikasi ini menyediakan layanan integrasi Artificial Intelligence (LLM) untuk menghasilkan deskripsi tentang:

- 🌌 Objek Angkasa (*Space Objects*)
- 🌱 Tanaman (*Plants*)

Selain itu, aplikasi juga mendukung koneksi penuh ke database relasional.

---

# 🛠️ Teknologi yang Digunakan

- **Flask** → Framework utama untuk Web API
- **SQLAlchemy** → ORM untuk pengelolaan database
- **Python-dotenv** → Pengelolaan konfigurasi environment melalui file `.env`
- **Flask-CORS** → Mengatasi masalah Cross-Origin Resource Sharing (CORS)
- **Requests** → Library HTTP request untuk integrasi layanan eksternal

---

# 📋 Persyaratan

Pastikan sudah menginstal:

- Python **3.8+**
- Pip
- Virtual Environment (disarankan)

Cek versi Python:

```bash
python --version
```

---

# 🚀 Panduan Instalasi & Menjalankan Aplikasi

## 1️⃣ Clone Repository

```bash
git clone <url-repository-anda>
cd pam-2026-p9-ifs23036-be-main-
```

---

## 2️⃣ Membuat Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

Install seluruh library yang dibutuhkan:

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Konfigurasi Environment Variables

Buat file `.env` pada root project:

```env
# ================================
# Konfigurasi Server Aplikasi
# ================================
APP_PORT=5000
BASE_URL=http://localhost:5000

# ================================
# Konfigurasi Layanan AI (LLM)
# ================================
LLM_BASE_URL=https://api.layanan-llm-anda.com
LLM_TOKEN=masukkan_token_api_llm_anda_di_sini

# ================================
# Konfigurasi Database
# Mendukung PostgreSQL / Supabase
# Kosongkan untuk SQLite default
# ================================
DATABASE_URL=postgresql://username:password@host:port/nama_database
```

---

## 5️⃣ Menjalankan Aplikasi

Jalankan aplikasi menggunakan:

```bash
python app.py
```

Server akan berjalan pada:

```bash
http://0.0.0.0:5000
```

---

# 📡 Dokumentasi API

## 1️⃣ Generate Deskripsi AI - Space Object

Endpoint untuk menghasilkan deskripsi objek angkasa menggunakan AI.

### 📌 Endpoint

```http
POST /ai/space-object
```

### 📥 Request Body

```json
{
  "nama": "Mars",
  "tipe": "Planet"
}
```

### 📤 Response Success

```json
{
  "status": "success",
  "message": "Berhasil generate deskripsi AI",
  "data": "Deskripsi tentang planet Mars..."
}
```

### ⚠️ Validasi

Field berikut wajib diisi:

- `nama`
- `tipe`

---

## 2️⃣ Generate Deskripsi AI - Plant

Endpoint untuk menghasilkan deskripsi tanaman menggunakan AI.

### 📌 Endpoint

```http
POST /ai/plant
```

### 📥 Request Body

```json
{
  "nama": "Rafflesia Arnoldii"
}
```

### 📤 Response Success

```json
{
  "status": "success",
  "message": "Berhasil generate deskripsi AI",
  "data": "Deskripsi tentang bunga Rafflesia Arnoldii..."
}
```

### ⚠️ Validasi

Field berikut wajib diisi:

- `nama`

---

# 🗂️ Struktur Project (Contoh)

```bash
pam-2026-p9-ifs23036-be-main-
│
├── app.py
├── requirements.txt
├── .env
├── README.md
│
├── routes/
├── services/
├── models/
├── controllers/
└── database/
```

---

# 🧪 Testing API

Disarankan menggunakan tools berikut:

- Postman
- Insomnia
- Thunder Client (VSCode)

---

# 👨‍💻 Author

Developed for Praktikum Pengembangan Aplikasi Mobile (PAM) 2026.
