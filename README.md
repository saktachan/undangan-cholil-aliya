# Undangan Pernikahan Digital — Cholil & Aliya (24 Januari 2027)

Paket proyek ini sudah lengkap (HTML/CSS/JS, musik latar `music.mp3`, thumbnail `preview.jpg`, Google Maps, DANA Wedding Gift, dan RSVP otomatis ke WhatsApp) sehingga langsung siap di-upload ke GitHub dan dihubungkan ke Firebase Hosting.

## Isi Paket
```text
undangan-cholil-aliya/
├── public/
│   ├── index.html      # Halaman undangan lengkap + generator link (?buatlink=1)
│   ├── music.mp3       # Musik latar siap putar
│   └── preview.jpg     # Gambar thumbnail preview undangan
├── firebase.json       # Konfigurasi Firebase Hosting
├── .firebaserc         # Project ID default (otomatis terbarui saat firebase init)
├── .gitignore
└── README.md
```

## Cara Deploy ke Firebase Hosting + GitHub
1. Upload seluruh isi folder `undangan-cholil-aliya` ke repository GitHub kamu.
2. Buat project baru di [Firebase Console](https://console.firebase.google.com/).
3. Di terminal (di dalam folder proyek):
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting
   ```
   - Pilih project Firebase kamu
   - Public directory: `public`
   - Single-page app: `N`
   - Automatic builds & deploys with GitHub: `y` (build script: `N`, branch: `main`)
   - Overwrite `public/index.html`: `N`
4. Push perubahan ke GitHub:
   ```bash
   git add .
   git commit -m "Deploy undangan Cholil & Aliya"
   git push origin main
   ```

## Cara Membuat Link untuk Banyak Teman Sekaligus
Buka alamat undangan kamu dengan tambahan `?buatlink=1` di belakangnya, contoh:
`https://nama-project.web.app/?buatlink=1`

Tempel daftar nama teman (1 nama per baris), klik **Buat Daftar Link Tamu**, lalu klik **Kirim WhatsApp** atau **Salin Pesan + Link**.
