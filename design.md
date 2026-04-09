# Cairlimitku - Design System & UI/UX Guidelines

Berdasarkan analisis skill `ui-ux-pro-max`, referensi *gestunonlinerizkykharisma.com*, dan aset logo yang dilampirkan, berikut adalah rancangan sistem desain (Design System) untuk website **Cairlimitku**.

## 1. Brand Identity & Color Palette
Website keuangan/jasa gestun membutuhkan tingkat kepercayaan (trust) yang tinggi, eksekusi cepat, dan tampilan yang profesional. 

*   **Primary Color (Trust, Security, Corporate)**: `#0d346c` (Dark Blue) - Diambil dari warna outline/bayangan logo. Cocok untuk Navbar, Footer, teks utama, dan background section yang membutuhkan penegasan.
*   **Secondary/Accent Color (Action, Speed, Highlight)**: `#f8ae25` (Golden Amber) - Diambil dari warna font "Cairlimitku". Sangat cocok untuk tombol Call-to-Action (CTA) "Hubungi WA", badge, dan highlight elemen penting. 
*   **Background Colors**:
    *   Primary BG: `#FFFFFF` (White) - Untuk clean look dan readability.
    *   Secondary BG: `#F8FAFC` (Slate 50) atau `#F1F5F9` (Slate 100) - Untuk pemisah antar section (striping).
*   **Text Colors**:
    *   Headings: `#0F172A` (Slate 900)
    *   Body Text: `#475569` (Slate 600)
    *   Text on Primary/Accent: `#FFFFFF` (White) atau `#0F172A` tergantung rasio kontras.

## 2. Typography
Kombinasi font yang modern dan clean.
*   **Headings**: **Poppins** atau **Montserrat** (Memberikan kesan kokoh, modern, dan profesional).
*   **Body Text**: **Inter** atau **Roboto** (Sangat mudah dibaca di berbagai perangkat seluler).

## 3. UI/UX Pro Max Guidelines
Sesuai aturan ketat antarmuka pengguna:
*   **Accessibility (CRITICAL)**: Kontras warna minimal 4.5:1. Teks putih di atas `#0d346c` aman. Teks gelap `#0F172A` di atas `#f8ae25` agar mudah dibaca.
*   **Touch Target (CRITICAL)**: Karena mayoritas pengunjung gestun menggunakan HP, tombol WA dan menu harus minimal berukuran `44x44px`.
*   **Interaction (HIGH)**: Semua elemen interaktif wajib memakai `cursor-pointer`. Berikan efek transisi warna `transition-colors duration-200` saat tombol di-hover. Efek scale kecil (ex: `hover:scale-105`) bisa diterapkan untuk card layanan.
*   **Layout (HIGH)**: Mobile-First concept. Desain wajib responsif penuh di ukuran 375px hingga Desktop.
*   **Icons**: Gunakan icon berbasis SVG (misal: Lucide React, Heroicons, atau FontAwesome UI) untuk performa lebih baik alih-alih emoji.

## 4. Copywriting & Layout Structure
Diadopsi dan disesuaikan dari *Gestun Pondok Bambu*, dioptimalkan untuk brand **Cairlimitku**:

### A. Navbar
*   Logo Cairlimitku
*   Menu: Beranda | Layanan | Cara Order | Tentang Kami | Lokasi
*   CTA Button: "Konsultasi WA" -> Link ke WA.

### B. Hero Section
*   **Headline**: Jasa Gestun Paylater & Kartu Kredit Terpercaya di Bandung
*   **Subheadline**: Butuh dana cepat? Cairkan limit PayLater (SpayLater, Akulaku, Kredivo, Indodana) dan Kartu Kredit Anda bersama Cairlimitku. Proses cepat, aman, dan transparan.
*   **Primary CTA**: "Konsultasi Gratis via WhatsApp" (Tombol warna `#f8ae25` dengan icon WA).
*   **Image/Graphic**: Foto ilustrasi orang memegang HP bahagia atau mockup transaksi cepat (minimalist).

### C. Section: Layanan Kami (Our Services)
Grid Card Layout dengan hover efek:
1.  **Gestun Online**: Praktis & fleksibel, bisa dari mana saja, pencairan hitungan menit.
2.  **Gestun Offline (Tatap Muka)**: Datang langsung ke lokasi kami di Cicaheum, Bandung, aman dan nyaman.
3.  **Gestun PayLater**: Mendukung Shopee PayLater, GoPayLater, Akulaku, Kredivo, Indodana.
4.  **Gestun Kartu Kredit**: Ubah transaksi CC menjadi cash dengan rate bersahabat.

### D. Section: Cara Order (How it Works)
Step-by-step yang sangat mudah dipahami visualnya (1-2-3-4):
1.  **Hubungi Admin**: Chat WA admin untuk konsultasi kebutuhan Anda.
2.  **Cek Limit & Rate**: Informasikan aplikasi yang digunakan, admin akan cek limit dan sepakati rate.
3.  **Proses Transaksi**: Lakukan transaksi sesuai panduan admin secara aman.
4.  **Dana Cair**: Dana langsung ditransfer ke rekening atau e-wallet Anda dalam hitungan menit!

### E. Section: Mengapa Memilih Cairlimitku?
*   Aman & Transparan (Bukan Pinjol)
*   Rate Bersahabat & Pencairan Cepat
*   Punya Toko Fisik (Aman transaksi offline)

### F. Section: Lokasi & Tentang Kami
*   Info singkat bahwa Cairlimitku berkomitmen melayani pelanggan dengan kejujuran.
*   **Alamat**: Jl. Sulaksana depan No.14, Cicaheum, Kec. Kiaracondong, Kota Bandung, Jawa Barat 40282.
*   Integrasi Google Maps Embed agar orang bisa langsung rute ke lokasi.

### G. Floating CTA & Footer
*   **Floating WhatsApp**: Tombol WA yang selalu melayang di sudut kanan bawah. Link: `https://wa.me/6285353482227`
*   **Footer**: Ringkasan brand, link cepat, dan Copyright info.

---
## 5. Development Tech Stack (Recommendation)
Karena ini merupakan landing page yang memprioritaskan performa dan kecepatan muat (SEO & Load Speed):
*   **Framework**: HTML5 / Vite + Vanilla JS atau React/Next.js (tergantung kebutuhan skalabilitas client).
*   **Styling**: Tailwind CSS v3 atau v4.
*   **Icons**: Lucide atau SVG murni.
