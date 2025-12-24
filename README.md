# Technical Test - Junior Frontend Developer
## Summit Global Teknologi

Proyek ini adalah hasil pengerjaan Technical Test untuk posisi Junior Frontend Developer di Summit Global Teknologi. Tujuan utama dari proyek ini adalah menduplikasi fungsionalitas dan estetika dari website referensi [tr-scroll-toggle.webflow.io](https://tr-scroll-toggle.webflow.io/) menggunakan Vue.js dan GSAP.

## 🚀 Live Demo
**[MASUKKAN LINK VERCEL/NETLIFY/GITHUB PAGES KAMU DI SINI]**

## 🛠️ Teknologi yang Digunakan
* **Vue.js 2 (Options API)** - Framework utama.
* **GSAP & ScrollTrigger** - Untuk animasi scrolling, pinning, dan efek transisi antar slide.
* **SASS (SCSS)** - Preprocessor CSS untuk styling yang modular dan responsif.
* **Lenis** - Library untuk menangani *Smooth Scrolling* agar pengalaman pengguna lebih halus.
* **JavaScript (ES6+)** - Logika fungsionalitas dan Intersection Observer API.

## 📋 Fitur Utama
1.  **Scroll-Bound Animations**: Animasi gambar dan teks yang tersinkronisasi dengan posisi scroll pengguna menggunakan GSAP.
2.  **Pinned Sections**: Mengunci layar pada area tertentu saat animasi slide berlangsung (Desktop mode).
3.  **Fully Responsive Design**:
    * **Desktop**: Pengalaman interaktif dengan elemen tetap (*fixed*) dan transisi zoom.
    * **Mobile**: Layout yang bersih, *flow* vertikal yang natural, dan penyesuaian icon agar tetap proporsional sesuai standar UI/UX mobile.
4.  **Global Progress Indicator**: Bar indikator di bagian header yang menunjukkan progres scroll halaman secara keseluruhan.
5.  **Smooth Scrolling**: Implementasi Lenis untuk menghilangkan efek scroll yang patah-patah pada browser modern.

## 📂 Struktur Proyek

src/
├── assets/
│   ├── images/
│   ├── styles/
├── components/
│   ├── header.vue
│   ├── section-1.vue
│   ├── section-2.vue
├── pages/
│   └── index.vue    # Main entry page

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

```
# Instal GSAP untuk animasi scroll-bound
npm install gsap
```

### Compiles and minifies for production
```
npm run build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
