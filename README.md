# Group Guardian

**Rilis kumulatif: 0.50** — aplikasi web pendamping admin grup WhatsApp, dengan pencatatan dan peninjauan yang dilakukan manual.

## Fitur yang tersedia
- Dashboard ringkasan grup, pantauan manual, anggota yang perlu ditinjau, dan keputusan admin.
- Mengelola beberapa catatan grup, catatan grup, status pantauan, dan tautan undangan WhatsApp opsional.
- Mencatat anggota berdasarkan nama tampilan tanpa mewajibkan nomor telepon.
- Status manual: Aktif, Belum merespons, Hanya membaca, dan Keluar.
- Mencatat teguran, meminta tinjauan, menyetujui/menolak catatan, serta membuka kembali pengajuan.
- Pencarian, filter grup/status, dan riwayat aktivitas.
- Simpan otomatis di browser, ekspor/impor cadangan JSON.
- Tampilan responsif untuk ponsel dan dukungan PWA/offline setelah halaman termuat.

## Batasan integrasi WhatsApp
Aplikasi ini **tidak terhubung ke sesi WhatsApp**. Tombol “Hubungkan ke WA” membuka penjelasan, lalu tautan “Buka WhatsApp” hanya membuka WhatsApp. Aplikasi web ini tidak membaca isi pesan, tanda baca, daftar anggota, siapa yang keluar, atau siapa yang membaca pesan secara otomatis. Tidak ada QR pairing, OTP, atau PIN yang diminta.

Status anggota, anggota keluar, dan teguran harus dicatat admin berdasarkan pengamatan. “Setujui catatan” hanya menyimpan keputusan internal di Group Guardian; aplikasi tidak memblokir atau mengeluarkan anggota dari WhatsApp. Gunakan catatan secukupnya dan jangan menyimpan informasi pribadi sensitif.

## Penyimpanan dan privasi
Semua data disimpan di penyimpanan lokal browser pada perangkat yang sedang digunakan. Tidak ada server, akun/admin login, sinkronisasi cloud, atau berbagi data antarperangkat. Orang lain yang dapat membuka browser/perangkat yang sama bisa mengubah data. Ekspor cadangan secara berkala. Menghapus data browser dapat menghapus catatan aplikasi.

## Memasang pada Android
1. Buka situs Group Guardian melalui alamat HTTPS GitHub Pages.
2. Tunggu halaman selesai dimuat setidaknya sekali agar cache offline terisi.
3. Buka menu Chrome (⋮), lalu pilih **Tambahkan ke layar utama** atau **Instal aplikasi** jika tersedia.
4. Setelah terpasang, aplikasi dapat dibuka dari layar utama. Fitur offline bergantung pada keberhasilan cache halaman sebelumnya.

## GitHub Pages
Pada pengaturan repository: Settings → Pages → Build and deployment → Source: **GitHub Actions**. Workflow di folder .github/workflows akan menerbitkan situs saat ada perubahan pada branch main.

## File utama
- index.html — aplikasi.
- manifest.webmanifest — metadata aplikasi web yang dapat dipasang.
- sw.js — cache dasar untuk penggunaan offline.
- icon.svg — ikon aplikasi.
- .github/workflows/pages.yml — deployment GitHub Pages.
