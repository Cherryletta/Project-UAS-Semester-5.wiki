# Dokumentasi REST API Belajarin

Profil Belajar Siswa: Aplikasi Mobile Pemetaan Kecenderungan Belajar dan Fokus Pembelajaran Berbasis Machine Learning

Mata Kuliah Integrasi Sistem | Kelompok JKW48 | Laravel, Sanctum, JSON

---

## 1. Informasi Umum

| Item | Keterangan |
|---|---|
| Base URL (pengembangan) | `http://localhost:8000` |
| Prefix | `/api` |
| Format data | JSON |
| Autentikasi | Laravel Sanctum (Bearer token) |
| Hak akses | Dua role: `siswa` dan `guru` |

### Header standar

| Header | Nilai | Keterangan |
|---|---|---|
| `Accept` | `application/json` | Wajib di semua request |
| `Content-Type` | `application/json` | Wajib jika request memiliki body |
| `Authorization` | `Bearer {token}` | Wajib di semua endpoint kecuali register dan login |

### Format respons

Respons sukses:

```json
{
  "success": true,
  "message": "Pesan keberhasilan",
  "data": {}
}
```

Respons gagal:

```json
{
  "success": false,
  "message": "Pesan kesalahan",
  "errors": {
    "nama_field": ["Detail kesalahan validasi"]
  }
}
```

Field `errors` hanya muncul pada kesalahan validasi (422).

### Kode status HTTP yang digunakan

| Kode | Arti |
|---|---|
| 200 | Permintaan berhasil |
| 201 | Data berhasil dibuat |
| 401 | Belum login atau token tidak valid |
| 403 | Role tidak sesuai atau data milik pengguna lain |
| 404 | Data tidak ditemukan |
| 422 | Validasi gagal |
| 429 | Terlalu banyak percobaan (rate limiting) |
| 503 | Layanan Machine Learning tidak tersedia |

---

## 2. Ringkasan Endpoint

| No | Method | Path | Fungsi | Akses |
|---|---|---|---|---|
| 1 | POST | `/api/register` | Mendaftarkan akun siswa | Publik |
| 2 | POST | `/api/login` | Login dan menerbitkan token | Publik |
| 3 | POST | `/api/logout` | Menghapus token (logout) | Siswa, Guru |
| 4 | GET | `/api/user` | Mengambil profil pengguna yang login | Siswa, Guru |
| 5 | GET | `/api/scores` | Riwayat nilai milik siswa | Siswa |
| 6 | POST | `/api/scores` | Menambahkan nilai | Siswa |
| 7 | GET | `/api/scores/{id}` | Detail satu data nilai | Siswa (pemilik) |
| 8 | PUT | `/api/scores/{id}` | Memperbarui nilai | Siswa (pemilik) |
| 9 | DELETE | `/api/scores/{id}` | Menghapus nilai | Siswa (pemilik) |
| 10 | POST | `/api/predictions` | Meminta analisis profil belajar dan menyimpan hasilnya | Siswa |
| 11 | GET | `/api/predictions` | Riwayat hasil analisis | Siswa |
| 12 | GET | `/api/predictions/{id}` | Detail satu hasil analisis | Siswa (pemilik) |
| 13 | GET | `/api/recommendations` | Daftar saran belajar | Siswa, Guru |
| 14 | GET | `/api/teacher/students` | Daftar siswa di kelas guru beserta hasil terakhir | Guru |
| 15 | GET | `/api/teacher/summary` | Ringkasan tipe dan fokus belajar per kelas | Guru |

Endpoint internal (tidak publik): `POST {ML_URL}/predict`, dijelaskan pada bagian 8.

---

## 3. Autentikasi

### 3.1 Register

**POST** `/api/register`

**Fungsi:** mendaftarkan akun baru dengan role siswa.

**Akses:** publik (tanpa token).

**Input (body JSON):**

| Field | Tipe | Wajib | Aturan validasi |
|---|---|---|---|
| `name` | string | Ya | Wajib diisi |
| `email` | string | Ya | Format email valid dan belum terdaftar |
| `password` | string | Ya | Wajib diisi, harus sama dengan `password_confirmation` |
| `password_confirmation` | string | Ya | Harus sama dengan `password` |

**Contoh request:**

```bash
curl -X POST http://localhost:8000/api/register \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Andi Pratama",
    "email": "andi@mail.com",
    "password": "rahasia123",
    "password_confirmation": "rahasia123"
  }'
```

**Respons sukses: 201 Created**

```json
{
  "success": true,
  "message": "Registrasi berhasil",
  "data": {
    "id": 1,
    "name": "Andi Pratama",
    "email": "andi@mail.com",
    "role": "siswa"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 422 | Email sudah dipakai | `errors.email`: "Email sudah terdaftar" | Gunakan email lain |
| 422 | Format email salah | `errors.email`: "Format email tidak valid" | Periksa penulisan email |
| 422 | Konfirmasi password tidak sama | `errors.password`: "Konfirmasi password tidak cocok" | Samakan `password` dan `password_confirmation` |
| 422 | Field wajib kosong | `errors.name`: "Nama wajib diisi" | Lengkapi seluruh field |

Contoh body gagal (422):

```json
{
  "success": false,
  "message": "Validasi gagal",
  "errors": {
    "email": ["Email sudah terdaftar"]
  }
}
```

---

### 3.2 Login

**POST** `/api/login`

**Fungsi:** memverifikasi kredensial dan menerbitkan token Sanctum.

**Akses:** publik. Dibatasi rate limiting.

**Input (body JSON):**

| Field | Tipe | Wajib | Aturan validasi |
|---|---|---|---|
| `email` | string | Ya | Format email valid |
| `password` | string | Ya | Wajib diisi |

**Contoh request:**

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "andi@mail.com",
    "password": "rahasia123"
  }'
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "user": {
      "id": 1,
      "name": "Andi Pratama",
      "email": "andi@mail.com",
      "role": "siswa"
    },
    "token": "1|AbCdEfGhIjKlMnOp",
    "token_type": "Bearer"
  }
}
```

Simpan nilai `token` dan kirim pada header `Authorization: Bearer {token}` untuk endpoint lain.

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Email atau password salah | "Email atau password salah" | Periksa kembali kredensial |
| 422 | Email tidak berformat email atau password kosong | "Validasi gagal" | Isi email valid dan password |
| 429 | Percobaan login melebihi batas | "Terlalu banyak percobaan login. Coba lagi beberapa saat" | Tunggu hingga batas waktu berakhir |

---

### 3.3 Logout

**POST** `/api/logout`

**Fungsi:** menghapus token yang sedang dipakai sehingga sesi berakhir.

**Akses:** wajib login (siswa dan guru).

**Input:** header `Authorization`. Tanpa body.

**Contoh request:**

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Logout berhasil",
  "data": null
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Token tidak dikirim, salah, atau sudah dihapus | "Unauthenticated" | Login ulang dan gunakan token terbaru |

---

### 3.4 Profil Pengguna

**GET** `/api/user`

**Fungsi:** mengambil data pengguna yang sedang login.

**Akses:** wajib login (siswa dan guru).

**Input:** header `Authorization`. Tanpa body dan tanpa parameter.

**Contoh request:**

```bash
curl http://localhost:8000/api/user \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Data pengguna berhasil diambil",
  "data": {
    "id": 1,
    "name": "Andi Pratama",
    "email": "andi@mail.com",
    "role": "siswa",
    "kelas_id": 1
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Token tidak valid atau tidak ada | "Unauthenticated" | Login ulang dan sertakan header `Authorization` |

---

## 4. Nilai Siswa

Seluruh endpoint pada bagian ini hanya dapat diakses role **siswa**, dan hanya untuk data milik sendiri. Role guru akan menerima 403.

### 4.1 Daftar Nilai

**GET** `/api/scores`

**Fungsi:** mengambil riwayat nilai milik siswa yang login.

**Contoh request:**

```bash
curl http://localhost:8000/api/scores \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Daftar nilai berhasil diambil",
  "data": [
    {
      "id": 10,
      "user_id": 1,
      "math_score": 72,
      "reading_score": 85,
      "writing_score": 88,
      "created_at": "2026-11-02T10:15:00Z"
    }
  ]
}
```

Jika belum ada nilai, `data` berupa array kosong `[]`.

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Role bukan siswa | "Akses ditolak. Endpoint ini khusus siswa" | Login menggunakan akun siswa |

---

### 4.2 Tambah Nilai

**POST** `/api/scores`

**Fungsi:** menyimpan nilai Matematika, Membaca, dan Menulis milik siswa.

**Input (body JSON):**

| Field | Tipe | Wajib | Aturan validasi |
|---|---|---|---|
| `math_score` | integer | Ya | Bilangan bulat, 0 sampai 100 |
| `reading_score` | integer | Ya | Bilangan bulat, 0 sampai 100 |
| `writing_score` | integer | Ya | Bilangan bulat, 0 sampai 100 |

**Contoh request:**

```bash
curl -X POST http://localhost:8000/api/scores \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp" \
  -d '{
    "math_score": 72,
    "reading_score": 85,
    "writing_score": 88
  }'
```

**Respons sukses: 201 Created**

```json
{
  "success": true,
  "message": "Nilai berhasil disimpan",
  "data": {
    "id": 10,
    "user_id": 1,
    "math_score": 72,
    "reading_score": 85,
    "writing_score": 88,
    "created_at": "2026-11-02T10:15:00Z"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Role bukan siswa | "Akses ditolak. Endpoint ini khusus siswa" | Gunakan akun siswa |
| 422 | Field kosong, bukan bilangan bulat, atau di luar 0 sampai 100 | "Validasi gagal" dengan `errors.math_score` dan sejenisnya | Isi ketiga nilai dengan bilangan bulat 0 sampai 100 |

Contoh body gagal (422):

```json
{
  "success": false,
  "message": "Validasi gagal",
  "errors": {
    "math_score": ["Nilai matematika harus antara 0 sampai 100"]
  }
}
```

---

### 4.3 Detail Nilai

**GET** `/api/scores/{id}`

**Fungsi:** mengambil satu data nilai.

**Parameter path:**

| Parameter | Tipe | Keterangan |
|---|---|---|
| `id` | integer | ID data nilai |

**Contoh request:**

```bash
curl http://localhost:8000/api/scores/10 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Detail nilai berhasil diambil",
  "data": {
    "id": 10,
    "user_id": 1,
    "math_score": 72,
    "reading_score": 85,
    "writing_score": 88,
    "created_at": "2026-11-02T10:15:00Z"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Data milik siswa lain atau role bukan siswa | "Anda tidak memiliki akses ke data ini" | Gunakan ID milik akun sendiri |
| 404 | ID tidak ada | "Data nilai tidak ditemukan" | Periksa ID melalui `GET /api/scores` |

---

### 4.4 Perbarui Nilai

**PUT** `/api/scores/{id}`

**Fungsi:** memperbarui data nilai milik sendiri.

**Parameter path:** `id` (integer, ID data nilai).

**Input (body JSON):** sama dengan tambah nilai (`math_score`, `reading_score`, `writing_score`, seluruhnya wajib, bilangan bulat 0 sampai 100).

**Contoh request:**

```bash
curl -X PUT http://localhost:8000/api/scores/10 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp" \
  -d '{
    "math_score": 78,
    "reading_score": 85,
    "writing_score": 88
  }'
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Nilai berhasil diperbarui",
  "data": {
    "id": 10,
    "user_id": 1,
    "math_score": 78,
    "reading_score": 85,
    "writing_score": 88,
    "created_at": "2026-11-02T10:15:00Z"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Data milik siswa lain atau role bukan siswa | "Anda tidak memiliki akses ke data ini" | Gunakan ID milik akun sendiri |
| 404 | ID tidak ada | "Data nilai tidak ditemukan" | Periksa ID yang digunakan |
| 422 | Validasi nilai gagal | "Validasi gagal" | Isi nilai dengan bilangan bulat 0 sampai 100 |

---

### 4.5 Hapus Nilai

**DELETE** `/api/scores/{id}`

**Fungsi:** menghapus data nilai milik sendiri.

**Parameter path:** `id` (integer, ID data nilai).

**Contoh request:**

```bash
curl -X DELETE http://localhost:8000/api/scores/10 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Nilai berhasil dihapus",
  "data": null
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Data milik siswa lain atau role bukan siswa | "Anda tidak memiliki akses ke data ini" | Gunakan ID milik akun sendiri |
| 404 | ID tidak ada | "Data nilai tidak ditemukan" | Periksa ID yang digunakan |

---

## 5. Prediksi (Analisis Profil Belajar)

Seluruh endpoint pada bagian ini hanya dapat diakses role **siswa**, dan hanya untuk data milik sendiri.

### 5.1 Buat Analisis

**POST** `/api/predictions`

**Fungsi:** mengirim nilai ke komponen Machine Learning (K-Means) untuk menentukan tipe belajar (Analitis, Verbal, atau Seimbang), menentukan fokus belajar dari nilai terendah, mengambil saran belajar, lalu menyimpan hasilnya.

**Input (body JSON):**

| Field | Tipe | Wajib | Aturan validasi |
|---|---|---|---|
| `score_id` | integer | Ya | Wajib diisi, berupa angka, dan harus ada di data nilai milik pengguna yang login |

**Contoh request:**

```bash
curl -X POST http://localhost:8000/api/predictions \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp" \
  -d '{
    "score_id": 10
  }'
```

**Respons sukses: 201 Created**

```json
{
  "success": true,
  "message": "Analisis profil belajar berhasil",
  "data": {
    "id": 5,
    "score_id": 10,
    "learning_type": "Verbal",
    "focus_subject": "Matematika",
    "recommendation": "Perbanyak latihan soal secara bertahap dan ulangi konsep dasar hitungan setiap hari.",
    "created_at": "2026-11-02T10:16:00Z"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | `score_id` milik pengguna lain atau role bukan siswa | "Anda tidak memiliki akses ke data ini" | Gunakan `score_id` milik akun sendiri |
| 404 | `score_id` tidak ditemukan | "Data nilai tidak ditemukan" | Periksa ID melalui `GET /api/scores` |
| 422 | `score_id` kosong atau bukan angka | "Validasi gagal" | Kirim `score_id` berupa angka |
| 503 | Layanan ML tidak dapat dihubungi | "Layanan Machine Learning tidak tersedia" | Coba lagi beberapa saat, atau hubungi pengelola sistem |

---

### 5.2 Riwayat Analisis

**GET** `/api/predictions`

**Fungsi:** mengambil seluruh riwayat hasil analisis milik siswa yang login.

**Contoh request:**

```bash
curl http://localhost:8000/api/predictions \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Riwayat analisis berhasil diambil",
  "data": [
    {
      "id": 5,
      "score_id": 10,
      "learning_type": "Verbal",
      "focus_subject": "Matematika",
      "recommendation": "Perbanyak latihan soal secara bertahap dan ulangi konsep dasar hitungan setiap hari.",
      "created_at": "2026-11-02T10:16:00Z"
    }
  ]
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Role bukan siswa | "Akses ditolak. Endpoint ini khusus siswa" | Gunakan akun siswa |

---

### 5.3 Detail Analisis

**GET** `/api/predictions/{id}`

**Fungsi:** mengambil satu hasil analisis.

**Parameter path:** `id` (integer, ID hasil analisis).

**Contoh request:**

```bash
curl http://localhost:8000/api/predictions/5 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Detail analisis berhasil diambil",
  "data": {
    "id": 5,
    "score_id": 10,
    "learning_type": "Verbal",
    "focus_subject": "Matematika",
    "recommendation": "Perbanyak latihan soal secara bertahap dan ulangi konsep dasar hitungan setiap hari.",
    "created_at": "2026-11-02T10:16:00Z"
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Hasil milik siswa lain atau role bukan siswa | "Anda tidak memiliki akses ke data ini" | Gunakan ID milik akun sendiri |
| 404 | ID tidak ada | "Data analisis tidak ditemukan" | Periksa ID melalui `GET /api/predictions` |

---

## 6. Saran Belajar

### 6.1 Daftar Saran

**GET** `/api/recommendations`

**Fungsi:** mengambil data saran belajar per mata pelajaran dan tipe belajar.

**Akses:** wajib login (siswa dan guru, hanya baca).

**Contoh request:**

```bash
curl http://localhost:8000/api/recommendations \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 1|AbCdEfGhIjKlMnOp"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Daftar saran belajar berhasil diambil",
  "data": [
    {
      "id": 1,
      "mata_pelajaran": "Matematika",
      "tipe_belajar": "Verbal",
      "isi_saran": "Perbanyak latihan soal secara bertahap dan ulangi konsep dasar hitungan setiap hari."
    }
  ]
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |

---

## 7. Fitur Guru

Seluruh endpoint pada bagian ini hanya dapat diakses role **guru**, dan hanya untuk kelas yang diampunya.

### 7.1 Daftar Siswa Kelas

**GET** `/api/teacher/students?class_id={class_id}`

**Fungsi:** menampilkan daftar siswa di kelas guru beserta tipe belajar dan fokus belajar dari hasil analisis terakhir.

**Parameter query:**

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `class_id` | integer | Ya | ID kelas yang diampu guru |

**Contoh request:**

```bash
curl "http://localhost:8000/api/teacher/students?class_id=1" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 2|QrStUvWxYzAbCdEf"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Daftar siswa berhasil diambil",
  "data": [
    {
      "id": 1,
      "name": "Andi Pratama",
      "learning_type": "Verbal",
      "focus_subject": "Matematika"
    },
    {
      "id": 2,
      "name": "Budi Santoso",
      "learning_type": null,
      "focus_subject": null
    }
  ]
}
```

Nilai `null` berarti siswa belum pernah melakukan analisis. Email dan nilai siswa tidak ditampilkan.

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Role bukan guru atau kelas bukan milik guru | "Akses ditolak" | Login sebagai guru dan gunakan `class_id` kelas yang diampu |
| 404 | Kelas tidak ditemukan | "Kelas tidak ditemukan" | Periksa `class_id` |
| 422 | `class_id` tidak dikirim | "Validasi gagal" | Tambahkan `?class_id=...` pada URL |

---

### 7.2 Ringkasan Kelas

**GET** `/api/teacher/summary?class_id={class_id}`

**Fungsi:** menampilkan jumlah siswa per tipe belajar dan per fokus belajar dalam satu kelas.

**Parameter query:**

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `class_id` | integer | Ya | Harus kelas yang diampu guru tersebut |

**Contoh request:**

```bash
curl "http://localhost:8000/api/teacher/summary?class_id=1" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer 2|QrStUvWxYzAbCdEf"
```

**Respons sukses: 200 OK**

```json
{
  "success": true,
  "message": "Ringkasan kelas berhasil diambil",
  "data": {
    "class_id": 1,
    "total_students": 30,
    "learning_types": {
      "Analitis": 9,
      "Verbal": 12,
      "Seimbang": 9
    },
    "focus_subjects": {
      "Matematika": 14,
      "Membaca": 6,
      "Menulis": 10
    }
  }
}
```

**Respons gagal:**

| Status | Pemicu | Pesan | Cara memperbaiki |
|---|---|---|---|
| 401 | Belum login | "Unauthenticated" | Sertakan token yang valid |
| 403 | Role bukan guru atau kelas bukan milik guru | "Akses ditolak" | Login sebagai guru dan gunakan kelas yang diampu |
| 404 | Kelas tidak ditemukan | "Kelas tidak ditemukan" | Periksa `class_id` |
| 422 | `class_id` tidak dikirim | "Validasi gagal" | Tambahkan `?class_id=...` pada URL |

---

## 8. Endpoint Internal Machine Learning

**POST** `{ML_URL}/predict`

**Fungsi:** menerima tiga nilai siswa dan mengembalikan klaster K-Means beserta tipe belajar dan fokus belajar.

**Akses:** internal. Hanya dipanggil oleh Laravel menggunakan kunci API internal. Tidak dipanggil langsung oleh aplikasi mobile dan bukan endpoint publik.

**Input (body JSON):**

| Field | Tipe | Wajib |
|---|---|---|
| `math_score` | integer | Ya |
| `reading_score` | integer | Ya |
| `writing_score` | integer | Ya |

**Contoh request:**

```bash
curl -X POST {ML_URL}/predict \
  -H "Content-Type: application/json" \
  -H "X-Internal-Key: {INTERNAL_API_KEY}" \
  -d '{"math_score": 72, "reading_score": 85, "writing_score": 88}'
```

**Respons sukses: 200 OK**

```json
{
  "cluster": 1,
  "learning_type": "Verbal",
  "focus_subject": "Matematika"
}
```

**Respons gagal:** jika layanan tidak dapat dihubungi atau gagal merespons, Laravel mengembalikan **503** ke klien dengan pesan "Layanan Machine Learning tidak tersedia".

---

## 9. Catatan Keamanan

- Endpoint publik hanya `POST /api/register` dan `POST /api/login`. Endpoint lain dilindungi middleware `auth:sanctum`.
- Pembatasan akses dilakukan dengan pengecekan role dan kepemilikan data. Akses yang tidak sesuai dijawab 403.
- Data yang tidak pernah ditampilkan pada respons: password (disimpan dalam bentuk hash), `remember_token`, token akses (kecuali pada respons login), data pribadi pengguna lain, kunci API internal, dan alamat layanan ML.
- Seluruh komunikasi pada lingkungan produksi menggunakan HTTPS.
- Seluruh masukan divalidasi di sisi server, dan login dibatasi rate limiting.
- Hasil analisis bersifat kecenderungan berdasarkan pola nilai, bukan diagnosis gaya belajar.