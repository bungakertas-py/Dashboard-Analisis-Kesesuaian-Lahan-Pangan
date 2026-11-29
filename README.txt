DASHBOARD ANALISIS KESESUAIAN LAHAN PANGAN
Kementerian Kehutanan

== CARA MENJALANKAN DI KOMPUTER SENDIRI (ringkas) ==
1. Ekstrak SELURUH isi file ZIP ini ke satu folder.
2. Buka folder itu di Visual Studio Code:  File > Open Folder...
3. Pasang ekstensi "Live Server" (penerbit: Ritwick Dey) -- cukup sekali.
4. Klik kanan pada file index.html > "Open with Live Server".
   (atau klik tombol "Go Live" di pojok kanan-bawah VS Code)
5. Dashboard terbuka otomatis di browser pada alamat http://127.0.0.1:5500/

Langkah bergambar lengkap ada di file TUTORIAL.md.

== CATATAN PENTING ==
- Perlu koneksi INTERNET saat membuka: peta dasar (basemap) dan pustaka peta
  dimuat dari web. Data analisisnya (kesesuaian, batas wilayah) berjalan LOKAL
  dari folder ini, tidak diunggah ke mana pun.
- JANGAN membuka index.html dengan klik-dua-kali (akan jadi file:// dan peta
  tidak muncul). Harus lewat Live Server.
- Jika peta/polygon tidak muncul padahal sudah lewat Live Server, kabari pembuat.

Versi online (tanpa instal apa pun):
https://bungakertas-py.github.io/Dashboard-Analisis-Kesesuaian-Lahan-Pangan/
