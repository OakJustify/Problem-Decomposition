# Dekomposisi Masalah: Distribusi LPG 3 kg

> **Proyek** : Dekomposisi masalah — prosedur distribusi LPG 3 kg
> **Dokumen** : `2_problem-decomposition.md`
> **Tujuan** : Memecah prosedur distribusi LPG 3 kg menjadi langkah-langkah terstruktur, baik secara alur maupun berdasarkan aktor yang terlibat.

## Daftar Isi

1. [Alur Utama Distribusi](#1-alur-utama-distribusi)
2. [Dekomposisi per Aktor](#2-dekomposisi-per-aktor)
   - [A. Pabrik](#a-pabrik)
   - [B. Pangkalan](#b-pangkalan)
   - [C. Toko &amp; Warung](#c-toko--warung)
   - [D. Masyarakat](#d-masyarakat)
3. [Ringkasan Aktor](#3-ringkasan-aktor)

---

## 1. Alur Utama Distribusi

Secara garis besar, perjalanan LPG 3 kg dari hulu hingga ke pengguna dapat dituliskan sebagai urutan langkah berikut:

1. Ambil tabung gas dari pabrik.
2. Distribusikan ke pangkalan LPG.
3. Agen LPG mengambil gas LPG.
4. Agen LPG mendistribusikan ke para pelanggan dan toko-toko.
5. Toko maupun warung menjual di gerai mereka ke masyarakat.
6. Masyarakat membeli gas LPG dan menggunakannya untuk kebutuhan sehari-hari.

```mermaid
flowchart LR
    A[Pabrik] -->|truk pengantar| B[Pangkalan]
    B -->|agen LPG| C[Toko / Warung / UMKM]
    C --> D[Masyarakat]
    B -.->|pembelian langsung| D
```

---

## 2. Dekomposisi per Aktor

Jika dilihat berdasarkan perspektif aktor (orang maupun pihak yang terlibat), alur di atas dapat dibagi menjadi empat bagian berikut.

### A. Pabrik

1. **Produksi** — Pabrik memproduksi LPG 3 kg, lalu mempersiapkan untuk distribusi ke pangkalan.
2. **Pengiriman** — LPG 3 kg yang siap didistribusikan diberikan ke truk pengantar berukuran sedang dengan warna khusus yang mencocokkan, yakni **merah maroon** dengan lambang **LPG 3KG** pada badan truk.

### B. Pangkalan

1. **Penerimaan** — Truk mengantar ke masing-masing pangkalan; salah satunya adalah **Pangkalan Amita Bara Sejahtera** di Jl. Cokroaminoto.
2. **Penyaluran** — Pangkalan-pangkalan ini memiliki **agen** yang ditugaskan untuk menjual gas LPG tersebut ke masyarakat.
3. **Dua lapisan masyarakat** — Terdapat dua jenis penerima di lapangan:

   | Lapisan | Peran | Contoh |
   | --- | --- | --- |
   | **Masyarakat penjual** | Menjual kembali LPG yang diterima | Toko, warung, UMKM |
   | **Masyarakat pembeli** | Membeli LPG untuk penggunaan pribadi tanpa menjual kembali | Rumah tangga |

### C. Toko & Warung

1. **Pemesanan** — Toko & warung menghubungi agen LPG dari pangkalan yang menjadi afiliasi mereka untuk mendapatkan kiriman LPG.
2. **Penjualan** — Masing-masing toko, warung, ataupun UMKM menjualnya ke masyarakat. Kapasitas stok yang biasa mereka miliki:

   | Jenis usaha | Perkiraan stok |
   | --- | --- |
   | Toko besar | 20–40 tabung |
   | Warung | 10–15 tabung |
   | UMKM kecil | kurang dari 10 tabung |

### D. Masyarakat

1. **Pembelian** — Masyarakat datang ke toko, warung, ataupun UMKM untuk membeli tabung LPG 3 kg.
2. **Penggunaan** — Tabung tersebut digunakan secara pribadi.

---

## 3. Ringkasan Aktor

| Aktor | Tugas utama | Serah terima ke |
| --- | --- | --- |
| **Pabrik** | Memproduksi dan mengemas LPG 3 kg | Pangkalan (lewat truk) |
| **Pangkalan & agen** | Menerima kiriman, menyalurkan ke penjual dan pembeli | Toko, warung, UMKM, masyarakat |
| **Toko & warung** | Menyimpan dan menjual kembali LPG | Masyarakat |
| **Masyarakat** | Membeli dan menggunakan LPG | — |

> **Catatan** : Pangkalan juga dapat melayani **masyarakat pembeli** secara langsung melalui agennya; sedangkan **masyarakat penjual** (toko, warung, UMKM) menjadi perantara penjualan ke masyarakat sekitar.
