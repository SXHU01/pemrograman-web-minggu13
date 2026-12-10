# Tugas Praktikum Minggu 13 — ES6, Modular JavaScript & Fetch API

**Identitas Mahasiswa:**
- **Nama:** Sulthan Firdaus Maskury
- **NIM:** 60225116
- **Mata Kuliah:** Pemrograman Web I (INF2511) — Sub-CPMK06.1.2
- **Program Studi:** Informatika, UIN K.H. Abdurrahman Wahid Pekalongan

---

## 1. Cara Menjalankan Proyek
```bash
cd Tugas_Minggu13_UMKM
python -m http.server 8013
```
Buka browser dan kunjungi `http://localhost:8013`.

## 2. Dokumentasi Penerapan Fitur ES6 (`js/galeri.js`)
1. **`const` (Block-Scoped Constant)** — **Baris 5–14**: Mendeklarasikan referensi elemen DOM (`grid`, `statusBox`, `namaTerpilih`) dan objek mapping `KELAS_STATUS`.
2. **Object Destructuring** — **Baris 22**: `function kartuProduk({ nama, kategori, harga, gambar })` mengekstrak properti objek JSON langsung pada parameter fungsi.
3. **Template Literal** — **Baris 26, 31, 65, 68**: Menyusun string dinamis pada `alt` gambar, teks produk terpilih, dan status galeri.
4. **Arrow Function (`=>`)** — **Baris 30, 34, 38, 39**: Callback ringkas untuk event klik gambar, efek *hover* (`mouseenter`/`mouseleave`), dan iterasi `.forEach()`.
5. **Default Parameter** — **Baris 50**: `export async function muatGaleri(url = "data/produk.json")` menetapkan endpoint bawaan saat dipanggil tanpa argumen.
6. **Spread Operator (`...`)** — **Baris 64**: `grid.replaceChildren(...data.map(kartuProduk))` menyebarkan array elemen `<article>` menjadi argumen terpisah.
