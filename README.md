# Nama Lengkap: GRAYVEN CHRIVIO WANGKE

# Program Studi: Teknik Informatika

# Tugas Kuliah: Final Semester Project - Pemrograman Web 2

# 📦 E-Inventory - Modern Single Page Application (SPA)

Sistem Manajemen Inventaris Barang bertenaga **Decoupled Architecture** yang memisahkan secara total kendali server antara Backend API dengan Frontend Interface. Aplikasi ini dirancang untuk memberikan efisiensi tinggi, pelacakan stok real-time, serta pengalaman pengguna yang responsif melalui pendekatan *Single Page Application* (SPA).

Proyek ini dibangun untuk memenuhi kriteria penilaian **Tugas Akhir Semester (UAS) mata kuliah Pemrograman Web 2**.

---

## 🚀 Fitur Unggulan Sistem

Aplikasi **E-Inventory** ini dilengkapi dengan 5 modul inti yang saling terintegrasi:
1. **📁 Manajemen Barang (CRUD Utama):** Pengelolaan penuh data barang (Tambah, Edit, Hapus) secara instan tanpa memicu *reload* halaman browser.
2. **🏷️ Klasifikasi Kategori Dinamis:** Pengelompokan jenis barang untuk akurasi data yang langsung tersinkronisasi ke dalam form input dropdown secara *real-time*.
3. **⏳ Log Audit Mutasi Stok:** Pencatatan otomatis setiap aktivitas perubahan stok (Stok Masuk, Stok Keluar, Barang Baru, dan Penghapusan) untuk transparansi audit gudang.
4. **📊 Pusat Laporan & Cetak PDF:** Penyusunan ringkasan aset kumulatif yang dilengkapi fitur cetak formal ringkas dengan *Kop Surat Logistik* menggunakan optimasi CSS `@media print`.
5. **👥 Kelola Akun Operator Staff:** Manajemen data hak akses pengguna gudang lengkap dengan pemisahan otoritas tingkatan jabatan (*Role-based Authority*).

---

## 🛠️ Stack Teknologi Bertenaga

### 🖥️ Frontend (Client-Side SPA)
* **Vue.js 3 (Global Build):** Kerangka kerja utama untuk merender komponen secara reaktif.
* **Vue Router 4:** Mengatur mekanisme perpindahan halaman/tab (*Routing*) tanpa jeda *refresh*.
* **Tailwind CSS:** Framework utilitas CSS untuk penyusunan antarmuka dashboard yang estetik, modern, dan responsif.
* **Axios Engine:** Library HTTP Client untuk menjembatani komunikasi data dan membawa token autentikasi ke server backend.

### ⚙️ Backend (Server-Side API)
* **CodeIgniter 4 Framework:** Kerangka kerja MVC PHP yang dikonfigurasi murni sebagai RESTful API guna melayani *endpoint* data.
* **Bearer Token Security:** Lapisan filter autentikasi ketat untuk memblokir akses ilegal pada *endpoint* dashboard inventaris.
* **MySQL & phpMyAdmin:** Basis data relasional tempat penyimpanan data entitas barang, kategori, log mutasi, dan user.

---

## 📁 Struktur Direktori Proyek

```text
e-inventory-project/
│
├── backend-api/             # CodeIgniter 4 RESTful API Engine
│   ├── app/
│   │   ├── Controllers/     # Controller penangan endpoint API (Barang, Auth, Kategori)
│   │   ├── Filters/         # AuthFilter.php (Pencegat/validasi Bearer Token)
│   │   └── Models/          # Model keterhubungan tabel phpMyAdmin
│   └── public/
│
└── frontend-spa/            # Vue.js 3 Single Page Application
    ├── components/          # File eksternal komponen modular
    │   ├── Home.js          # Halaman depan/landing page informatif
    │   ├── Login.js         # Panel otentikasi Bearer Token
    │   └── Dashboard.js     # Pusat kontrol manajemen data gudang
    └── index.html           # File utama gerbang masuk sistem SPA
