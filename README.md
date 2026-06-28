# Catatan WU

Situs catatan pribadi dibangun dengan [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
dan di-hosting gratis lewat GitHub Pages.

## Edit & pratinjau di lokal

```bash
# Aktifkan environment (sekali tiap buka terminal)
source .venv/bin/activate

# Jalankan server pratinjau — buka http://127.0.0.1:8000
mkdocs serve
```

Setiap kali file `.md` disimpan, halaman di browser otomatis ter-refresh.

## Menambah catatan

1. Buat file `.md` baru di dalam `docs/`.
2. Daftarkan di bagian `nav:` pada `mkdocs.yml`.
3. `git add . && git commit -m "tambah catatan" && git push`.

GitHub Actions akan otomatis mem-build dan men-deploy ke GitHub Pages.

## Struktur

```
docs/              ← semua catatan (Markdown) ada di sini
  index.md         ← halaman beranda
  stylesheets/     ← CSS custom (tema terang)
mkdocs.yml         ← konfigurasi situs & menu
requirements.txt   ← dependensi (mkdocs-material)
.github/workflows/ ← otomasi deploy
```
