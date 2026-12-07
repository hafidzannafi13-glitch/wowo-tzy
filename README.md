# Lughati MTs — Petualangan Bahasa Arab

Website pembelajaran Bahasa Arab untuk jenjang Madrasah Tsanawiyah (MTs), berfokus pada **Mufradat** dan **Hiwar/Muhadatsah**.

## Fitur
- Materi mufradat tematik: sekolah, keluarga, kegiatan harian, makanan.
- Hiwar: perkenalan, di kelas, perpustakaan, kantin, dan di rumah.
- Terjemahan, transliterasi, contoh kalimat, serta fitur pelafalan suara browser jika didukung.
- Latihan pilihan ganda dari materi.
- Game petualangan dengan 5 lokasi dan 15 tantangan edukatif. Misi dibuka secara berurutan; pemain memperoleh bintang jika menjawab seluruh tantangan misi dengan benar.
- Progres belajar tersimpan di localStorage.
- Tampilan responsif dan animasi CSS.
- PWA/service worker untuk penggunaan offline setelah kunjungan pertama melalui HTTPS/localhost.

## Menjalankan lokal
Service worker membutuhkan localhost atau HTTPS. Jalankan salah satu:
```bash
python -m http.server 8000
```
Buka `http://localhost:8000`.

Atau:
```bash
npx serve .
```

## Deploy ke GitHub dan Vercel
1. Ekstrak ZIP ini.
2. Unggah seluruh isi folder ke repository GitHub. Pastikan `index.html` ada di root repository.
3. Di Vercel pilih **Add New → Project**, lalu import repository tersebut.
4. Framework Preset: **Other**. Kosongkan Build Command dan Install Command. Output Directory: `./`.
5. Klik **Deploy**.

Tidak membutuhkan database, environment variables, framework, atau API eksternal.

## Mode offline
Buka website yang sudah di-host ketika online satu kali dan tunggu halaman selesai dimuat. Service worker akan menyimpan app shell. Setelah itu website dapat dibuka lagi tanpa internet dari browser/perangkat yang sama. PWA install membutuhkan HTTPS atau localhost.

## Pengembangan konten
Semua materi dan pertanyaan dapat diedit di `app.js`:
- `vocab`: kosakata dan contoh kalimat.
- `dialogs`: dialog hiwar.
- `quizBank`: soal latihan.
- `quests`: lokasi, cerita, dan tantangan petualangan.

Catatan: konten ini merupakan materi awal tingkat pemula MTs dan dapat disesuaikan dengan buku ajar/Kurikulum Madrasah yang digunakan sekolah.
