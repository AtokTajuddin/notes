# Catatan

Catatan lepas seputar Linux, CachyOS, KDE Plasma, scripting, dan oprekan lain. Ganti/tambah sesuai kebutuhan.

## Menambah writeup baru (beserta gambarnya)

Polanya: **satu writeup = satu folder sendiri**, jadi markdown dan gambarnya satu paket — tidak menumpuk di satu folder global.

```
docs/writeups/
├── connected/
│   ├── index.md          <- tulisan writeup
│   └── img/              <- semua gambar writeup ini
│       ├── 01-....png
│       └── 02-....png
└── nama-mesin-baru/       <- writeup berikutnya, polanya sama
    ├── index.md
    └── img/
```

Langkah untuk writeup baru:

1. Buat folder `docs/writeups/<nama-mesin>/` dan file `index.md` di dalamnya.
2. Taruh gambar di `docs/writeups/<nama-mesin>/img/`.
3. Panggil gambar dengan path relatif folder yang sama:

    ```markdown
    ![Teks alternatif](img/01-screenshot.png)
    ```
4. Daftarkan di `nav:` pada `mkdocs.yml`:

    ```yaml
    - Writeups:
        - writeups/index.md
        - "Nama Mesin": writeups/nama-mesin/index.md
    ```
5. `git add . && git commit -m "writeup baru" && git push` — situs ter-update otomatis.

!!! tip "Atur lebar gambar"
    Tambahkan atribut di akhir (ekstensi `attr_list` sudah aktif):

    ```markdown
    ![Diagram](img/contoh.png){ width="480" }
    ```

## Contoh format yang didukung

!!! note "Kotak sorotan"
    Material punya banyak komponen siap pakai seperti kotak ini.

```bash
# Blok kode dengan tombol salin otomatis
qdbus6 org.kde.KWin /KWin reconfigure
```

| Fitur | Status |
| ----- | ------ |
| Pencarian | Aktif |
| Tombol salin kode | Aktif |
| Sisip gambar | Aktif |
