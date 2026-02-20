# 🎂 Bellarosa — Katalog Paket Kue Lebaran

Aplikasi mobile-first katalog kue lebaran premium dengan fitur keranjang belanja dan integrasi WhatsApp.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![React](https://img.shields.io/badge/React_18-61DAFB?style=flat&logo=react&logoColor=black)

## ✨ Fitur

- 📱 **Mobile-First Design** — Tampilan responsif dalam batas 480px
- 🛒 **Keranjang Belanja** — Tambah, hapus, ubah jumlah pesanan
- 💬 **Pesan via WhatsApp** — Kirim ringkasan pesanan langsung ke WhatsApp
- 🔍 **Filter & Sorting** — Urutkan berdasarkan harga atau berat
- 📞 **Halaman Kontak** — Info toko, WhatsApp & telepon
- 🎨 **Tema Premium** — Gradien ungu-emas dengan animasi halus

## 🚀 Cara Pakai

1. Clone repository ini:
   ```bash
   git clone https://github.com/username/bellarosa-katalog.git
   ```
2. Buka `index.html` di browser — tidak perlu instalasi apapun!

## 📱 Ganti Nomor WhatsApp

Buka file `index.html`, cari baris berikut (sekitar baris 127):

```javascript
const WA_NUMBER = "6285156123765";
```

Ganti dengan nomor WhatsApp Anda. **Format: kode negara + nomor tanpa 0 di depan.**

| Contoh Nomor        | Format yang Benar     |
|---------------------|-----------------------|
| 0812-3456-7890      | `6281234567890`       |
| +62 851-5612-3765   | `6285156123765`       |

> ⚠️ **Penting**: Jangan gunakan tanda `+`, spasi, atau strip. Gunakan angka saja dengan awalan kode negara `62` (Indonesia).

## 📁 Struktur File

```
📦 bellarosa-katalog/
├── index.html       → Halaman utama + semua komponen React
├── style.css        → Seluruh styling aplikasi
├── favicon.svg      → Ikon tab browser
├── Paket 1.jpeg     → Gambar produk paket 1
├── Paket 2.jpeg     → Gambar produk paket 2
├── ...              → Gambar produk lainnya
└── README.md        → Dokumentasi ini
```

## 🛠️ Teknologi

- **React 18** via CDN (tanpa build tools)
- **Babel Standalone** untuk transformasi JSX
- **Vanilla CSS** dengan CSS Variables
- **Google Fonts** (Poppins + Playfair Display)

## 📝 Kustomisasi

### Menambah/Mengubah Produk

Buka `index.html`, edit array `PRODUCTS` (sekitar baris 36):

```javascript
const PRODUCTS = [
    {
        id: 1,
        name: "Nama Paket",
        image: "nama-file.jpeg",
        items: ["Item 1", "Item 2", "Item 3"],
        dimensions: "330 × 235 × 60 mm",
        weight: "1.000 Gram",
        price: 55000,
        badge: "Paket 1"
    },
    // ... tambah paket lainnya
];
```

### Mengubah Jam Operasional

Cari `ContactPage` di `index.html` dan edit bagian jam operasional sesuai kebutuhan.

## 📄 Lisensi

Dibuat oleh [@madenp_](https://instagram.com/madenp_)
