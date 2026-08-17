# Todo API (Express + Sequelize + MySQL)

Project ini merupakan REST API sederhana untuk mengelola data **Todo** menggunakan **Express.js**, **Sequelize**, dan **MySQL**.

Sistem menggunakan autentikasi berbasis **session** dengan `express-session`, bukan JWT. User yang sudah login dapat melakukan CRUD Todo.

## Fitur

* Register user
* Login user
* Logout user
* Session authentication
* Menampilkan daftar Todo
* Menambahkan Todo
* Mengubah Todo
* Menghapus Todo
* Response API dengan format yang konsisten

## Struktur Folder

```text
PAW-ANTARA-WEEK9-main/
├── app.js
├── config/
│   └── database.js
├── controllers/
│   ├── auth.controller.js
│   └── todo.controller.js
├── middlewares/
│   └── auth.middleware.js
├── models/
│   ├── index.js
│   ├── todo.model.js
│   └── user.model.js
├── routes/
│   ├── auth.routes.js
│   └── todo.routes.js
├── seeders/
│   └── seed.js
├── utils/
│   └── response.js
├── screenshots/
│   ├── login.png
│   ├── get-todo.png
│   ├── create-todo.png
│   ├── update-todo.png
│   └── delete-todo.png
├── .env.example
├── package.json
└── README.md
```

## Database

Project menggunakan **MySQL** melalui Laragon.

Buat database terlebih dahulu:

```sql
CREATE DATABASE todo_db;
```

Konfigurasi `.env`:

```env
PORT=3000

DB_HOST=localhost
DB_PORT=3306
DB_NAME=todo_db
DB_USER=root
DB_PASS=

SESSION_SECRET=ganti-dengan-secret-yang-random
```

## Instalasi

Install dependency:

```bash
npm install
```

Jika driver MySQL belum tersedia:

```bash
npm install mysql2
```

Jalankan server:

```bash
npm run dev
```

Tabel `users` dan `todos` akan dibuat otomatis menggunakan `sequelize.sync()`.

## Seeder

Untuk menambahkan data dummy:

```bash
npm run seed
```

Akun yang dapat digunakan untuk pengujian:

```text
username: rizki
password: password123
```

## Endpoint

### Auth

| Method | Endpoint             | Body                     | Keterangan                |
| ------ | -------------------- | ------------------------ | ------------------------- |
| POST   | `/api/auth/register` | `{ username, password }` | Register user baru        |
| POST   | `/api/auth/login`    | `{ username, password }` | Login dan membuat session |
| POST   | `/api/auth/logout`   | -                        | Logout                    |

### Todo

Endpoint Todo hanya dapat digunakan setelah user berhasil login.

| Method | Endpoint         | Body                   | Keterangan                  |
| ------ | ---------------- | ---------------------- | --------------------------- |
| GET    | `/api/todos`     | -                      | Menampilkan semua Todo user |
| POST   | `/api/todos`     | `{ title }`            | Menambahkan Todo            |
| PUT    | `/api/todos/:id` | `{ title?, is_done? }` | Mengubah Todo               |
| DELETE | `/api/todos/:id` | -                      | Menghapus Todo              |

## Format Response

Semua response menggunakan format yang konsisten:

```json
{
  "code": 200,
  "success": true,
  "message": "...",
  "data": {}
}
```

## Hasil Pengujian

Pengujian dilakukan menggunakan **Thunder Client**.

### 1. Login

Endpoint:

```text
POST http://localhost:3000/api/auth/login
```

Body:

```json
{
  "username": "rizki",
  "password": "password123"
}
```

Hasil:

```text
200 OK
Login berhasil
```

<img width="1600" height="848" alt="WhatsApp Image 2026-08-17 at 19 49 46" src="https://github.com/user-attachments/assets/a855350c-3a6e-47e3-8f32-b78e31c68153" />




### 2. Menampilkan Todo

Endpoint:

```text
GET http://localhost:3000/api/todos
```

Hasil:

```text
200 OK
Berhasil ambil todo
```

<img width="1600" height="848" alt="WhatsApp Image 2026-08-17 at 19 49 46" src="https://github.com/user-attachments/assets/51b95c32-dbf7-4dcd-af46-138eb38af6e6" />




### 3. Menambahkan Todo

Endpoint:

```text
POST http://localhost:3000/api/todos
```

Body:

```json
{
  "title": "Mengerjakan tugas PAW"
}
```

Hasil:

```text
201 Created
Todo berhasil ditambahkan
```

<img width="1600" height="851" alt="WhatsApp Image 2026-08-17 at 19 53 03" src="https://github.com/user-attachments/assets/36bddb4b-67a9-4ad2-a0cf-6c41f4694742" />




### 4. Mengubah Todo

Endpoint:

```text
PUT http://localhost:3000/api/todos/6
```

Body:

```json
{
  "title": "Mengerjakan tugas PAW selesai",
  "is_done": true
}
```

Hasil:

```text
200 OK
Todo berhasil diupdate
```

<img width="1600" height="850" alt="WhatsApp Image 2026-08-17 at 19 54 44" src="https://github.com/user-attachments/assets/af2d13df-4e49-48a1-b4d5-9c4ac737e35c" />




### 5. Menghapus Todo

Endpoint:

```text
DELETE http://localhost:3000/api/todos/6
```

Hasil:

```text
200 OK
Todo berhasil dihapus
```

<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/270948d5-b1ff-4394-96bc-597a8b07e0f1" />




## Kesimpulan

Berdasarkan hasil pengujian menggunakan Thunder Client, fitur utama Todo API berhasil dijalankan dengan baik, yaitu:

* Login berhasil
* Menampilkan Todo berhasil
* Menambahkan Todo berhasil
* Mengubah Todo berhasil
* Menghapus Todo berhasil
* Session authentication berjalan dengan baik

Project berhasil dijalankan menggunakan **Express.js, Sequelize, MySQL, dan Laragon**.
