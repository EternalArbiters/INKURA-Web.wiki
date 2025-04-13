---
# **Diagram dan Flow Inkura**
---

## **A. Diagram Arsitektur & Sistem**

### **Platform Architecture Diagram**

```mermaid
graph TD
    subgraph Pengguna
        A1[Web Browser]
        A2[Mobile App -Soon-]
    end

    subgraph Frontend
        B1[Next.js Frontend -SSR/CSR-]
        B2[Static Assets -Image, CSS, JS-]
    end

    subgraph Backend
        C1[Node.js API Server]
        C2[Authentication Service]
        C3[Content Management Service]
        C4[Payment Service]
        C5[Analytics - Recommendation Engine]
    end

    subgraph Infrastructure
        D1[CDN -Cloudflare/Vercel Edge-]
        D2[Object Storage -S3-compatible-]
        D3[Database -PostgreSQL/MongoDB-]
        D4[Cache -Redis-]
        D5[Queue -e.g. RabbitMQ-]
    end

    subgraph Eksternal Services
        E1[Payment Gateway -Midtrans/Xendit-]
        E2[Email - Notifikasi -e.g. SMTP/Firebase-]
        E3[OAuth Provider -Google, Discord-]
        E4[Licensing Partner - Publisher]
    end

    %% Arah panah komunikasi
    A1 --> D1
    A2 --> D1
    D1 --> B1
    B1 --> C1
    B2 --> D1

    C1 --> C2
    C1 --> C3
    C1 --> C4
    C1 --> C5

    C1 --> D3
    C1 --> D4
    C1 --> D5
    C1 --> D2

    C4 --> E1
    C2 --> E3
    C1 --> E2
    C3 --> E4

```

### **Modular System Diagram**

```mermaid
graph TD
    A[Karya Module]
    B[User Module]
    C[Monetisasi Module]
    D[Komunitas Module]
    E[Lisensi Module]
    F[Translator Module]

    subgraph Karya Module
        A1[Komik - Webtoon]
        A2[Light Novel - Cerita Berseri]
        A3[Ilustrasi - One Shot]
        A4[Zine - Kompilasi]
        A5[Karya Terjemahan Resmi]
    end

    subgraph User Module
        B1[Registrasi - Login]
        B2[Profil Pengguna]
        B3[Riwayat Bacaan - Bookmark]
        B4[Notifikasi - Pengaturan]
    end

    subgraph Monetisasi Module
        C1[Premium Chapter - Gembok]
        C2[Donasi - Tip]
        C3[Langganan Kreator]
        C4[Penjualan Zine - Merch]
        C5[Iklan Internal]
    end

    subgraph Komunitas Module
        D1[Komentar Per Chapter]
        D2[Forum - Diskusi]
        D3[Event - Kontes]
        D4[Sistem Ranking - Eksposure]
    end

    subgraph Lisensi Module
        E1[Pengajuan Lisensi]
        E2[Manajemen Lisensi IP]
        E3[Monitoring Legalitas]
    end

    subgraph Translator Module
        F1[Pendaftaran Translator]
        F2[Penugasan Proyek Terjemahan]
        F3[Donasi Translator]
        F4[Pengajuan Proyek Baru]
    end

    %% Relasi antar modul utama
    A --> C
    A --> D
    A --> F
    A --> E

    B --> A
    B --> C
    B --> D

    C --> B
    D --> B
    F --> E
```

### **Infrastructure Deployment Diagram**

```mermaid
graph TD
    A[Dev - Local Development]
    B[GitHub Repository]
    C[CI Server - GitHub Actions]
    D[Build Artifacts - Static - Server Code]
    E[Deployment - Vercel - Docker - Server]
    F[Monitoring - Logging - Error Tracking]
    G[Production Environment - Live App]
    H[Backup - Snapshot - Disaster Recovery]

    %% Proses Deployment
    A --> B
    B --> C
    C --> D
    D --> E
    E --> G
    G --> F
    G --> H

    %% Tambahan otomatisasi
    C --> F
    C --> H

```

### **Database Schema Diagram (Simplified)**

```mermaid
graph TD
    A[Dev - Local Development]
    B[GitHub Repository]
    C[CI Server - GitHub Actions]
    D[Build Artifacts - Static - Server Code]
    E[Deployment - Vercel - Docker - Server]
    F[Monitoring - Logging - Error Tracking]
    G[Production Environment - Live App]
    H[Backup - Snapshot - Disaster Recovery]

    %% Proses Deployment
    A --> B
    B --> C
    C --> D
    D --> E
    E --> G
    G --> F
    G --> H

    %% Tambahan otomatisasi
    C --> F
    C --> H

```

---

## **B. Flow Pengguna (User Flow)**

### **User Journey - Pembaca**

```mermaid
flowchart TD
    A[Daftar - Masuk sebagai Pembaca] --> B[Cari Karya - Gunakan Filter dan Rekomendasi]
    B --> C[Baca Karya - Komik, Novel, Zine]
    C --> D[Interaksi - Like, Bookmark, Komentar]
    D --> E{Karya Premium?}
    E -- Ya --> F[Beli Kunci dengan Koin / Nonton Iklan]
    E -- Tidak --> G[Lanjut Baca Gratis]
    F --> H[Donasi ke Kreator / Translator]
    G --> H[Donasi ke Kreator / Translator]
    H --> I[Gabung Komunitas - Forum, Event, Fanart]

```

### **User Journey - Kreator**

```mermaid
flowchart TD
    A[Masuk sebagai Kreator] --> B[Upload Karya Baru]
    B --> C[Atur Metadata - Judul, Genre, Tag]
    C --> D[Atur Gembok - Gratis atau Premium]
    D --> E[Publikasi Chapter]
    E --> F[Monetisasi - Premium, Donasi, Langganan]
    F --> G[Lihat Statistik - Views, Like, Donasi, Pendapatan]
    G --> H[Interaksi dengan Pembaca - Komentar, Forum]
    H --> I[Ikut Event / Kolaborasi Komunitas]
```

### **User Journey - Translator**

```mermaid
flowchart TD
    A[Daftar Sebagai Translator] --> B[Verifikasi & Seleksi Awal]
    B --> C[Lihat Daftar Proyek Tersedia]
    C --> D[Pilih Proyek Terjemahan yang Diinginkan]
    D --> E[Akses Materi Asli (HD Scan, Naskah)]
    E --> F[Terjemahkan via Tools / Offline]
    F --> G[Upload Hasil Terjemahan]
    G --> H[Proses Revisi & QC (Jika Ada)]
    H --> I[Chapter Terbit]
    I --> J[Terima Donasi dari Pembaca]
    J --> K[Statistik Views & Donasi]

```

### **Admin Flow**

```mermaid
flowchart TD
    A[Login Admin Panel] --> B[Verifikasi User Baru (Kreator / Translator)]
    B --> C[Review & Approve Karya Baru]
    C --> D[Moderasi Komentar / Laporan]
    D --> E[Kelola Lisensi Proyek (Minta / Validasi / Atur Kontrak)]
    E --> F[Atur Gembok Harga untuk Karya Lisensi]
    F --> G[Manajemen Event & Kontes Komunitas]
    G --> H[Analisis Statistik Platform]
    H --> I[Update Status Proyek (Aktif / Pending / Selesai)]
```

---

## **C. Alur Konten & Lisensi**

### **Content Publishing Flow**

### **Licensed Content Flow**

### **Content Moderation Flow**

---

## **D. Monetisasi & Donasi**

### **Revenue Flow Diagram**

### **Donasi & Tip Flow**

### **Gembok (Premium Unlock) Flow**

### **Revenue Split Diagram**

---

## **E. Fitur Khusus & Tambahan**

### **Rekomendasi Konten Flow**

### **Event / Kontes Flow**

### **Forum & Komunitas Flow**

### **Anime/Drama Streaming Flow**

---