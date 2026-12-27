CATALOG UNDANGAN CETAK - MEMORAA'
Paket deploy statis untuk Cloudflare Pages (Direct Upload, bukan Workers)

ISI FOLDER
- index.html               : seluruh website (HTML + CSS + JS satu file)
- images/                  : 103 foto produk (path relatif, JANGAN dipindah/direname)
- data-katalog-memoraa.json: data bersih katalog (arsip / import dashboard)

CARA DEPLOY (dashboard, tanpa coding)
1. Ekstrak zip ini sampai dapat folder "katalog-undangan-memoraa".
2. Buka dash.cloudflare.com  >  Workers & Pages  >  Create  >  tab Pages  >  "Upload assets".
3. Beri nama project (mis. memoraa-katalog), lalu drag & drop FOLDER
   "katalog-undangan-memoraa" ke area upload (bukan file satu-satu).
4. Klik Deploy. Situs langsung live di https://<nama-project>.pages.dev
5. Update selanjutnya: tab project > "Create new deployment" > upload folder lagi.

CATATAN PENTING
- index.html WAJIB berada di root folder (sudah) supaya halaman utama terbuka di "/".
- Struktur wajib: index.html + folder images/ sejajar (path gambar: images/NAMA.jpg).
- Data katalog tertanam di index.html (cari "const CATALOG = [...]") kalau mau
  edit manual nama/harga/deskripsi, lalu deploy ulang folder yang sama.
- Semua aset sudah lokal; tidak ada dependensi ke server gambar lama.
