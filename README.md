# 🐷 PisSaya

Aplikasi pencatat keuangan pribadi dengan maskot Pis. Tema hijau uang dan hitam. Berjalan langsung di browser HP, tanpa server dan tanpa biaya.

**Fitur:** catat pemasukan dan pengeluaran (lewat form atau chat keyword), diagram pie, grafik tren garis/area (arus dan saldo), dompet terpisah (cicilan, bekal, paket, uang dingin), atur saldo, jatah harian/mingguan/bulanan, budget per kategori, target tabungan, riwayat, recap bulanan, dan cadangan data.

---

## Tutorial: pasang di GitHub Pages (gratis)

Kamu butuh **semua file** di folder ini: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, dan `README.md`. Nama file harus persis begitu, huruf kecil semua. File selain `index.html` wajib ada supaya aplikasi bisa diinstal.

### Langkah 1. Buat akun GitHub
1. Buka https://github.com/signup
2. Isi email, password, dan username. Catat usernamemu, nanti dipakai di link aplikasi.
3. Verifikasi email lalu masuk.

### Langkah 2. Buat repository
1. Di pojok kanan atas, tekan **+** lalu pilih **New repository**.
2. **Repository name:** isi `pissaya`.
3. Pilih **Public**. GitHub Pages gratis hanya untuk repository publik.
4. Jangan centang "Add a README file", karena kita upload sendiri.
5. Tekan **Create repository**.

### Langkah 3. Upload file
1. Di halaman repository yang masih kosong, tekan link **uploading an existing file**.
2. Tarik semua file ke kotak upload. Di HP, tekan **choose your files** lalu pilih semua file sekaligus.
3. Tunggu sampai kedua file muncul di daftar.
4. Di bagian bawah, tekan **Commit changes**.

### Langkah 4. Aktifkan GitHub Pages
1. Buka tab **Settings** (menu paling kanan di repository).
2. Di menu kiri, pilih **Pages**.
3. Di **Build and deployment**, bagian **Source**, pilih **Deploy from a branch**.
4. Di **Branch**, pilih **main** dan folder **/ (root)**, lalu tekan **Save**.
5. Tunggu 1 sampai 3 menit, lalu refresh halaman Pages.

### Langkah 5. Buka aplikasimu
Linknya berbentuk:

```
https://USERNAME.github.io/pissaya/
```

Ganti `USERNAME` dengan username GitHub-mu. Kalau muncul halaman 404, tunggu beberapa menit lagi lalu refresh.

### Langkah 6. Pasang seperti aplikasi di HP
- **Android (Chrome):** buka linknya, tekan menu ⋮, pilih **Instal aplikasi** (Install app). Kalau hanya ada "Create shortcut" atau muncul "This app cannot be installed", lihat bagian Masalah umum di bawah.
- **iPhone (Safari):** buka linknya, tekan tombol **Bagikan**, pilih **Tambahkan ke Layar Utama**.

---

## Cara memperbarui aplikasi
1. Buka repository, klik file `index.html`.
2. Tekan ikon pensil (**Edit this file**), ganti isinya, lalu tekan **Commit changes**.
3. Atau upload file `index.html` baru dengan nama yang sama, GitHub akan menimpanya.
4. Tunggu 1 sampai 2 menit, lalu buka ulang aplikasinya.

## Penting: soal data
- Data tersimpan **di browser perangkatmu**, bukan di GitHub. Tidak ada orang lain yang bisa melihatnya, tapi tidak otomatis sinkron antar HP.
- Menghapus data situs, membersihkan cache, atau memakai mode incognito bisa menghilangkan data.
- Buat cadangan rutin: **Beranda → Pengaturan → Salin cadangan**, lalu tempel dan simpan di catatan. Untuk memulihkan, tempel di kolom yang sama dan tekan **Pulihkan**. Cara ini juga untuk memindahkan data ke HP lain.

## Perintah chat
| Perintah | Fungsi |
|---|---|
| `keluar 25rb kopi` | catat pengeluaran |
| `masuk 5jt gaji` | catat pemasukan |
| `saldo` / `saldo 1jt` | lihat / atur saldo |
| `rekap`, `jatah`, `bulanan` | ringkasan, sisa jatah, recap bulanan |
| `batas hari 100rb` | atur batas (hari / minggu / bulan) |
| `budget makan 1jt` | budget kategori per bulan |
| `target 10jt 6 bulan`, `nabung 500rb` | target dan tabungan |
| `dompet` | lihat uang bebas dan saldo tiap dompet |
| `isi paket 100rb` / `tarik paket 50rb` | pindah dana ke / dari dompet |
| `keluar 85rb paket @paket` | bayar dari dompet tertentu |
| `hapus` | batalkan catatan terakhir |

## Masalah umum
- **"This app cannot be installed" / tidak bisa diinstal:** pastikan `manifest.json`, `sw.js`, dan ketiga file `icon-*.png` sudah ada di repository, di folder yang sama dengan `index.html`. Setelah upload, tunggu 3 menit. Lalu di Chrome buka ⋮ → Info situs (ikon gembok) → Hapus data → buka ulang link, tunggu beberapa detik, dan cek menu ⋮ lagi. Hapus dulu shortcut lama di layar utama. Cek juga dengan membuka `LINK-KAMU/manifest.json` di browser: harus tampil teks JSON, bukan 404. Di dalam aplikasi, buka **Beranda → Pengaturan** untuk melihat status instal. Kalau semua OK tapi tetap gagal, penyebabnya HP atau browser (instal butuh Chrome dan Google Play Services). Pakai **Create shortcut** sebagai alternatif.
- **404 setelah Save:** tunggu 3 menit, pastikan repository **Public** dan file bernama `index.html`.
- **Tampilan tidak berubah setelah update:** tutup tab lalu buka lagi, atau refresh paksa.
- **Font terlihat beda:** font dimuat dari internet, jadi butuh koneksi saat pertama buka.
