# High-Level System Description — NusaMart E-Commerce Platform

**NusaMart E-Commerce Platform** adalah aplikasi ritel daring B2C berbasis web yang melayani sekitar **12.000 akun pelanggan** di Indonesia dengan rata-rata **150 pesanan/hari** (hingga **600 pesanan/hari** saat promosi). Platform ini mengelola seluruh proses bisnis utama meliputi registrasi/autentikasi pelanggan, katalog dan persediaan produk, keranjang dan checkout, pembayaran elektronik (*Virtual Account* & QRIS), pemrosesan dan pengiriman pesanan, serta administrasi internal oleh staf dan administrator.

## Arsitektur & Komponen Utama

* **Frontend:** *Customer Web Application* (akses pengunjung publik & pelanggan) dan *Admin Web Dashboard* (akses staf operasional & administrator) berbasis JavaScript.
* **Web/Application Zone:** *Reverse Proxy / Nginx* sebagai penerima HTTPS publik yang meneruskan permintaan ke *Backend REST API* pada server Linux (satu lingkungan produksi *cloud hosting*).
* **Data Zone:** Database *PostgreSQL* pada jaringan privat cloud (tanpa IP publik) untuk data akun, produk, order, pembayaran, alamat, dan status pengiriman, serta *Cloud Object Storage* untuk media/foto produk.
* **External Service Zone:** *Payment Gateway* (permintaan pembayaran & *webhook* status), *Shipping Provider API* (pengiriman & nomor resi), dan *Transactional Email Service* (notifikasi transaksi).

## Aktor & Batas Kepercayaan (*Trust Boundaries*)

Sistem berinteraksi dengan empat peran utama:

| Aktor | Hak Akses & Aktivitas Utama |
| :--- | :--- |
| **Pengunjung** | Membaca katalog dan detail produk publik tanpa login |
| **Pelanggan** | Registrasi/login, kelola profil & alamat, checkout, dan lihat riwayat transaksi sendiri |
| **Staf Operasional** | Kelola katalog, stok, dan pemrosesan pesanan sesuai penugasan (**tanpa MFA**) |
| **Administrator** | Kelola akun staf, konfigurasi, dan fungsi administratif (**dengan MFA**) |

Pemodelan ancaman ini memisahkan empat zona jaringan: **Public Network**, **Web/Application Zone**, **Data Zone**, dan **External Service Zone**.

## Fokus Evaluasi

Analisis **STRIDE** dan mitigasi berbasis **OWASP ASVS v5.0.0** diprioritaskan pada tiga alur kritis:

1. **Registrasi, login, sesi**, dan akses profil/riwayat order.
2. **Checkout, pembuatan order**, dan konfirmasi pembayaran melalui *webhook*.
3. **Pengelolaan katalog/stok** dan pemrosesan pengiriman melalui dashboard internal.
