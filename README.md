# Tugas 1 - CRUD KTP

---
## Endpoint API

### Base URL
```
http://localhost:8080/ktp
```

## Tampilan Web
![Tampilan](./SS/tampilan.png)
![Tambah data](./SS/tambah.png)
![After](./SS/after.png)

---

### 1. Create KTP (Tambah KTP)

**Endpoint:**
```
POST localhost:8080/ktp
```


**Request Body:**
```json
{
  "nomorKtp": "3404012345678901",
  "namaLengkap": "Gibran Rafi Pratama",
  "tanggalLahir": "2003-05-15",
  "alamat": "Jl. Ringroad Selatan, Bantul",
  "jenisKelamin": "Laki-laki"
}
```

**Response Body (Success - 201 Created):**
```json
{
  "status": "success",
  "data": {
    "id": 1,
    "nomorKtp": "3404012345678901",
    "namaLengkap": "Gibran Rafi Pratama",
    "alamat": "Jl. Ringroad Selatan, Bantul",
    "tanggalLahir": "2003-05-15",
    "jenisKelamin": "Laki-laki"
  },
  "message": "Data berhasil ditambahkan"
}
```

---

### 2. Menambahkan Data KTP Duplikat

**Endpoint:**
```
POST localhost:8080/ktp
```

**Request Body:**
```json
{
  "nomorKtp": "348454134853315",
  "namaLengkap": "Oktaviola Ramadhani",
  "tempatLahir": "Denpasar",
  "tanggalLahir": "2005-10-29",
  "alamat": "Jl. Kasihan, Bantul",
  "jenisKelamin": "Perempuan"
}
```
**Response Body (BadRequest - 400 Error):**
```json
{
"message": "Nomor KTP already exists: 348454134853315",
"status": "error"
}
```
---

### 3. Get All Users (Ambil Semua User)

**Endpoint:**
```
GET localhost:8080/ktp
```


**Response Body (Success - 200 OK):**
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "nomorKtp": "3404012345678901",
      "namaLengkap": "Gibran Rafi Pratama",
      "alamat": "Jl. Ringroad Selatan, Bantul",
      "tanggalLahir": "2003-05-15",
      "jenisKelamin": "Laki-laki"
    },
    {
      "id": 2,
      "nomorKtp": "348454134853315",
      "namaLengkap": "Oktaviola Ramadhani",
      "alamat": "Jl. Kasihan, Bantul",
      "tanggalLahir": "2003-05-15",
      "jenisKelamin": "Perempuan"
    }
  ],
  "message": "Data berhasil diambil"
}
```

---

### 4. Get User By ID (Ambil User Berdasarkan ID)

**Endpoint:**
```
GET localhost:8080/ktp/{id}
```

**Contoh:**
```
GET localhost:8080/ktp/2
```


**Response Body (Success - 200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": 2,
    "nomorKtp": "348454134853315",
    "namaLengkap": "Oktaviola Ramadhani",
    "alamat": "Jl. Kasihan, Bantul",
    "tanggalLahir": "2003-05-15",
    "jenisKelamin": "Perempuan"
  },
  "message": "Data berhasil ditemukan"
}
```

**Response Body (Failed - 404):**
```json
{
  "message": "KTP not found",
  "status": "error"
}
```

---

### 5. Update User (Perbarui Data User)

**Endpoint:**
```
PUT localhost:8080/ktp/{id}
```

**Contoh:**
```
PUT localhost:8080/ktp/2
```



**Request Body:**
```json
{
  "nomorKtp": "348454134853315",
  "namaLengkap": "Oktaviola Ramadhani",
  "tempatLahir": "Denpasar",
  "tanggalLahir": "2005-10-29",
  "alamat": "Jl. Kasihan, Bantul",
  "jenisKelamin": "Perempuan"
}
```

**Response Body (Success - 200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": 2,
    "nomorKtp": "348454134853315",
    "namaLengkap": "Oktaviola Ramadhani",
    "alamat": "Jl. Kasihan, Bantul",
    "tanggalLahir": "2005-10-29",
    "jenisKelamin": "Perempuan"
  },
  "message": "Data berhasil diperbarui"
}
```

**Response Body (Failed - 404):**
```json
{
  "message": "KTP not found",
  "status": "error"
}
```

---

### 6. Delete User (Hapus User)

**Endpoint:**
```
DELETE localhost:8080/ktp/{id}
```

**Contoh:**
```
DELETE localhost:8080/ktp/3
```



**Response Body (Success - 200 OK):**
```json
{
    "message": "Data berhasil dihapus",
    "status": "success"
}
```

**Response Body (Failed - 404):**
```json
{
  "message": "KTP not found",
  "status": "error"
}
```

---


## Ringkasan Endpoint

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| POST | `/ktp` | Tambah data KTP baru |
| GET | `/ktp` | Ambil semua data KTP |
| GET | `/ktp/{id}` | Ambil data KTP berdasarkan ID |
| PUT | `/ktp/{id}` | Perbarui data KTP berdasarkan ID |
| DELETE | `/ktp/{id}` | Hapus data KTP berdasarkan ID |