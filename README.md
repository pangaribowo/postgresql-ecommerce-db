# PostgreSQL E-commerce Database — Work in Progress 🚀

🇬🇧 A relational database foundation built incrementally towards a full e-commerce schema.
🇮🇩 *Fondasi database relasional yang dibangun bertahap menuju skema e-commerce penuh.*

## 📌 Status
- [x] Level 1: User & Task Management (users, todos)
- [ ] Level 2: E-commerce Core (users, products, orders, order_items)
- [ ] Level 3: Business Queries (revenue, top products, user analytics)

## 🛠 Applied Concepts | Konsep yang Diterapkan

**English:**
- `SERIAL` & `PRIMARY KEY`
- `FOREIGN KEY` with `ON DELETE CASCADE`
- One-to-many relationship
- Inter-table `JOIN`s
- `UPDATE` & filtering with `WHERE`

**Bahasa Indonesia:**
- `SERIAL` & `PRIMARY KEY`
- `FOREIGN KEY` dengan `ON DELETE CASCADE`
- Relasi *One-to-many*
- `JOIN` antar tabel
- `UPDATE` & *filtering* dengan `WHERE`

## 🧠 Engineering Insights (Level 1)

**English:**
- **Sequence vs Table:** Realized that `SERIAL` uses a separate internal *Sequence* (`users_id_seq`). The sequence does not reset to 1 even if all data inside the table is deleted, ensuring true uniqueness over time.
- **Data Integrity:** Utilized `ON DELETE CASCADE` to delegate the cleanup of child data (todos) directly to the database engine, ensuring no orphaned records exist without relying on application-level logic.
- **Relationship Debugging:** Applied `LEFT JOIN` combined with `WHERE ... IS NULL` as a reliable technique to audit data and identify "orphan" records or relational anomalies.

**Bahasa Indonesia:**
- **Sequence vs Table:** Menyadari bahwa `SERIAL` menggunakan *Sequence* internal yang terpisah (`users_id_seq`). *Sequence* ini tidak akan ter-reset ke angka 1 meskipun semua data di tabel dihapus, menjaga keunikan data secara permanen.
- **Data Integrity:** Menggunakan `ON DELETE CASCADE` untuk mendelegasikan pembersihan data *child* (todos) langsung ke *database engine*. Ini menjamin tidak ada data yatim tanpa harus menulis logika tambahan di level aplikasi.
- **Debugging Relasi:** Memanfaatkan `LEFT JOIN` yang dikombinasikan dengan `WHERE ... IS NULL` sebagai teknik yang solid untuk mengaudit data dan mengidentifikasi data "yatim" atau anomali relasi.

## 💻 Tech Stack
- PostgreSQL 15
- Docker (via Supavisor stack)

## 🚀 How to Use | Cara Pakai

🇬🇧 Import `mini_system.sql` to your local PostgreSQL:
🇮🇩 *Import `mini_system.sql` ke PostgreSQL lokal Anda:*

```bash
psql -U your_user -d your_db -f mini_system.sql