# ABISHOP Marketplace Prototype

- `index.html` — landing ABISHOP, koleksi sembilan desain, dan Custom Mockup Studio.
- `admin.html` — dashboard admin prototype.
- `assets/abishop-collection/` — foto banner dan aset koleksi.
- `assets/custom-mockup.js` / `.css` — antarmuka generator mockup AI.
- `cloudflare-ai/` — Worker API dan salinan siap deploy untuk AI mockup.

## Custom Mockup

Unggah PNG, JPG, atau WebP (maksimal 10 MB), pilih satu atau lebih jenis pakaian, warna, ukuran, dan posisi cetak, kemudian tekan **Generate dengan AI**. Setiap produk menghasilkan satu foto mockup PNG yang dapat diunduh.

Agar kunci AI tidak terekspos, generator mengirim desain ke endpoint Worker Cloudflare. Siapkan secret `OPENAI_API_KEY` dan deploy mengikuti `cloudflare-ai/README.md`. Tanpa endpoint dan secret ini, tombol AI belum dapat menghasilkan gambar. Setiap pilihan pakaian memanggil API gambar dan dapat menimbulkan biaya pada akun OpenAI yang terhubung.

Hasil AI adalah konsep visual, bukan simulasi akurat pola, bahan, ukuran, warna cetak, atau file produksi. Jangan unggah artwork rahasia. Desain koleksi yang memuat logo pihak lain perlu diperiksa izinnya sebelum dijual.
