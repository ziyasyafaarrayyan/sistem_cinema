# sistem_cinema
---

![MySQL](https://img.shields.io/badge/MySQL-Database-blue)
---

# 📀 Database: `db_cinema`

Database ini dibuat menggunakan MySQL untuk mengelola data film, sutradara, dan genre. Struktur dirancang dengan relasi antar tabel menggunakan foreign key untuk menjaga integritas data.

---

## 1. Struktur Database

### 1.1 Membuat Database

```sql
CREATE DATABASE db_cinema;
USE db_cinema;
```

---

## 2. Struktur Tabel

### 2.1 Tabel `sutradara`

Menyimpan data master sutradara.

```sql
CREATE TABLE sutradara (
    id_sutradara INT PRIMARY KEY AUTO_INCREMENT,
    nama_sutradara VARCHAR(100),
    negara_asal VARCHAR(50),
    tahun_lahir INT
);
```

**Penjelasan Kolom:**

* `id_sutradara` → Primary key (unik, auto increment)
* `nama_sutradara` → Nama sutradara
* `negara_asal` → Negara asal sutradara
* `tahun_lahir` → Tahun kelahiran

---

### 2.2 Tabel `genre`

Menyimpan kategori film.

```sql
CREATE TABLE genre (
    id_genre INT PRIMARY KEY AUTO_INCREMENT,
    nama_genre VARCHAR(50),
    keterangan VARCHAR(100)
);
```

**Penjelasan Kolom:**

* `id_genre` → Primary key
* `nama_genre` → Nama genre
* `keterangan` → Deskripsi singkat genre

---

### 2.3 Tabel `film`

Menyimpan data film serta relasinya ke sutradara dan genre.

```sql
CREATE TABLE film (
    id_film INT PRIMARY KEY AUTO_INCREMENT,
    judul_film VARCHAR(100),
    tahun_rilis INT,
    durasi_menit INT,
    id_sutradara INT,
    id_genre INT,
    FOREIGN KEY (id_sutradara) REFERENCES sutradara(id_sutradara),
    FOREIGN KEY (id_genre) REFERENCES genre(id_genre)
);
```

**Relasi:**

* `film.id_sutradara` → mengacu ke `sutradara.id_sutradara`
* `film.id_genre` → mengacu ke `genre.id_genre`

Relasi ini memastikan data film terhubung langsung dengan sutradara dan genre yang valid.

---

## 3. Data yang Digunakan

### 3.1 Data Sutradara

| id | Nama              | Negara          | Tahun Lahir |
| -- | ----------------- | --------------- | ----------- |
| 1  | Christopher Nolan | Inggris         | 1970        |
| 2  | Joko Anwar        | Indonesia       | 1976        |
| 3  | Bong Joon-ho      | Korea Selatan   | 1969        |
| 4  | Steven Spielberg  | Amerika Serikat | 1946        |
| 5  | Greta Gerwig      | Amerika Serikat | 1983        |
| 6  | Denis Villeneuve  | Kanada          | 1967        |
| 7  | Martin Scorsese   | Amerika Serikat | 1942        |
| 8  | Daus Firdaus      | Indonesia       | 1940        |

---

### 3.2 Data Genre

| id | Genre     | Keterangan                        |
| -- | --------- | --------------------------------- |
| 1  | Action    | Adegan aksi dan ketegangan        |
| 2  | Drama     | Cerita konflik kehidupan          |
| 3  | Thriller  | Misteri dan ketegangan psikologis |
| 4  | Sci-Fi    | Fiksi ilmiah dan teknologi        |
| 5  | Horror    | Cerita menyeramkan                |
| 6  | Comedy    | Unsur humor                       |
| 7  | Adventure | Petualangan dan eksplorasi        |

---

### 3.3 Data Film

| id | Judul          | Tahun | Durasi | Sutradara | Genre |
| -- | -------------- | ----- | ------ | --------- | ----- |
| 1  | Inception      | 2010  | 148    | 1         | 4     |
| 2  | Pengabdi Setan | 2017  | 107    | 2         | 5     |
| 3  | Parasite       | 2019  | 132    | 3         | 2     |
| 4  | Jurassic Park  | 1993  | 127    | 4         | 7     |
| 5  | Barbie         | 2023  | 114    | 5         | 6     |
| 6  | Dune           | 2021  | 155    | 6         | 4     |
| 7  | The Irishman   | 2019  | 209    | 7         | 2     |
| 8  | RPL            | 2026  | 100    | 1         | NULL  |

---

# 4. Implementasi JOIN

## 4.1 INNER JOIN

Menampilkan data film yang memiliki pasangan sutradara dan genre.

```sql
SELECT 
    film.judul_film,
    sutradara.nama_sutradara,
    genre.nama_genre,
    film.tahun_rilis
FROM film
INNER JOIN sutradara 
    ON film.id_sutradara = sutradara.id_sutradara
INNER JOIN genre 
    ON film.id_genre = genre.id_genre;
```

### Hasil

| Judul Film     | Sutradara         | Genre     | Tahun |
| -------------- | ----------------- | --------- | ----- |
| Inception      | Christopher Nolan | Sci-Fi    | 2010  |
| Pengabdi Setan | Joko Anwar        | Horror    | 2017  |
| Parasite       | Bong Joon-ho      | Drama     | 2019  |
| Jurassic Park  | Steven Spielberg  | Adventure | 1993  |
| Barbie         | Greta Gerwig      | Comedy    | 2023  |
| Dune           | Denis Villeneuve  | Sci-Fi    | 2021  |
| The Irishman   | Martin Scorsese   | Drama     | 2019  |

### Penjelasan

`INNER JOIN` hanya menampilkan data yang memiliki kecocokan di kedua tabel.
Film **RPL** tidak muncul karena `id_genre` bernilai `NULL`, sehingga tidak memiliki pasangan di tabel `genre`.

---

## 4.2 LEFT JOIN

Menampilkan semua sutradara, baik yang memiliki film maupun tidak.

```sql
SELECT 
    sutradara.nama_sutradara,
    film.judul_film
FROM sutradara
LEFT JOIN film 
    ON sutradara.id_sutradara = film.id_sutradara;
```

### Hasil

| Sutradara         | Judul Film     |
| ----------------- | -------------- |
| Christopher Nolan | Inception      |
| Christopher Nolan | RPL            |
| Joko Anwar        | Pengabdi Setan |
| Bong Joon-ho      | Parasite       |
| Steven Spielberg  | Jurassic Park  |
| Greta Gerwig      | Barbie         |
| Denis Villeneuve  | Dune           |
| Martin Scorsese   | The Irishman   |
| Daus Firdaus      | NULL           |

### Penjelasan

`LEFT JOIN` menampilkan seluruh data dari tabel kiri (`sutradara`).
Jika tidak memiliki pasangan di tabel `film`, maka nilai kolom dari tabel kanan akan bernilai `NULL`.

---

## 4.3 RIGHT JOIN

Menampilkan seluruh film, termasuk yang tidak memiliki genre.

```sql
SELECT 
    genre.nama_genre,
    film.judul_film
FROM genre
RIGHT JOIN film
    ON genre.id_genre = film.id_genre;
```

### Hasil

| Genre     | Judul Film     |
| --------- | -------------- |
| Sci-Fi    | Inception      |
| Horror    | Pengabdi Setan |
| Drama     | Parasite       |
| Adventure | Jurassic Park  |
| Comedy    | Barbie         |
| Sci-Fi    | Dune           |
| Drama     | The Irishman   |
| NULL      | RPL            |

### Penjelasan

`RIGHT JOIN` memastikan seluruh data dari tabel kanan (`film`) tetap ditampilkan.
Jika film tidak memiliki genre, maka kolom genre akan bernilai `NULL`, seperti pada film **RPL**.

---
