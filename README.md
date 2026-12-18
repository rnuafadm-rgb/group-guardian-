# Group Guardian

**Versi antarmuka: 0.50**

Dashboard web untuk pencatatan grup, anggota, status aktivitas, teguran, daftar pantau internal, persetujuan admin, dan riwayat.

## Fitur yang tersedia
- Membuat beberapa catatan grup dan mengaktifkan / menghentikan pantauan manual per grup.
- Mencatat anggota untuk setiap grup.
- Menandai status anggota: Aktif, Belum merespons, Hanya membaca, atau Keluar.
- Mencatat teguran dan riwayat perubahan.
- Membuat pengajuan tinjauan otomatis saat status anggota bukan Aktif.
- Menyetujui atau menolak pengajuan ke daftar pantau internal.
- Ekspor dan impor cadangan JSON.

## Batasan penting
Aplikasi ini **belum terhubung ke WhatsApp**. Tombol "Hubungkan ke WA" hanya menampilkan keterangan integrasi. Aplikasi web pihak ketiga biasa tidak memiliki akses resmi ke grup WhatsApp pribadi untuk membaca anggota, tanda baca, atau mendeteksi anggota yang keluar secara otomatis. Jangan meminta atau memasukkan OTP, PIN, maupun QR WhatsApp ke aplikasi ini.

Status respons, anggota keluar, dan teguran harus dicatat oleh admin berdasarkan pengamatan. Persetujuan hanya mengubah daftar pantau internal aplikasi; tidak mengeluarkan atau memblokir anggota di WhatsApp.

Data disimpan di `localStorage` browser pada perangkat yang sedang dipakai. Tidak ada server, akun admin, autentikasi, sinkronisasi antarpengguna, atau penyimpanan cloud. Siapa pun yang membuka browser/perangkat yang sama dapat mengubah data. Jangan mencatat nomor telepon, informasi rahasia, atau data pribadi sensitif.

## Mengaktifkan situs GitHub Pages
1. Buka tab **Settings** pada repository.
2. Pilih **Pages**.
3. Pada **Build and deployment → Source**, pilih **GitHub Actions**.
4. Buka tab **Actions** dan periksa workflow **Deploy Group Guardian to GitHub Pages**.
5. Setelah deployment berhasil, tautan situs akan tampil di pengaturan **Pages**.

Workflow otomatis mencoba menerbitkan situs setiap ada perubahan pada cabang `main`. GitHub Pages harus diaktifkan untuk repository terlebih dahulu.

## Struktur
- `index.html` — aplikasi web.
- `.github/workflows/pages.yml` — deployment GitHub Pages.
- `.nojekyll` — menonaktifkan pemrosesan Jekyll untuk situs statis.
