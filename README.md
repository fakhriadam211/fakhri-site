# fakhri. — Digital Creator & Market Learner

Website personal Fakhri Adam: jurnal, market watch (chart live TradingView), trade log, dan kontak.
Satu file `index.html`, tanpa build step.

## Fitur
- Chart TradingView live dengan pilihan market: Gold, Silver, Oil, EUR/USD, GBP/USD, USD/JPY, USD/IDR, S&P 500, Nasdaq 100, Bitcoin, Ethereum
- Pita harga live dan status jam market (WIB)
- Tampilan responsif, plus dock navigasi bawah khusus HP

## Jalankan lokal
Buka `index.html` di browser. Untuk hasil chart terbaik, jalankan lewat server lokal:

```bash
python -m http.server 8000
```

Lalu buka http://localhost:8000

## Publish ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `fakhri-site`.
2. Upload `index.html`, `README.md`, dan `.nojekyll` ke root repository.
3. Buka **Settings → Pages**.
4. Di **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Situs aktif di `https://USERNAME.github.io/fakhri-site/`.

Tip: kalau repository diberi nama `USERNAME.github.io`, alamatnya jadi `https://USERNAME.github.io/`.

## Yang perlu diisi sebelum publish
- Ganti `your-email@example.com` pada konstanta `CONTACT_EMAIL` di `index.html` supaya form kontak berfungsi.

## Catatan
Data market dari TradingView dan bisa tertunda. Hanya untuk pembelajaran dan observasi, bukan sinyal trading.
