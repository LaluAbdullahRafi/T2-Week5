<!-- Penjelasan Teknis Program -->

    Website ini adalah sebuah Single Page Application (SPA) sederhana berbentuk Landing Page untuk entitas bernama "Web Producer". Proyek ini mendemonstrasikan penguasaan HTML5 semantik dan teknik CSS modern untuk menciptakan antarmuka yang estetis, fungsional, dan responsif.

<!-- 1. Arsitektur Dokumen (HTML5 Semantik) -->
Header & Navbar: Menggunakan elemen <nav> untuk membungkus identitas brand dan menu navigasi utama.

Main Content: Dibagi menjadi beberapa bagian strategis menggunakan tag <section>:

Hero Section: Area visual utama untuk menarik perhatian pengunjung.

About Us: Informasi profil entitas menggunakan komponen kartu.

Our Services: Bagian layanan yang menggunakan integrasi ikon dari Font Awesome.

Contact Us: Area interaksi untuk pengiriman pesan melalui tautan email.

Footer: Bagian penutup yang berisi informasi hak cipta dan navigasi media sosial.

<!-- 2. Desain dan Tata Letak (Modern CSS) -->
Glassmorphism Style: Menerapkan tren desain modern dengan efek transparansi dan blur menggunakan properti backdrop-filter: blur(10px) dan background: rgba(255, 255, 255, 0.05).

Flexbox Layout: Diterapkan pada .navbar dan .socials untuk memastikan distribusi elemen yang seimbang dan sejajar.

CSS Grid: Digunakan pada .services-grid dengan fungsi repeat(auto-fit, minmax(250px, 1fr)). Teknik ini memungkinkan kartu layanan tersusun secara otomatis mengikuti lebar layar tanpa perlu mengatur jumlah kolom secara manual.

Interaktivitas Tanpa Skrip: Memberikan feedback visual kepada pengguna melalui pseudo-class :hover pada tombol (.action_btn) dan kartu konten, memberikan kesan website yang dinamis.

<!-- 3. Strategi Responsif (Murni CSS) -->
Website ini menggunakan pendekatan Fluid & Vertical Stacking untuk menangani berbagai ukuran layar:

Desktop: Navigasi ditampilkan secara horizontal untuk memanfaatkan lebar layar maksimal.

Mobile (Media Query 768px): Mengubah flex-direction menjadi column pada komponen navigasi. Hal ini membuat Logo berada di atas dan Menu tersusun rapi di bawahnya secara otomatis. Strategi ini memastikan aksesibilitas tetap terjaga tanpa memerlukan logika JavaScript yang kompleks.

Optimalisasi Media: Menggunakan latar belakang gambar dengan background-size: cover dan background-attachment: fixed untuk memberikan efek visual yang mendalam (Parallax-like) saat di-scroll.