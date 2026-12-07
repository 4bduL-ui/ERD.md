# ERD Database Perpustakaan Kampus

Basis data `perpustakaan_db` mengelola data buku, anggota, petugas, serta transaksi peminjaman.

## Daftar Tabel

### 1. `kategori`
Menyimpan pengelompokan buku berdasarkan bidang.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_kategori | INT UNSIGNED | PK, auto increment | Identitas kategori |
| nama_kategori | VARCHAR(100) | UNIQUE | Nama kategori |

### 2. `buku`
Menyimpan data master koleksi buku.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_buku | INT UNSIGNED | PK, auto increment | Identitas buku |
| judul | VARCHAR(200) | | Judul buku |
| isbn | VARCHAR(20) | UNIQUE | Nomor ISBN |
| penulis | VARCHAR(150) | | Nama penulis |
| penerbit | VARCHAR(150) | | Nama penerbit |
| tahun_terbit | SMALLINT UNSIGNED | | Tahun terbit |
| stok_total | INT UNSIGNED | | Total stok |
| stok_tersedia | INT UNSIGNED | | Stok yang tersedia |

### 3. `anggota`
Menyimpan data anggota perpustakaan (mahasiswa).

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_anggota | INT UNSIGNED | PK, auto increment | Identitas anggota |
| nim | VARCHAR(20) | UNIQUE | Nomor induk mahasiswa |
| nama | VARCHAR(150) | | Nama lengkap |
| email | VARCHAR(150) | UNIQUE | Surel anggota |
| no_hp | VARCHAR(20) | | Nomor telepon |
| alamat | VARCHAR(255) | | Alamat |
| tanggal_daftar | DATE | | Tanggal mendaftar |
| status | ENUM('aktif','nonaktif') | | Status keanggotaan |

### 4. `petugas`
Menyimpan data staf perpustakaan.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_petugas | INT UNSIGNED | PK, auto increment | Identitas petugas |
| nip | VARCHAR(30) | UNIQUE | Nomor induk pegawai |
| nama | VARCHAR(150) | | Nama lengkap |
| email | VARCHAR(150) | UNIQUE | Surel petugas |
| jabatan | VARCHAR(100) | | Jabatan |

### 5. `peminjaman`
Menyimpan transaksi peminjaman.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_peminjaman | INT UNSIGNED | PK, auto increment | Identitas transaksi |
| id_anggota | INT UNSIGNED | FK -> anggota.id_anggota | Anggota peminjam |
| id_petugas | INT UNSIGNED | FK -> petugas.id_petugas | Petugas pelayan |
| tanggal_pinjam | DATE | | Tanggal pinjam |
| tanggal_jatuh_tempo | DATE | | Batas pengembalian |
| tanggal_kembali | DATE | | Tanggal dikembalikan (nullable) |
| status | ENUM('dipinjam','dikembalikan','terlambat') | | Status transaksi |

### 6. `detail_peminjaman`
Tabel penghubung many-to-many antara `peminjaman` dan `buku`.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_detail | INT UNSIGNED | PK, auto increment | Identitas detail |
| id_peminjaman | INT UNSIGNED | FK -> peminjaman.id_peminjaman | Transaksi terkait |
| id_buku | INT UNSIGNED | FK -> buku.id_buku | Buku yang dipinjam |
| jumlah | INT UNSIGNED | | Jumlah eksemplar |

Unique gabungan: (`id_peminjaman`, `id_buku`).

### 7. `buku_kategori`
Tabel penghubung many-to-many antara `buku` dan `kategori`.

| Kolom | Tipe | Kunci | Keterangan |
|---|---|---|---|
| id_buku_kategori | INT UNSIGNED | PK, auto increment | Identitas relasi |
| id_buku | INT UNSIGNED | FK -> buku.id_buku | Buku terkait |
| id_kategori | INT UNSIGNED | FK -> kategori.id_kategori | Kategori terkait |

Unique gabungan: (`id_buku`, `id_kategori`).

## Relasi Antar Tabel

- `anggota` (1) ke `peminjaman` (N): satu anggota dapat melakukan banyak peminjaman.
- `petugas` (1) ke `peminjaman` (N): satu petugas dapat melayani banyak peminjaman.
- `peminjaman` (1) ke `detail_peminjaman` (N): satu transaksi dapat berisi banyak buku.
- `buku` (1) ke `detail_peminjaman` (N): satu buku dapat muncul di banyak transaksi.
- `buku` (1) ke `buku_kategori` (N) dan `kategori` (1) ke `buku_kategori` (N): relasi many-to-many buku dan kategori.

## Diagram Mermaid

```mermaid
erDiagram
  kategori {
    int id_kategori PK
    varchar nama_kategori
  }
  buku {
    int id_buku PK
    varchar judul
    varchar isbn
    varchar penulis
    varchar penerbit
    smallint tahun_terbit
    int stok_total
    int stok_tersedia
  }
  anggota {
    int id_anggota PK
    varchar nim
    varchar nama
    varchar email
    varchar no_hp
    varchar alamat
    date tanggal_daftar
    enum status
  }
  petugas {
    int id_petugas PK
    varchar nip
    varchar nama
    varchar email
    varchar jabatan
  }
  peminjaman {
    int id_peminjaman PK
    int id_anggota FK
    int id_petugas FK
    date tanggal_pinjam
    date tanggal_jatuh_tempo
    date tanggal_kembali
    enum status
  }
  detail_peminjaman {
    int id_detail PK
    int id_peminjaman FK
    int id_buku FK
    int jumlah
  }
  buku_kategori {
    int id_buku_kategori PK
    int id_buku FK
    int id_kategori FK
  }

  anggota ||--o{ peminjaman : "melakukan"
  petugas ||--o{ peminjaman : "melayani"
  peminjaman ||--o{ detail_peminjaman : "berisi"
  buku ||--o{ detail_peminjaman : "dipinjam dalam"
  buku ||--o{ buku_kategori : "memiliki"
  kategori ||--o{ buku_kategori : "mengelompokkan"
```
