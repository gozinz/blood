# Website kecil dengan Blood

Contoh ini menjalankan halaman HTML sederhana lewat server HTTP Blood. Program CLI
`hello.main` tetap tersedia; server memakai entry terpisah `hello.site.main`.

## Jalankan

```powershell
blood pkg lock
blood test
blood run hello.site.main
```

Lalu buka <http://127.0.0.1:8080/>. Tekan `Ctrl+C` di terminal untuk menghentikan
server. Server hanya listen pada komputer lokal dan memakai HTTP biasa, jadi contoh
ini untuk belajar, bukan deployment produksi.
