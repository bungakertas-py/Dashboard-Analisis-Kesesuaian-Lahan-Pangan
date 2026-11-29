# Tutorial Menjalankan Dashboard Secara Lokal (Offline di Komputer Sendiri)

Dashboard: **Analisis Kesesuaian Lahan Pangan — Kementerian Kehutanan**

Panduan ini untuk menjalankan dashboard langsung dari file ZIP di komputer sendiri,
menggunakan **Visual Studio Code** + ekstensi **Live Server**. Tidak perlu meng-upload
apa pun. Perlu koneksi internet saat membuka (untuk peta dasar & pustaka peta).

Perkiraan waktu: 5–10 menit.

---

## Yang perlu disiapkan
1. **Visual Studio Code** sudah terpasang. Kalau belum: unduh gratis di
   https://code.visualstudio.com lalu instal (klik Next sampai selesai).
2. File ZIP dashboard (yang Anda terima).
3. Koneksi internet.

---

## Langkah 1 — Ekstrak ZIP
1. Cari file ZIP di folder **Downloads** (atau tempat Anda menyimpannya).
2. **Klik kanan** file ZIP → **Extract All...** (Ekstrak Semua) → **Extract**.
3. Akan muncul sebuah folder berisi banyak file: `index.html`, `app.js`,
   `style.css`, `pangan.pmtiles`, dan lain-lain.

> Penting: ekstrak dulu. Jangan dijalankan dari dalam ZIP.

*(Screenshot: menu klik-kanan "Extract All" pada file ZIP.)*

---

## Langkah 2 — Buka folder di VS Code
1. Buka **Visual Studio Code**.
2. Menu **File → Open Folder...**
3. Pilih folder hasil ekstrak tadi (folder yang berisi `index.html`), lalu
   **Select Folder**.
4. Di panel kiri (Explorer) akan terlihat daftar file dashboard.

*(Screenshot: panel Explorer VS Code menampilkan index.html, app.js, dll.)*

---

## Langkah 3 — Pasang ekstensi Live Server (sekali saja)
1. Di sisi kiri VS Code, klik ikon **Extensions** (kotak-kotak bertumpuk),
   atau tekan **Ctrl+Shift+X**.
2. Di kotak pencarian ketik: **Live Server**
3. Pilih **Live Server** dari penerbit **Ritwick Dey** (ikon panah/antena,
   jutaan unduhan).
4. Klik **Install**. Tunggu sampai selesai.

*(Screenshot: hasil pencarian "Live Server", tombol Install.)*

---

## Langkah 4 — Jalankan dashboard
Pilih salah satu cara:

**Cara A:** Di panel Explorer, **klik kanan** file **`index.html`** →
**Open with Live Server**.

**Cara B:** Buka `index.html` (klik sekali), lalu klik tombol **Go Live**
di **pojok kanan-bawah** VS Code (di bilah status biru).

Browser akan terbuka otomatis di alamat seperti `http://127.0.0.1:5500/index.html`,
dan dashboard tampil.

*(Screenshot: menu klik-kanan "Open with Live Server" + tombol "Go Live".)*

---

## Langkah 5 — Selesai
Dashboard sekarang berjalan di komputer Anda. Anda bisa:
- Pilih **parameter** (Potensi, S1, S2, S3, N, Fungsi kawasan, Kombinasi komoditas)
  di panel kiri.
- Pilih tingkat wilayah (**Nasional / Provinsi / Kabupaten / Kecamatan**) di atas,
  lalu **klik wilayah** di peta untuk melihat **insight**-nya.

*(Screenshot: dashboard tampil penuh di browser.)*

Untuk menutup server: kembali ke VS Code, klik **Port: 5500** di pojok kanan-bawah,
atau tutup VS Code.

---

## Kalau ada masalah
- **Peta kosong / polygon tidak muncul:** pastikan dibuka lewat **Live Server**
  (alamat `http://127.0.0.1:...`), BUKAN klik-dua-kali file (`file://...`).
  Pastikan juga internet aktif (basemap dimuat dari web).
- **Tombol "Go Live" tidak ada:** ekstensi Live Server belum terpasang
  (ulangi Langkah 3), lalu tutup-buka VS Code.
- **Masih gagal:** kabari pembuat dashboard.

Versi online (tanpa instal): 
https://bungakertas-py.github.io/Dashboard-Analisis-Kesesuaian-Lahan-Pangan/
