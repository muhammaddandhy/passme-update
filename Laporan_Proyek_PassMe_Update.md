# Nama kelompok: 1. Imam Nor Muhammad K.   (221240001242)
#                2. Muhammad Dandhy Nur R. (221240001344)

# 📖 Laporan Proyek & Desain Aplikasi : PassMe

Selamat datang di dokumentasi lengkap untuk proyek **PassMe**, aplikasi manajemen kata sandi yang berfokus pada privasi, keamanan, dan kesederhanaan. Dokumen ini berfungsi sebagai sumber kebenaran tunggal untuk seluruh siklus pengembangan, dari ide hingga implementasi teknis.  

**Versi ini mencakup fitur MVP inti serta fitur lanjutan untuk pengembangan di masa depan.**

---

## 1. Product Requirements Document (PRD)

> **Tujuan:** Dokumen ini menjelaskan **APA** yang akan kita bangun dan **MENGAPA**, dari perspektif produk dan pengguna.

### 1.1 Visi & Prinsip Utama

**Visi:**  
Menjadi aplikasi manajemen kata sandi pilihan utama bagi pengguna yang memprioritaskan **privasi, kesederhanaan, dan kontrol penuh** atas data mereka. PassMe adalah brankas digital yang 100% offline, memastikan data sensitif pengguna tidak pernah meninggalkan perangkat mereka.

**Prinsip Utama:**
1. 🔐 **Keamanan di Atas Segalanya:** Menggunakan praktik kriptografi standar industri. Tidak ada kompromi.
2. 🌐 **100% Offline:** Data pengguna tidak pernah meninggalkan perangkat. Ini adalah jaminan privasi utama.
3. ✨ **Kesederhanaan Ekstrem:** Antarmuka yang bersih dan intuitif. Fokus pada fungsi inti tanpa gangguan.
4. 💎 **Kebebasan & Nilai Tambah:** Pengguna bebas menikmati versi gratis sepenuhnya, dan dapat meng-upgrade ke versi premium untuk kapasitas serta fitur yang lebih luas.

### 1.2 Fitur Inti (MVP)

| ID | User Story | Kriteria Penerimaan (Acceptance Criteria) |
| :--- | :--- | :--- |
| **US-01** | **Setup Master Key:** Sebagai pengguna baru, saya ingin membuat satu Master Key yang kuat untuk mengamankan seluruh brankas saya. | - Alur sekali jalan saat aplikasi pertama kali dibuka.<br>- Memerlukan input konfirmasi untuk memastikan akurasi.<br>- Menampilkan peringatan bahwa Master Key **tidak dapat dipulihkan**. |
| **US-02** | **Otentikasi Master Key:** Sebagai pengguna, saya harus memasukkan Master Key setiap kali membuka aplikasi dari keadaan tertutup. | - Menampilkan layar login saat aplikasi dibuka.<br>- Memberikan akses ke brankas jika Master Key benar.<br>- Menampilkan pesan error jika Master Key salah. |
| **US-03** | **Manajemen Kredensial (CRUD):** Saya ingin dapat menambah, melihat, mengedit, dan menghapus kredensial akun. | - Fungsionalitas penuh CRUD.<br>- Daftar akun menampilkan Nama Layanan & Username.<br>- Menampilkan dialog konfirmasi sebelum menghapus akun. |
| **US-04** | **Visibilitas Password:** Saat mengelola akun, saya ingin bisa menampilkan/menyembunyikan password yang saya ketik. | - Terdapat ikon (misal: mata) di sebelah field password.<br>- Ikon ini beralih antara teks biasa dan teks tersembunyi (`******`). |
| **US-05** | **Batasan Versi Gratis:** Sebagai pengguna gratis, saya hanya dapat menyimpan hingga 20 password untuk menjaga batas penyimpanan dasar. | - Sistem menolak penambahan baru jika jumlah mencapai 20.<br> - Menampilkan notifikasi atau prompt untuk upgrade ke versi premium. |

### 1.3 Fitur Lanjutan (Post-MVP)

| ID | User Story |
| :--- | :--- |
| **US-06** | **Login Biometrik:** Setelah login dengan Master Key, saya ingin menggunakan sidik jari/wajah untuk membuka aplikasi dengan cepat. |
| **US-07** | **Password Generator:** Saat membuat akun baru, saya ingin dapat membuat kata sandi yang kuat dan acak. |
| **US-08** | **Kategori & Pencarian:** Saya ingin mengelompokkan kredensial ke dalam kategori dan mencarinya dengan mudah. |
| **US-09** | **Backup & Restore Aman:** Saya ingin dapat mengekspor brankas ke dalam file terenkripsi dan mengimpornya kembali. |
| **US-10** | **Backup & Restore Aman:** Saya ingin dapat mengekspor brankas ke dalam file terenkripsi dan mengimpornya kembali. |
| **US-11** | **Fitur Premium (Monetisasi):** Sebagai pengguna, saya ingin memiliki opsi untuk meningkatkan ke versi Premium agar dapat menyimpan lebih banyak password dan mengakses fitur eksklusif. |

### 1.3 Detail Fitur Premium

| Aspek                       | Deskripsi                                                                                                                                                                                                                |
| :-------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tujuan Bisnis**           | Menyediakan sumber pendapatan berkelanjutan bagi pengembang melalui model monetisasi berbasis **premium upgrade**.                                                                                                       |
| **Fungsi Utama**            | - Menghapus batas penyimpanan password (tak terbatas).<br>- Mendukung pengembangan dan pemeliharaan aplikasi.<br>- Memberikan akses ke fitur eksklusif seperti kategori lanjutan, tema tambahan, dan backup terenkripsi. |
| **Model Monetisasi**        | - **Langganan bulanan/tahunan** atau **pembelian sekali bayar (one-time purchase)**.<br>- Pembayaran melalui Google Play Billing / App Store.                                                                            |
| **Pembatasan Versi Gratis** | - Maksimum 20 password tersimpan.<br>- Ketika mencapai batas, aplikasi menampilkan pesan: *“Batas penyimpanan tercapai. Upgrade ke Premium untuk kapasitas tak terbatas.”*                                               |
| **Integrasi Teknis**        | - Menggunakan package Flutter `in_app_purchase`.<br>- Status premium disimpan secara aman di `flutter_secure_storage`.<br>- Validasi status dilakukan di setiap startup aplikasi.                                        |
| **Kriteria Penerimaan**     | - Pengguna dapat membeli dan mengaktifkan Premium dengan sukses.<br>- Status Premium tersimpan dan dapat diverifikasi.<br>- UI menampilkan indikator status premium aktif.                                               |


---

## 2. Skema Database & Entity-Relationship Diagram (ERD)

> **Tujuan:** Mendefinisikan struktur penyimpanan data yang aman dan skalabel.

### 2.1 Penyimpanan Kunci Utama

Disimpan di **Penyimpanan Aman Lokal** (`flutter_secure_storage`), terpisah dari database utama.

| Key | Deskripsi |
| :--- | :--- |
| `master_key_hash` | Hash dari Master Key yang dihasilkan oleh **PBKDF2**. |
| `master_key_salt` | Salt acak yang digunakan saat proses hashing. |

### 2.2 Database Utama

Dikelola menggunakan **Drift (SQLite)**. Desain ini sudah mencakup fitur kategori untuk masa depan.

#### ERD (Mermaid)

```mermaid
erDiagram
    account_credentials ||--|{ account_category_links : "dapat memiliki"}
    categories ||--|{ account_category_links : "dapat berisi"}

    account_credentials {
        INTEGER id PK
        TEXT service_name
        TEXT username
        TEXT encrypted_password
        TEXT notes
        DATETIME created_at
        DATETIME updated_at
    }

    categories {
        INTEGER id PK
        TEXT name UK
        TEXT color
    }

    account_category_links {
        INTEGER account_id FK
        INTEGER category_id FK
    }
```

#### Data Dictionary

| Tabel | Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- | :--- |
| **account_credentials** | id | INTEGER | Primary Key |
|  | service_name | TEXT | Nama layanan (misal: "Google") |
|  | username | TEXT | Username atau email |
|  | encrypted_password | TEXT | Password yang sudah dienkripsi AES-256 |
|  | notes | TEXT | Catatan tambahan (opsional) |
|  | created_at | DATETIME | Timestamp pembuatan |
|  | updated_at | DATETIME | Timestamp update terakhir |
| **categories** | id | INTEGER | Primary Key |
|  | name | TEXT | Unique. Nama kategori (misal: "Pekerjaan") |
|  | color | TEXT | Kode warna hex (opsional) |
| **account_category_links** | account_id | INTEGER | Foreign Key ke `account_credentials.id` |
|  | category_id | INTEGER | Foreign Key ke `categories.id` |

---

## 3. Software Requirements Specification (SRS)

> **Tujuan:** Merinci persyaratan teknis aplikasi secara formal dan tidak ambigu.

### 3.1 Persyaratan Keamanan (SR)

| ID | Persyaratan |
| :--- | :--- |
| **SR-01** | Hashing Kuat: Master Key harus di-hash menggunakan PBKDF2 dengan Salt acak minimal 16 byte dan iterasi > 100,000. |
| **SR-02** | Enkripsi Data: Semua kata sandi di database harus dienkripsi menggunakan AES-256 dengan mode GCM. |
| **SR-03** | Manajemen Kunci Aman: Kunci AES diturunkan dari Master Key dan hanya ada di memori selama sesi aktif. |
| **SR-04** | Penyimpanan Biometrik: Jika diaktifkan, kunci enkripsi disimpan di Android Keystore/iOS Keychain. |
| **SR-05** | Offline Total: Aplikasi tidak boleh meminta izin akses jaringan. |
| **SR-06** | Pembersihan Clipboard: Teks yang disalin harus dihapus otomatis setelah 30 detik. |
| **SR-07** | Perlindungan Screenshot: Aplikasi harus mencegah pengambilan screenshot di halaman sensitif. |

### 3.2 Persyaratan Fungsional (FR)

- **FR-Auth:** Alur untuk membuat Master Key & login.  
- **FR-CRUD:** Fungsionalitas penuh CRUD untuk kredensial.  
- **FR-Visibility:** Kontrol untuk menampilkan/menyembunyikan password.  
- **FR-Generator:** Antarmuka untuk menghasilkan kata sandi acak.  
- **FR-Categorization:** Dukungan kategori akun.  

### 3.3 Persyaratan Non-Fungsional (NFR)

- **Kinerja:** Proses login < 500ms. UI responsif (60 FPS).  
- **Keandalan:** Crash-free > 99.8%.  
- **Kompatibilitas:** Android (API 23+) & iOS (12.0+).  

---

## 4. Software Design Document (SDD)

> **Tujuan:** Menjelaskan **BAGAIMANA** membangun aplikasi dari sisi teknis, arsitektur, dan implementasi.

### 4.1 Tinjauan Arsitektur (Clean Architecture)

```mermaid
graph TD
    subgraph "📱 Presentation Layer"
        UI[UI - Flutter Widgets] --> State[State - Riverpod Notifiers]
    end

    subgraph "🧠 Domain Layer"
        UseCases[Use Cases] --> RepoInterfaces[Repository Interfaces]
    end

    subgraph "💾 Data Layer"
        RepoImpl[Repository Impls] --> DataSources[Data Sources]
    end

    %% Dependencies
    State --> UseCases
    RepoImpl -- implements --> RepoInterfaces
    UseCases -- depends on --> RepoInterfaces
    DataSources --> Infra[⚙️ Infrastructure <br> (Drift, Secure Storage)]
```

### 4.2 Tumpukan Teknologi

- **Framework:** Flutter  
- **State Management:** Riverpod (dengan `riverpod_generator`)  
- **Navigasi:** Go_Router  
- **Model Data:** Freezed  
- **Database:** Drift (SQLite)  
- **Penyimpanan Aman:** flutter_secure_storage  
- **Kriptografi:** pinenacl / pointycastle  

### 4.3 Desain Kriptografi & Alur Kunci

1. **Pembuatan Master Key:**  
   Master Key (input) → PBKDF2 → Hashed Key & Salt → Disimpan di Secure Storage.  
2. **Login:**  
   Master Key (input) + Salt → PBKDF2 → Verifikasi dengan Hashed Key.  
3. **Sesi Aktif:**  
   Master Key → PBKDF2 (salt berbeda) → Kunci AES (hanya di memori).  
4. **Operasi Data:**  
   Kunci AES → Enkripsi/dekripsi data di database Drift.  

### 4.4 Struktur Proyek

```
lib/
├── features/
│   ├── auth/         # Login, Setup, Biometrik
│   ├── accounts/     # CRUD Akun
│   └── settings/     # Pengaturan aplikasi
└── core/
    ├── config/       # Router, Theme
    ├── security/     # Implementasi CryptoService
    ├── database/     # Konfigurasi Drift
    └── common/       # Widget & Utilitas umum
```

---

## 5. Roadmap & Timeline Sprint

> **Tujuan:** Menyusun rencana kerja yang terstruktur dan dapat ditindaklanjuti.

### 5.1 Sprint 1 (2 Minggu): Fondasi & MVP Inti

| Hari | Fokus Utama | Detail Tugas | Status |
| :--- | :--- | :--- | :--- |
| 1-2 | Setup & Keamanan | [ ] Setup proyek & arsitektur.<br>[ ] Implementasi CryptoService. | [ ] |
| 3-4 | Backend & UI Auth | [ ] Implementasi alur Setup & Login Master Key.<br>[ ] Konfigurasi Go_Router. | [ ] |
| 5-7 | Backend & UI Akun | [ ] Setup Drift (tabel akun).<br>[ ] Implementasi AccountRepository.<br>[ ] Buat UI CRUD akun. | [ ] |
| 8-10 | Integrasi & Pengujian | [ ] Hubungkan semua komponen.<br>[ ] Pengujian end-to-end.<br>[ ] Perbaikan bug. | [ ] |

### 5.2 Sprint 2 (2 Minggu): Fitur Lanjutan

| Pekan | Fokus Utama | Detail Tugas |
| :--- | :--- | :--- |
| 1 | Biometrik & Kategori | [ ] Implementasi login biometrik.<br>[ ] Migrasi database & backend kategori. |
| 2 | Generator & Polishing | [ ] Password Generator.<br>[ ] Fitur salin ke clipboard & pencarian.<br>[ ] Pengujian komprehensif. |
