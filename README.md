<div align="center">

# 🏔️ Seven Summit Rinjani

### Jelajahi tujuh puncak. Rasakan petualangan Rinjani.

Website promosi *frontend-only* untuk konsep wisata petualangan outdoor **Seven Summit Rinjani**.

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-seven--summit--sembalun.netlify.app-00C7B7?style=for-the-badge)](https://seven-summit-sembalun.netlify.app)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Rive](https://img.shields.io/badge/Rive-1D1D1D?style=for-the-badge&logo=rive&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

</div>

---

## 📖 Tentang Proyek

**Seven Summit Rinjani** memperkenalkan dan mempromosikan **tujuh destinasi pegunungan di kawasan Rinjani** lewat website yang interaktif dan informatif. Pengunjung bisa menjelajahi destinasi, menonton pratinjau video, bertemu maskot interaktif, lalu mencoba **simulasi proses pemesanan** dari awal sampai pembayaran berhasil.

> ⚠️ Ini adalah **proyek demonstrasi frontend**. Autentikasi, pemesanan, checkout, dan pembayaran hanya **simulasi**. Tidak ada reservasi, izin pendakian, maupun transaksi pembayaran yang sebenarnya.

---

## ✨ Fitur

| | Fitur | Deskripsi |
|---|---|---|
| 🏠 | **Landing Page** | Halaman utama yang memperkenalkan konsep Seven Summit Rinjani. |
| 🔑 | **Demo Login** | Simulasi masuk akun dengan kredensial demo. |
| 🗻 | **Galeri Tujuh Destinasi** | Jelajahi tujuh puncak dalam satu galeri. |
| 🎬 | **Detail Destinasi + Video** | Setiap destinasi punya halaman detail dengan pratinjau video. |
| 🐾 | **Maskot Interaktif** | Maskot animasi berbasis Rive yang menemani pengunjung. |
| 📝 | **Form Booking Demo** | Simulasi pengisian pemesanan pendakian. |
| 💳 | **Checkout & Pembayaran Sukses** | Simulasi alur checkout sampai halaman pembayaran berhasil. |

---

## 🛠️ Teknologi

| Kategori | Teknologi |
|---|---|
| **Framework UI** | React |
| **Bahasa** | TypeScript |
| **Build Tool** | Vite |
| **Styling** | Tailwind CSS |
| **Routing** | React Router |
| **Animasi Interaktif** | Rive |
| **Hosting** | Netlify |
| **Runtime & Package Manager** | Node.js, npm |
| **Version Control** | Git |

---

## 🚀 Menjalankan Secara Lokal

### Prasyarat
- [Node.js](https://nodejs.org/) dan npm
- Git

### Mode Pengembangan

```bash
npm install
npm run dev
```

Buka alamat yang muncul di terminal (biasanya `http://localhost:5173`).

### Build & Preview Produksi

```bash
npm run build
npm run preview
```

### Lint

```bash
npm run lint
```

---

## 🔐 Akun Demo

Gunakan kredensial berikut di halaman `/login`:

| Field | Nilai |
|---|---|
| **Username** | `visitor` |
| **Password** | `rinjani123` |

---

## 🧭 Daftar Route

| Route | Halaman |
|---|---|
| `/` | Landing page |
| `/login` | Demo login |
| `/destinations` | Galeri tujuh destinasi |
| `/destinations/:slug` | Detail destinasi |
| `/booking/:slug` | Form booking demo |
| `/checkout` | Simulasi checkout |
| `/payment/success` | Pembayaran berhasil (simulasi) |

---

## 🌐 Deployment

Project ini di-deploy ke **Netlify** secara **manual**.

Setelah melakukan perubahan:

1. Jalankan `npm run build`.
2. Upload folder `dist` yang dihasilkan ke Netlify.
3. Verifikasi website produksi.

---

## 📚 Dokumentasi Proyek

| File | Isi |
|---|---|
| [`AGENTS.md`](./AGENTS.md) | Instruksi pengembangan |
| [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) | Progres pengembangan dan masalah yang diketahui |
| [`docs/ASSETS_GUIDE.md`](./docs/ASSETS_GUIDE.md) | Kebutuhan aset (gambar, video, dll.) |

---

## 📸 Tampilan

> Tambahkan screenshot di sini.

| Landing | Galeri Destinasi | Detail Destinasi | Booking |
|:---:|:---:|:---:|:---:|
| ![Landing](screenshots/landing.png) | ![Galeri](screenshots/destinations.png) | ![Detail](screenshots/detail.png) | ![Booking](screenshots/booking.png) |

---

## ⚠️ Disclaimer

Proyek ini dibuat untuk **tujuan demonstrasi dan pembelajaran**. Seluruh proses autentikasi, pemesanan, checkout, dan pembayaran bersifat simulasi. **Tidak ada** reservasi, izin pendakian, atau transaksi pembayaran nyata yang diproses.

---

<div align="center">

Dibuat dengan ❤️ untuk para pencinta gunung dan petualangan

🏔️ **Seven Summit Rinjani**

</div>
