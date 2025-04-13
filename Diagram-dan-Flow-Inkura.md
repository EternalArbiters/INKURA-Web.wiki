---
# **Diagram dan Flow Inkura**
---

## **A. Diagram Arsitektur & Sistem**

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

### **Platform Architecture Diagram**

### **Modular System Diagram**

### **Infrastructure Deployment Diagram**

### **Database Schema Diagram (Simplified)**

---

## **B. Flow Pengguna (User Flow)**

### **User Journey - Pembaca**

### **User Journey - Kreator**

### **User Journey - Translator**

### **Admin Flow**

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