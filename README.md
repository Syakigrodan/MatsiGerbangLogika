# Simulator Gerbang Logika

Simulator gerbang logika berbasis web dengan tampilan **panel instrumen lab**. Pengguna dapat mengganti jenis gerbang dan menyalakan/mematikan saklar input untuk langsung melihat perubahan sinyal hingga output beserta penjelasannya.

**Repo:** https://github.com/Syakigrodan/MatsiGerbangLogika

## Tentang

Aplikasi ini dibuat untuk **Tugas Kelompok Matsi** sebagai alat bantu belajar gerbang logika dasar secara interaktif di browser — tanpa login, tanpa akun, dan tanpa dependensi eksternal.

## Fitur

| Fitur | Yang bisa dilakukan pengguna |
| --- | --- |
| **7 jenis gerbang** | Memilih gerbang `AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`, atau `XNOR` dari dropdown. |
| **Saklar input A & B** | Mengaktifkan atau mematikan input dengan klik atau keyboard (`Space`/`Enter`), lengkap dengan pembacaan `0`/`1`. |
| **Jalur sinyal & LED output** | Kabel sinyal, pembacaan biner, dan lampu output menyala otomatis saat bernilai `1`. |
| **Penjelasan dinamis** | Menampilkan ringkasan cara kerja gerbang yang sedang dipilih secara langsung. |
| **Aksesibilitas & responsif** | Mendukung navigasi keyboard, `aria-pressed`, `aria-live="polite"`, `prefers-reduced-motion`, dan tata letak mobile. |

### Tampilan

Panel dalam keadaan awal (input `0`, output `0`):

![Panel instrumen dalam keadaan OFF](docs/screenshots/desktop-off.png)

Panel saat input aktif (`AND`, `A = 1`, `B = 1`, output `1`):

![Panel instrumen dalam keadaan ON](docs/screenshots/desktop-on.png)

## Alur sinyal

```mermaid
flowchart LR
  A[Input A: saklar off/on] --> G[Gerbang: AND / OR / NOT / NAND / NOR / XOR / XNOR]
  B[Input B: saklar off/on] --> G
  G --> O[LED & indikator output: 0 / 1]
  G --> E[Penjelasan gerbang]
```

Status visual kabel dan indikator mengikuti kelas `.on` yang diatur oleh `script.js` melalui selektor CSS `:has()`, sementara atribut `aria-pressed` pada kedua saklar disinkronkan lewat `MutationObserver`.

## Tech stack

- **HTML5** semantik (`button`, `label`, `aria-live`)
- **CSS3** dengan token desain OKLCH di `:root`, CSS Grid, `:has()`, dan transisi berbasis `transform`/`opacity`/`background-color`
- **Vanilla JavaScript** tanpa framework atau build step

## Menjalankan lokal

Tidak perlu instalasi paket atau build. Buka langsung `index.html` atau jalankan lewat server statis lokal:

```bash
php -S 127.0.0.1:8000
```

Lalu buka `http://127.0.0.1:8000/index.html` di browser.

## Struktur folder

```text
├── index.html        # Struktur panel instrumen dan sinkronisasi aria-pressed
├── styles.css        # Token warna/tipografi OKLCH, tata letak, dan visual saklar/LED
├── script.js         # Logika 7 gerbang, toggle saklar, dan pembaruan output
└── docs/
    └── screenshots/  # Tangkapan layar tampilan utama (OFF & ON)
```

## Pengujian

Aplikasi diverifikasi dengan server lokal terhadap seluruh kombinasi input dan tata letak:
- Seluruh 7 gerbang × 4 kombinasi input `A`/`B` (`0/0`, `0/1`, `1/0`, `1/1`) sesuai tabel kebenaran.
- Navigasi keyboard (`Space`, `Enter`, panah dropdown) serta atribut `aria-pressed` dan `aria-live`.
- Tata letak responsif tanpa overflow horizontal pada lebar 320px, 375px, dan 1280px.

## Lisensi

Proyek **Tugas Kelompok Matsi** — bebas digunakan untuk keperluan belajar dan referensi.
