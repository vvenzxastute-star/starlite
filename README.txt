STARLITE - panduan pasang (±10 menit)

1) Buat project di https://console.firebase.google.com (gratis, paket Spark).
2) Build > Authentication > Get started > aktifkan "Email/Password".
3) Build > Firestore Database > Create database (mode produksi), lalu tab Rules:
   tempel isi file firestore.rules > Publish.
4) (Opsional, untuk upload VIDEO) Build > Storage > Get started
   (Firebase meminta paket Blaze), tab Rules: tempel isi storage.rules > Publish.
   Tanpa Storage, foto tetap bisa (disimpan kecil di Firestore), video tidak.
5) Project settings > Your apps > tambah Web app (</>) > salin firebaseConfig,
   lalu isi objek FBC di index.html (dekat bagian atas script).
6) Authentication > Settings > Authorized domains: tambahkan domain hosting kamu.
7) Hosting: unggah semua file ini ke Firebase Hosting (firebase deploy), Netlify,
   Vercel, atau GitHub Pages. Harus HTTPS agar kamera & PWA berfungsi.
8) PENTING: buka aplikasi dan DAFTAR PERTAMA KALI dengan username  starlite_owner
   (sandi bebas, misalnya sandi yang kamu mau). Akun pertama itu otomatis jadi OWNER
   (centang biru + Owner Panel). Lakukan ini SEBELUM membagikan link ke orang lain.
9) Pasang di HP: buka di Chrome > menu > "Tambahkan ke layar utama" (PWA).
   Untuk APK asli: bungkus URL hosting dengan PWABuilder (pwabuilder.com) atau Bubblewrap.

Catatan: live memakai WebRTC (STUN Google). Di beberapa jaringan seluler ketat
(CGNAT) sambungan bisa gagal tanpa server TURN.
