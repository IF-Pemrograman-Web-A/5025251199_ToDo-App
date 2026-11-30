# Toolis — Todo App [E07: The Surface Realm]

## Identitas
- **Nama:** Muhammad Aqsan
- **NRP:** 5025251199
- **Kelas:** Pemrograman Web A

**Live Deployment:** [https://toolis-web.infy.click](https://toolis-web.infy.click)

## Deskripsi
TOOLIS adalah aplikasi web manajemen tugas (*To-Do List*) berbasis PHP, MySQL, dan Progressive Web App (PWA) yang mendukung pengelolaan daftar tugas personal maupun bersama (*shared*), mode gelap (*dark mode*), serta lampiran gambar melalui unggahan file atau kamera perangkat.

---

## Fitur Utama

- **Manajemen Tugas (CRUD):** Tambah, lihat detail, ubah status (*On Progress* / *Done*), edit, dan hapus tugas secara *real-time* melalui REST API (`api/todos.php`).
- **Kategori Tugas:** Pemisahan tampilan antara daftar tugas **Personal** dan **Shared**.
- **Lampiran Gambar & Kamera:** Mendukung unggahan gambar dari penyimpanan perangkat maupun pengambilan foto langsung melalui kamera browser (membutuhkan koneksi HTTPS) — *telah diperbarui sehingga path gambar tersimpan dengan benar ke database.*
- **Dark Mode:** Pengaturan tema terang dan gelap yang tersimpan pada preferensi pengguna.
- **Dukungan PWA & Offline Fallback:** Dilengkapi dengan `manifest.json`, ikon aplikasi (`icon-192.png`, `icon-512.png`), Service Worker (`sw.js`), serta halaman `offline.html` saat koneksi terputus.
- **Keamanan Konfigurasi:** Kredensial database dipisahkan menggunakan file `.env` (diabaikan oleh Git melalui `.gitignore`) dan disediakan template `.env.example`.

---

## Catatan Deployment & Konfigurasi
- **Hosting & SSL:** Di-deploy menggunakan InfinityFree pada domain [https://toolis-web.infy.click](https://toolis-web.infy.click) dengan sertifikat HTTPS aktif untuk mendukung fitur kamera dan PWA.
- **Keamanan Kredensial:** Konfigurasi database dipisahkan ke file `.env` (diabaikan melalui `.gitignore`) menggunakan format dari `.env.example`.
- **Database:** Menggunakan MySQL dengan skema tabel dari `todo_db.sql`.

---

## Struktur Proyek

```
├── api/
│   └── todos.php          # Endpoint REST API untuk operasi CRUD tugas
├── readme image/          # Aset dokumentasi untuk README
├── uploads/               # Direktori penyimpanan lampiran gambar tugas
├── .env                   # Konfigurasi environment lokal (tidak di-push ke GitHub)
├── .env.example           # Template konfigurasi environment variables
├── .gitignore             # Daftar file/folder yang dikecualikan dari Git
├── action.php             # Handler aksi form dan unggahan gambar
├── config.php             # Koneksi database MySQL membaca file .env
├── content.php            # Komponen tampilan daftar dan detail tugas
├── data.sql               # Skema/data awal database
├── footer.php             # Bagian footer halaman
├── header.php             # Bagian header halaman dan meta PWA
├── icon-192.png           # Ikon aplikasi PWA (192x192)
├── icon-512.png           # Ikon aplikasi PWA (512x512)
├── index.php              # Halaman utama aplikasi
├── manifest.json          # Konfigurasi Progressive Web App (PWA)
├── menu-bar.php           # Navigasi menu Personal & Shared
├── offline.html           # Halaman fallback saat offline
├── README.md              # Dokumentasi proyek
├── script.js              # Logika interaktif frontend, kamera, & dark mode
├── shared.php             # Tampilan halaman daftar tugas bersama
├── style.css              # Styling antarmuka aplikasi
├── sw.js                  # Service Worker untuk caching dan offline mode
├── test.http              # File pengujian endpoint REST API
└── todo_db.sql            # File dump database MySQL untuk deployment
```

## Bukti Deployment

1. **Tampilan Website Live (`https://toolis-web.infy.click`) — Halaman Personal Task List (Light Mode) dengan HTTPS Aktif:**
   <br>
   <img width="959" height="506" alt="Screenshot 2026-11-30 003522" src="https://github.com/user-attachments/assets/d1400015-3e79-4994-8583-6fe30c0b9324" />

2. **Tampilan Halaman Shared Task List (Dark Mode), Lampiran Gambar, & Dukungan Install PWA:**
   <br>
   <img width="959" height="506" alt="Screenshot 2026-11-30 003646" src="https://github.com/user-attachments/assets/78c63e1c-eea1-4d06-b19d-8247d6aa9b81" />

3. **Pengujian Keamanan Akses File `.env` (`https://toolis-web.infy.click/.env` Diblokir Server):**
   <br>
   <img width="959" height="514" alt="Screenshot 2026-11-30 084309" src="https://github.com/user-attachments/assets/e348790f-d614-4f49-ba03-088cd8fb0f8b" />
