# 🍰 Dapur Laras — Katalog Kue & Hampers

Website katalog kue homemade, hampers, dan artisan bakery dengan pemesanan langsung melalui WhatsApp. Cocok untuk UMKM kuliner yang ingin punya etalase online tanpa biaya server dan tanpa ribet kelola database.

**🌐 Demo Live:** https://dapur-laras-id.vercel.app

**📦 Repository:** https://github.com/EdgardoDesigner/dapur-laras

## ✨ Fitur Utama

- **Katalog produk** — daftar kue & hampers lengkap dengan foto, kategori, harga, dan label promo.
- **Filter & pencarian** — pelanggan bisa menyaring produk berdasarkan kategori.
- **Detail produk** — modal detail berisi deskripsi, harga, dan pilihan jumlah.
- **Keranjang & checkout WhatsApp** — pesanan otomatis dirangkai menjadi pesan WhatsApp ke admin.
- **Halaman admin tanpa database** — tambah, ubah, hapus produk langsung dari browser (`/admin`), data tersimpan di localStorage.
- **Desain responsif** — tampilan rapi di desktop maupun mobile.
- **Menu mobile beranimasi** — tombol hamburger berputar membuka *dropdown sheet* lembut yang melayang di atas konten (tanpa menggeser hero).

## 📸 Tampilan

| Desktop | Mobile |
| :---: | :---: |
| ![Tampilan Desktop](screenshot-desktop.png) | ![Tampilan Mobile](screenshot-mobile.png) |

**Menu navigasi mobile (terbuka)** — dropdown sheet dengan animasi *fade-slide* dan item muncul bertahap:

![Menu Mobile](screenshot-menu.png)

## 🛠 Teknologi

| Bagian | Teknologi |
| --- | --- |
| Markup & Style | HTML5, Tailwind CSS |
| Interaksi | Vanilla JavaScript |
| Admin | Halaman statis tanpa database (localStorage) |
| Server lokal | `serve` (npm) |
| Deploy | Vercel (`vercel.json`) |

## 📁 Struktur Proyek

```
05-katalog-kue-hampers/
├─ index.html            # Halaman katalog utama
├─ admin.html            # Panel admin produk
├─ img/                  # Aset foto produk
├─ tailwind.js           # Tailwind CSS
├─ package.json
└─ vercel.json           # Rewrite /admin → admin.html
```

## 🚀 Cara Menjalankan

```bash
# opsi 1: tanpa install
buka index.html di browser

# opsi 2: server lokal
npm start          # atau: npx serve .
```

Buka `http://localhost:3000` untuk katalog dan `http://localhost:3000/admin.html` untuk panel admin.

## 🌐 Deploy

Proyek siap di-deploy ke Vercel (import repository → framework lain → output direktori `.`). Konfigurasi rewrite `/admin` sudah tersedia di `vercel.json`.

---

Dibuat sebagai proyek portofolio PKL — Rekayasa Perangkat Lunak.
