KALENDAR PLANNER SEKOLAH - PROTOTIP 1.0

Identiti contoh:
- Sekolah: SEKOLAH KEBANGSAAN BUKIT JEROK
- Logo: logo-skbj.jpg (imej asal yang dibekalkan)

Fail:
- index.html: antaramuka aplikasi
- app.js: fungsi aplikasi dan Google Drive
- manifest.webmanifest: tetapan pemasangan PWA
- sw.js: cache asas untuk penggunaan luar talian
- icon.svg: ikon aplikasi

CARA UJI:
Aplikasi PWA perlu dijalankan melalui hosting HTTPS (contohnya GitHub Pages). Buka URL hosting menggunakan Chrome Android atau Safari iPhone dan pilih Add to Home Screen / Tambah ke Skrin Utama.

GOOGLE DRIVE:
Sambungan Google Drive memerlukan Google OAuth Client ID. Dalam Google Cloud Console:
1. Cipta projek dan aktifkan Google Drive API.
2. Konfigurasi OAuth consent screen.
3. Cipta OAuth Client ID jenis Web application.
4. Tambah domain hosting dalam Authorized JavaScript origins.
5. Salin Client ID dan gantikan nilai GOOGLE_CLIENT_ID dalam app.js.
6. Deploy semula melalui HTTPS.

Nota: Prototaip ini menyimpan data pada peranti menggunakan localStorage. Google Drive appDataFolder hanya menyimpan fail sandaran tersembunyi khusus untuk aplikasi. Sambungan memerlukan kebenaran pengguna. Sandaran automatik berjadual/berterusan memerlukan sesi akses Google yang masih sah; prototaip ini menyediakan sandaran apabila pengguna menekan butang atau menyambungkan akaun.
