# Dokumentasi API SanctumLab

## Base URL

Untuk server pengembangan Laravel:

```text
http://localhost:8000
```

Semua URL contoh di bawah menggunakan base URL tersebut. Kirim header berikut untuk endpoint yang menerima atau mengembalikan JSON:

```http
Accept: application/json
Content-Type: application/json
```

## Autentikasi

Endpoint yang dilindungi menggunakan Laravel Sanctum melalui header Bearer token:

```http
Authorization: Bearer <access_token>
```

Token diperoleh dari respons `POST /api/register` atau `POST /api/login`. Jika token tidak ada, tidak valid, atau dicabut, API mengembalikan HTTP `401 Unauthorized`.

---

# 1. Registrasi

## `POST /api/register`

Membuat akun baru dan langsung mengeluarkan personal access token.

### Akses

- Autentikasi: tidak diperlukan
- Header: `Accept: application/json`, `Content-Type: application/json`
- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 255 karakter |
| `email` | string | Ya | Format email, maksimal 255 karakter, unik |
| `password` | string | Ya | Minimal 8 karakter |

### Contoh request

```http
POST http://localhost:8000/api/register
Accept: application/json
Content-Type: application/json

{
  "name": "Pengguna A",
  "email": "a@lab.test",
  "password": "BelajarLab!2026"
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 1,
    "name": "Pengguna A",
    "email": "a@lab.test",
    "email_verified_at": null,
    "created_at": "2026-11-30T12:21:09.000000Z",
    "updated_at": "2026-11-30T12:21:09.000000Z"
  },
  "access_token": "1|contohPlainTextToken",
  "token_type": "Bearer"
}
```

### Respons gagal

| Pemicu | Status | Pesan/field dikenali | Cara memperbaiki |
|---|---:|---|---|
| Salah satu field wajib tidak dikirim | `422` | Field berada di objek `errors` | Isi `name`, `email`, dan `password` |
| Format email salah | `422` | `errors.email` | Gunakan format email yang valid |
| Email sudah terdaftar | `422` | `errors.email` | Gunakan email lain atau lakukan login |
| Password kurang dari 8 karakter | `422` | `errors.password` | Gunakan password minimal 8 karakter |

Contoh respons validasi:

```json
{
  "message": "The email field must be a valid email address. (and 1 more error)",
  "errors": {
    "email": [
      "The email field must be a valid email address."
    ],
    "password": [
      "The password field must be at least 8 characters."
    ]
  }
}
```

---

# 2. Login

## `POST /api/login`

Memvalidasi kredensial dan mengeluarkan personal access token baru.

### Akses

- Autentikasi: tidak diperlukan
- Header: `Accept: application/json`, `Content-Type: application/json`
- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `email` | string | Ya | Format email |
| `password` | string | Ya | String |

### Contoh request

```http
POST http://localhost:8000/api/login
Accept: application/json
Content-Type: application/json

{
  "email": "a@lab.test",
  "password": "BelajarLab!2026"
}
```

### Respons sukses

Status: `200 OK`

```json
{
  "message": "Login berhasil.",
  "access_token": "2|contohPlainTextToken",
  "token_type": "Bearer"
}
```

### Respons gagal

| Pemicu | Status | Pesan dikenali | Cara memperbaiki |
|---|---:|---|---|
| Email/password tidak dikirim atau email tidak valid | `422` | Detail ada di `errors` | Kirim email dan password yang valid |
| Email atau password salah | `401` | `{"message":"Kredensial salah."}` | Periksa email dan password |

---

# 3. Pengguna Saat Ini

## `GET /api/user`

Mengambil data akun yang diidentifikasi oleh Bearer token saat ini.

### Akses

- Autentikasi: wajib
- Header: `Authorization: Bearer <access_token>`

### Contoh request

```http
GET http://localhost:8000/api/user
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

### Respons sukses

Status: `200 OK`

```json
{
  "id": 1,
  "name": "Pengguna A",
  "email": "a@lab.test",
  "email_verified_at": null,
  "created_at": "2026-11-30T12:21:09.000000Z",
  "updated_at": "2026-11-30T12:21:09.000000Z"
}
```

### Respons gagal

Status: `401 Unauthorized`

```json
{
  "message": "Unauthenticated."
}
```

Perbaiki dengan login ulang atau kirim token yang belum dicabut pada header `Authorization`.

---

# 4. Logout

## `POST /api/logout`

Mencabut seluruh personal access token milik pengguna saat ini.

### Akses

- Autentikasi: wajib
- Header: `Authorization: Bearer <access_token>`
- Body: tidak diperlukan

### Contoh request

```http
POST http://localhost:8000/api/logout
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

### Respons sukses

Status: `200 OK`

```json
{
  "message": "Semua token akun dicabut."
}
```

### Respons gagal

- `401 Unauthorized`: token tidak dikirim, salah, kedaluwarsa, atau sudah dicabut. Login ulang untuk memperoleh token baru.

---

# 5. Postingan

Semua endpoint postingan dilindungi middleware Sanctum.

## 5.1 Daftar Postingan

## `GET /api/posts`

Menampilkan semua postingan, diurutkan dari yang terbaru.

### Akses

- Autentikasi: wajib
- Header: `Authorization: Bearer <access_token>`
- Parameter: tidak ada

### Contoh request

```http
GET http://localhost:8000/api/posts
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 1,
      "title": "Pengumuman Laboratorium",
      "content": "Laboratorium ditutup sementara pada akhir pekan.",
      "slug": "pengumuman-laboratorium",
      "status": 1,
      "created_at": "2026-11-30T12:21:09.000000Z",
      "updated_at": "2026-11-30T12:21:09.000000Z"
    }
  ],
  "message": "Daftar postingan.",
  "success": true
}
```

## 5.2 Detail Postingan

## `GET /api/posts/{post}`

Menampilkan satu postingan berdasarkan ID.

### Akses

- Autentikasi: wajib
- Parameter path:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

### Contoh request

```http
GET http://localhost:8000/api/posts/1
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 1,
    "title": "Pengumuman Laboratorium",
    "content": "Laboratorium ditutup sementara pada akhir pekan.",
    "slug": "pengumuman-laboratorium",
    "status": 1,
    "created_at": "2026-11-30T12:21:09.000000Z",
    "updated_at": "2026-11-30T12:21:09.000000Z"
  },
  "message": "Detail postingan.",
  "success": true
}
```

### Respons gagal

- `404 Not Found`: tidak ada postingan dengan ID pada parameter `post`. Periksa ID atau ambil daftar postingan terlebih dahulu.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

---

## 5.3 Membuat Postingan

## `POST /api/posts`

Membuat postingan baru. Slug dibuat otomatis dari `title`.

### Akses

- Autentikasi: wajib
- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `title` | string | Ya | Maksimal 155 karakter |
| `content` | string | Ya | String |
| `status` | integer | Ya | Hanya `0` atau `1` |

Contoh status: `0` = tidak aktif/draft; `1` = aktif/published, sesuai validasi integer dan nilai yang diterima.

### Contoh request

```http
POST http://localhost:8000/api/posts
Accept: application/json
Content-Type: application/json
Authorization: Bearer 2|contohPlainTextToken

{
  "title": "Pengumuman Laboratorium",
  "content": "Laboratorium ditutup sementara pada akhir pekan.",
  "status": 1
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 1,
    "title": "Pengumuman Laboratorium",
    "content": "Laboratorium ditutup sementara pada akhir pekan.",
    "slug": "pengumuman-laboratorium",
    "status": 1,
    "created_at": "2026-11-30T12:21:09.000000Z",
    "updated_at": "2026-11-30T12:21:09.000000Z"
  },
  "message": "Post dibuat.",
  "success": true
}
```

### Respons gagal

Status: `422 Unprocessable Entity`

```json
{
  "message": "The title field is required.",
  "errors": {
    "title": [
      "The title field is required."
    ],
    "content": [
      "The content field is required."
    ],
    "status": [
      "The status field is required."
    ]
  }
}
```

- `title`: wajib dan maksimal 155 karakter.
- `content`: wajib dan harus berupa string.
- `status`: wajib, berupa integer, serta hanya boleh `0` atau `1`.

---

## 5.4 Mengubah Postingan

## `PUT /api/posts/{post}` atau `PATCH /api/posts/{post}`

Memperbarui seluruh atau sebagian field postingan.

Meskipun route mendukung PATCH dan PUT, controller mewajibkan `title`, `content`, dan `status` pada setiap request pembaruan.

### Akses

- Autentikasi: wajib
- Parameter path:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

- Body: `title`, `content`, dan `status` wajib, dengan aturan yang sama seperti pembuatan.

### Contoh request

```http
PATCH http://localhost:8000/api/posts/1
Accept: application/json
Content-Type: application/json
Authorization: Bearer 2|contohPlainTextToken

{
  "title": "Pengumuman Laboratorium Terbaru",
  "content": "Laboratorium dibuka kembali mulai Senin.",
  "status": 1
}
```

### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 1,
    "title": "Pengumuman Laboratorium Terbaru",
    "content": "Laboratorium dibuka kembali mulai Senin.",
    "slug": "pengumuman-laboratorium-terbaru",
    "status": 1,
    "created_at": "2026-11-30T12:21:09.000000Z",
    "updated_at": "2026-11-30T12:30:00.000000Z"
  },
  "message": "Post diperbarui.",
  "success": true
}
```

### Respons gagal

- `422 Unprocessable Entity`: salah satu field tidak memenuhi aturan validasi. Perbaiki `title`, `content`, atau `status`.
- `404 Not Found`: ID postingan tidak ditemukan.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

---

## 5.5 Menghapus Postingan

## `DELETE /api/posts/{post}`

Menghapus satu postingan berdasarkan ID.

### Akses

- Autentikasi: wajib
- Parameter path:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

### Contoh request

```http
DELETE http://localhost:8000/api/posts/1
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Post dihapus.",
  "success": true
}
```

### Respons gagal

- `404 Not Found`: postingan tidak ditemukan.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

---

# 6. Permintaan Alat

File [routes/integrasi04.php](routes/integrasi04.php) berisi lima endpoint permintaan alat beserta controller, resource, policy, model, dan migration. Namun pada konfigurasi `route:list` saat ini, file tersebut **belum dimuat** oleh [bootstrap/app.php](bootstrap/app.php), sehingga endpoint berikut belum terdaftar dan belum dapat dipanggil melalui HTTP.

Setelah route dimuat, endpoint yang tersedia akan menjadi berikut.

## `GET /api/permintaan`

Menampilkan permintaan milik pengguna yang sedang login saja.

- Autentikasi: Sanctum bearer token
- Parameter: tidak ada
- Sukses: `200 OK`, contoh respons:

```json
{
  "data": [
    {
      "id": 1,
      "nama_alat": "Kamera laboratorium",
      "keperluan": "Dokumentasi proyek multimedia kelompok",
      "tanggal_pinjam": "2026-10-26"
    }
  ]
}
```

## `POST /api/permintaan`

Membuat permintaan alat milik pengguna yang login.

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `nama_alat` | string | Ya | Maksimal 100 karakter |
| `keperluan` | string | Ya | Minimal 10 dan maksimal 500 karakter |
| `tanggal_pinjam` | string | Ya | Format kalender `Y-m-d`, contohnya `2026-10-26` |
| `user_id` | - | Tidak boleh ada | Field ini ditolak jika dikirim, termasuk bernilai kosong atau `null` |

Contoh request:

```http
POST http://localhost:8000/api/permintaan
Accept: application/json
Content-Type: application/json
Authorization: Bearer 2|contohPlainTextToken

{
  "nama_alat": "Kamera laboratorium",
  "keperluan": "Dokumentasi proyek multimedia kelompok",
  "tanggal_pinjam": "2026-10-26"
}
```

Sukses: `201 Created`

```json
{
  "data": {
    "id": 1,
    "nama_alat": "Kamera laboratorium",
    "keperluan": "Dokumentasi proyek multimedia kelompok",
    "tanggal_pinjam": "2026-10-26"
  }
}
```

Gagal:

- `401 Unauthorized`: tanpa atau dengan token tidak valid.
- `422 Unprocessable Entity`: field wajib tidak ada, `nama_alat` lebih dari 100 karakter, `keperluan` kurang dari 10 atau lebih dari 500 karakter, `tanggal_pinjam` bukan format `Y-m-d`/tanggal kalender yang tidak valid, atau `user_id` dikirim.

## `GET /api/permintaan/{permintaan}`

Melihat detail permintaan milik pengguna yang login.

Parameter path: `permintaan` = ID permintaan.

- Sukses: `200 OK`, format respons sama dengan objek pada `POST`.
- `403 Forbidden`: permintaan dimiliki pengguna lain. Gunakan permintaan milik akun token saat ini.
- `404 Not Found`: ID tidak ditemukan.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

## `PATCH /api/permintaan/{permintaan}`

Memperbarui permintaan milik pengguna yang login. Field bersifat opsional saat pembaruan, tetapi setiap field yang dikirim harus mengikuti aturan validasi yang sama.

Contoh request:

```http
PATCH http://localhost:8000/api/permintaan/1
Accept: application/json
Content-Type: application/json
Authorization: Bearer 2|contohPlainTextToken

{
  "nama_alat": "Tripod laboratorium"
}
```

Sukses: `200 OK`, dengan objek `data` permintaan yang sudah diperbarui.

Gagal:

- `403 Forbidden`: permintaan dimiliki pengguna lain.
- `422 Unprocessable Entity`: field bernilai `null`, `user_id` dikirim, tanggal tidak valid, atau nilai lain melanggar aturan.
- `404 Not Found`: ID tidak ditemukan.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

## `DELETE /api/permintaan/{permintaan}`

Menghapus permintaan milik pengguna yang login.

Contoh request:

```http
DELETE http://localhost:8000/api/permintaan/1
Accept: application/json
Authorization: Bearer 2|contohPlainTextToken
```

- Sukses: `204 No Content`, tanpa body.
- `403 Forbidden`: permintaan dimiliki pengguna lain.
- `404 Not Found`: ID tidak ditemukan.
- `401 Unauthorized`: token tidak dikirim atau tidak valid.

---

# Ringkasan HTTP Error Umum

| Status | Arti | Tindakan |
|---:|---|---|
| `401 Unauthorized` | Bearer token tidak ada atau tidak diterima | Jalankan login/register dan kirim token pada `Authorization` |
| `403 Forbidden` | Akun terautentikasi tidak memiliki izin | Gunakan akun pemilik resource atau minta otorisasi |
| `404 Not Found` | Route atau resource tidak ditemukan | Periksa method dan ID pada URL |
| `422 Unprocessable Entity` | Body tidak lolos validasi | Perbaiki field yang tercantum di objek `errors` |
