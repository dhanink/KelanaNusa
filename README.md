# 🗺️ Kelana Nusa

**Kelana Nusa** adalah atlas destinasi dan perencana rute wisata Indonesia berbasis web. Proyek ini dirancang untuk membantu para traveler menemukan destinasi menarik (termasuk *hidden gems*), melihat persebarannya di peta, dan menyusun rencana perjalanan (Trip Planner) dengan mudah.

🔗 **Live Demo:** [https://dhanink.github.io/KelanaNusa/](https://dhanink.github.io/KelanaNusa/)

## ✨ Fitur Saat Ini
- **Peta Interaktif:** Eksplorasi destinasi langsung dari peta Indonesia.
- **Hidden Gems:** Temukan tempat-tempat wisata yang belum banyak diketahui orang.
- **Rute Siap Pakai:** Rekomendasi itinerary (contoh: Candi Jogja-Jateng, Bali Klasik).
- **Trip Planner (Lokal):** Simpan destinasi favorit dan susun rencana perjalanan (data tersimpan di `localStorage`).
- **UI/UX Modern:** Desain bertema "Atlas Sheet" dengan dukungan Mode Gelap dan tampilan responsif.

## 🛠️ Tech Stack (Saat Ini)
- **Frontend:** Vanilla HTML5, CSS3, Vanilla JavaScript (ES6).
- **Arsitektur:** Single-file application (SPA ringan tanpa framework).
- **Deployment:** GitHub Pages.

---

## 🚀 Roadmap Pengembangan (Jangka Panjang)

Proyek ini akan terus dikembangkan. Berikut adalah rencana jangka panjang untuk migrasi ke arsitektur yang lebih *scalable*:

### Fase 1: Optimalisasi Arsitektur Statis (Selesai/Sedang Berjalan)
- [x] Desain UI/UX & implementasi peta interaktif.
- [x] Implementasi Open Graph (OG) Image & Meta SEO untuk preview sosial media.
- [ ] Memisahkan data destinasi dari `index.html` ke file `destinations.json` agar lebih mudah di-*maintain*.
- [ ] Menambahkan dukungan PWA (Progressive Web App) agar bisa di-*install* di HP dan diakses *offline*.

### Fase 2: Migrasi ke Laravel (Next Big Thing) 🚀
Rencana utama adalah melakukan *rewrite* (migrasi) *backend* dan *frontend* menggunakan **Laravel**.
- [ ] **Database & Eloquent ORM:** Memindahkan data destinasi statis ke database (MySQL/PostgreSQL) untuk performa dan skalabilitas yang lebih baik.
- [ ] **Blade Templating:** Memisahkan komponen UI (Navbar, Card, Footer) agar kode lebih bersih dan *reusable*.
- [ ] **Vite & Asset Bundling:** Mengelola CSS dan JavaScript dengan Vite untuk *build process* yang lebih modern.
- [ ] **Dynamic SEO:** Membuat meta tag `og:image` dan `og:title` yang berubah secara dinamis sesuai destinasi yang sedang dibuka (misal: `/destinasi/candi-borobudur`).

### Fase 3: Fitur Lanjutan (User & Interaksi)
- [ ] **Sistem Autentikasi:** Fitur Login/Register untuk pengguna (menggunakan Laravel Breeze/Jetstream).
- [ ] **Cloud Trip Planner:** Menyimpan rencana perjalanan (Trip Planner) ke database, sehingga user bisa mengakses rencananya dari perangkat mana pun (tidak lagi hanya di `localStorage`).
- [ ] **Integrasi API Eksternal:** Menghitung estimasi jarak dan waktu tempuh yang lebih akurat (menggunakan OSRM atau Google Maps API) antar destinasi di Trip Planner.
- [ ] **Review & Rating:** Fitur bagi user untuk memberikan ulasan pada destinasi.

---

## 💻 Cara Menjalankan Proyek Secara Lokal

Saat ini proyek berjalan sebagai file statis. Kamu tidak memerlukan server khusus untuk mencobanya:

1. Clone repository ini:
   ```bash
   git clone https://github.com/dhanink/KelanaNusa.git
2. Buka folder proyek.

3. Klik dua kali pada file index.html untuk membukanya di browser, atau jalankan local server (direkomendasikan):
   * Jika menggunakan Python
python -m http.server 8000
   * Jika menggunakan Node.js
npx serve

4. Buka http://localhost:8000 di browser.

## 🤝 Berkontribusi
Karena proyek ini akan terus berkembang, saran, bug report, atau pull request sangat diterima! Silakan buat Issue terlebih dahulu jika ingin menambahkan fitur baru atau melaporkan masalah.

## 📄 Lisensi
Proyek ini dilisensikan di bawah MIT License.
