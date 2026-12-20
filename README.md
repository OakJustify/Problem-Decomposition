# Problem Decomposition

> Proyek iseng saat liburan semester — menuangkan prosedur berbagai aktivitas dunia nyata dalam bentuk logika pemrograman.
>
> A boredom project made during the semester break — expressing the procedural logic of various real-world activities in the form of programming code.

---

## Ringkasan / Overview

Repository ini berisi **dekomposisi masalah**: proses besar di dunia nyata dipecah menjadi langkah-langkah kecil yang terstruktur, lalu dituliskan dengan gaya berpikir pemrograman (urutan, kondisi, dan pengulangan).

Setiap topik disimpan dalam folder sendiri dengan serangkaian dokumen yang memodelkan prosedurnya langkah demi langkah. Proyek ini lahir murni dari rasa penasaran dan tidak memiliki tujuan komersial.

---

This repository contains **problem decomposition**: large real-world processes are broken down into small, structured steps, then written out with a programming mindset (sequences, conditions, and loops).

Each topic lives in its own folder with a series of documents that model its procedure step by step. This project was born purely out of curiosity and has no commercial purpose.

---

## Struktur / Structure

```text
problem-decomposition/
├── docs/
│   └── images/                # Aset gambar untuk notebook / Image assets for notebooks
├── jual-lpg3kg/               # Prosedur distribusi LPG 3 kg / LPG 3 kg distribution procedure
│   ├── 1_problem-understanding.md
│   ├── 1_problem-understanding.ipynb
│   ├── 2_problem-decomposition.md
│   └── 2_problem-decomposition.ipynb
├── teh/                       # (Rencana) prosedur penyajian teh / (Planned) tea serving procedure
├── README.md
├── LICENSE
└── .gitignore
```

### jual-lpg3kg — Distribusi LPG 3 kg

| File | Isi / Content |
| --- | --- |
| `1_problem-understanding.md` / `.ipynb` | Pemahaman dasar LPG 3 kg (definisi, subsidi, keselamatan) / Basic understanding of LPG 3 kg (definition, subsidy, safety) |
| `2_problem-decomposition.md` / `.ipynb` | Dekomposisi prosedur distribusi per aktor, lengkap dengan simulasi kode / Procedure decomposition per actor, with code simulation |

### teh — Penyajian Teh

Belum ada isi — direncanakan untuk topik berikutnya.

No content yet — planned as the next topic.

---

## Cara Kerja / How It Works

Setiap proyek mengikuti alur berpikir yang sama:

1. **Pahami masalahnya** (*understand the problem*) — kenali konteks dan istilah penting.
2. **Uraikan prosedurnya** (*break down the procedure*) — pecah proses besar menjadi langkah-langkah kecil.
3. **Tuliskan secara struktural** (*write it structurally*) — sajikan sebagai urutan yang logis, seperti kode.

Setiap project mengikuti pola yang sama:

1. **Understand the problem** — identify the context and key terms.
2. **Break down the procedure** — split the big process into small steps.
3. **Write it structurally** — present it as a logical sequence, like code.

---

## Menjalankan Notebook / Running Notebooks

Buka file `.ipynb` di Jupyter Notebook/Lab atau VS Code, lalu jalankan semua sel (*Run All*). Output sel kode sudah disertakan sehingga notebook tetap bisa dibaca tanpa menjalankannya.

Open the `.ipynb` files in Jupyter Notebook/Lab or VS Code, then run all cells. Code cell outputs are pre-rendered, so the notebooks can be read without running them.

---

## Lisensi / License

Proyek ini dilisensikan di bawah **MIT License** — lihat file [`LICENSE`](LICENSE).

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file.
