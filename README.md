# Tugas Chatbot AI Programming

Layanan chatbot berbasis **FastAPI** untuk aplikasi ULAB UMRO. Chatbot menjawab dua jenis kebutuhan pengguna:

- pertanyaan panduan penggunaan aplikasi berdasarkan dokumen manual DOCX; dan
- pertanyaan mengenai data aktual pengguna melalui integrasi backend ULAB.

Sistem menentukan sumber jawaban secara otomatis. Pertanyaan seperti _“bagaimana cara mencetak sertifikat?”_ diarahkan ke manual, sedangkan _“progress alat 7011669 sampai mana?”_ diarahkan ke database. Pertanyaan singkat yang ambigu akan diklarifikasi terlebih dahulu.

## Fitur utama

- Routing jawaban ke mode `manual`, `database`, atau `clarify`.
- Pencarian semantik multilingual menggunakan `paraphrase-multilingual-MiniLM-L12-v2`.
- Kombinasi skor semantik dan pencarian leksikal untuk meningkatkan relevansi jawaban.
- Manual terpisah berdasarkan kelompok pengguna: Customer, Pelaksana, Manager, dan Registrasi.
- Deteksi intent dan kata kunci pencarian untuk data customer.
- Integrasi dengan backend ULAB untuk riwayat order, alat, keranjang, ringkasan akun, status sertifikat, dan profil.
- Penerusan header `Authorization` atau cookie autentikasi dari frontend ke backend.
- Cache embedding lokal agar pencarian manual berikutnya lebih cepat.

## Alur kerja

```text
Pertanyaan pengguna
        |
        v
   Source router
   /     |      \
manual database clarify
  |       |        |
DOCX   Backend   Pertanyaan
search   ULAB     lanjutan
```

## Teknologi

- Python dan FastAPI
- Sentence Transformers
- Scikit-learn dan NumPy
- python-docx
- Sastrawi dan RapidFuzz
- Requests

## Struktur proyek

```text
chatbot-python/
├── app/
│   ├── main.py              # Endpoint FastAPI dan orkestrasi chatbot
│   ├── source_router.py     # Pemilihan sumber jawaban
│   ├── intent_detector.py   # Klasifikasi intent database
│   ├── semantic_search.py   # Pencarian semantik dan cache embedding
│   ├── text_search.py       # Pencarian leksikal dan penyusunan jawaban
│   ├── pdf_loader.py        # Pembacaan dan pemecahan manual DOCX
│   ├── backend_client.py    # Integrasi API backend ULAB
│   └── nlp_utils.py         # Normalisasi dan utilitas NLP
├── data/manuals/            # Dokumen pengetahuan chatbot
├── .env.example             # Contoh konfigurasi lokal
└── requirements.txt
```

## Menjalankan aplikasi

### 1. Persyaratan

- Python 3.10 atau lebih baru
- Backend ULAB yang dapat diakses oleh service

### 2. Buat virtual environment

```bash
python -m venv venv
```

Aktifkan virtual environment:

```powershell
# Windows PowerShell
.\venv\Scripts\Activate.ps1
```

```bash
# Linux/macOS
source venv/bin/activate
```

### 3. Pasang dependensi

```bash
pip install -r requirements.txt
```

### 4. Siapkan konfigurasi

Salin `.env.example` menjadi `.env`, kemudian sesuaikan URL backend:

```powershell
Copy-Item .env.example .env
```

```env
APP_NAME="ULAB Chatbot Service"
APP_ENV=local
APP_PORT=8001
BACKEND_BASE_URL=http://localhost:8000
```

### 5. Jalankan service

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8001
```

Aplikasi tersedia di `http://localhost:8001` dan dokumentasi Swagger tersedia di `http://localhost:8001/docs`.

> Pada pencarian manual pertama, Sentence Transformers akan mengunduh model dan membuat cache embedding. Proses pertama dapat memerlukan waktu lebih lama.

## Endpoint API

| Method | Endpoint | Keterangan |
| --- | --- | --- |
| `GET` | `/` | Health check service |
| `GET` | `/manual/check` | Memeriksa file dan hasil pemrosesan manual |
| `GET` | `/manual/debug` | Menampilkan metadata serta preview manual untuk debugging |
| `POST` | `/ask` | Mengirim pertanyaan ke chatbot |

Contoh request:

```bash
curl -X POST http://localhost:8001/ask \
  -H "Content-Type: application/json" \
  -d '{"message":"Bagaimana cara mencetak sertifikat?","kelompokUser":"customer"}'
```

Nilai `kelompokUser` yang tersedia mengikuti dokumen di `data/manuals`, antara lain `customer`, `pelaksana`, `manager`, dan `registrasi`.

Untuk pertanyaan data aktual, sertakan autentikasi yang sama dengan frontend:

```bash
curl -X POST http://localhost:8001/ask \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN_ANDA" \
  -d '{"message":"Keranjang saya ada apa saja?","kelompokUser":"customer"}'
```

## Integrasi backend

Chatbot meneruskan permintaan data customer ke endpoint backend berikut:

- `/service/chatbot/customer/history-order`
- `/service/chatbot/customer/alat`
- `/service/chatbot/customer/keranjang`
- `/service/chatbot/customer/summary`
- `/service/chatbot/customer/certificate-status`
- `/service/chatbot/customer/profile`
- `/service/chatbot/customer/history-order-group`

Pastikan `BACKEND_BASE_URL` mengarah ke backend ULAB dan endpoint tersebut tersedia.

## Catatan keamanan

File `.env`, virtual environment, bytecode Python, dan cache embedding tidak disimpan di Git. Jangan memasukkan token, cookie, kredensial, atau data pengguna ke repository.
