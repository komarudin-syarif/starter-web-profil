# Starter Web Profil

Kerangka untuk membangun **web profil pribadi** langkah demi langkah: HTML, CSS, JavaScript, PHP, dan (jalur lanjut) MySQL.
Repo ini **bukan jawaban jadi**. Isinya hanya kerangka kosong. Halaman, isi, warna, dan proyek di dalamnya harus milikmu sendiri.

**Tanda tingkat**
- 🟢 **Wajib**: dikerjakan semua peserta.
- 🔵 **Lanjut**: untuk yang sudah selesai bagian wajib dan ingin lebih jauh (mis. database).

**Format setiap langkah**
- **Tujuan**: apa yang dicapai, satu kalimat.
- **Lakukan**: perintah atau kode, siap salin.
- **Cek berhasil**: apa yang harus terlihat.
- **Kalau macet**: penyebab umum dan solusinya.
- **Commit**: contoh pesan commit.

> **Aturan memakai AI.** Kode kamu tulis dan jelaskan sendiri. AI boleh dipakai untuk **bertanya** ("kenapa ini error?",
> "apa beda flex dan grid?"), bukan untuk menuliskan halamanmu. Setiap sesi punya satu "Prompt tanya AI" sebagai contoh.

> **Kenapa riwayat commit penting.** Pemeriksa melihat riwayat commit di repo-mu: langkah demi langkah, dengan pesan yang
> jelas, dari kerangka sampai jadi. Repo yang isinya sama persis dengan templat ini tidak menunjukkan apa pun tentang
> kemampuanmu. Karena itu setiap sesi punya langkah **Personalisasi wajib**.

## Daftar isi
- [Persiapan dan Standar Karya](#persiapan-dan-standar-karya)
- [Langkah 0: Repo pertamamu](#langkah-0-repo-pertamamu)
- [Sesi 1: Halaman dan tata letak](#sesi-1-halaman-dan-tata-letak)
- [Sesi 2: Formulir dan validasi](#sesi-2-formulir-dan-validasi)
- [Jeda: tugas mandiri](#jeda-tugas-mandiri)
- [Sesi 3: Interaksi halaman](#sesi-3-interaksi-halaman)
- [Sesi 4: Penyelesaian dan pengajuan bukti](#sesi-4-penyelesaian-dan-pengajuan-bukti)
- [Lampiran](#lampiran)
- [Kelas yang memakai](#kelas-yang-memakai)

---

## Persiapan dan Standar Karya

🟢 **Tujuan:** semua alat siap di laptopmu sebelum Sesi 1, dan tautan untuk Standar Karya sudah terkumpul.

**Lakukan**
1. Buat akun GitHub di https://github.com/signup (pakai email yang aktif).
2. Pasang:
   - **VS Code**: https://code.visualstudio.com/
   - **Git**: https://git-scm.com/downloads (Windows: biarkan semua pilihan bawaan).
   - **XAMPP** (berisi PHP + MySQL): https://www.apachefriends.org/
3. Kenalkan dirimu ke Git (sekali saja, **wajib sebelum commit pertama**; tanpa ini commit ditolak atau tercatat atas nama yang salah):
   ```bash
   git config --global user.name "Nama Kamu"
   git config --global user.email "email-github-kamu@contoh.com"
   ```
4. Lanjut ke [Langkah 0](#langkah-0-repo-pertamamu). Laptop bermasalah? Pakai [jalur tanpa instal](#jalur-tanpa-instal-kalau-laptopmu-bermasalah-di-hari-pertama).
5. Siapkan tiga tautan untuk **Standar Karya** di BuktiKarya (diisi sesudah akunmu aktif):
   - tautan repo GitHub dari Langkah 0;
   - tautan profil LinkedIn (atau profil profesional lain yang bisa dibuka publik);
   - tautan satu artikel atau tulisanmu. Belum punya? Pakai [kerangka artikel](#ide-artikel-yang-saya-bangun-di-sesi-12) sesudah Sesi 2.

**Cek berhasil**
```bash
git --version
git config --global user.name
php -v
```
`git --version` dan `php -v` menampilkan nomor versi; `git config --global user.name` menampilkan namamu. Di XAMPP Control Panel, tombol **Start** untuk Apache dan MySQL membuat keduanya hijau.

**Kalau macet**
- *`php` tidak dikenali di terminal*: folder PHP belum ada di PATH. Di Windows, tambahkan `C:\xampp\php` ke PATH, atau jalankan PHP lewat XAMPP Shell.
- *Apache tidak mau Start (port 80 dipakai)*: aplikasi lain memakai port 80 (mis. Skype, IIS). Tutup aplikasi itu, atau ubah port Apache ke 8080 di **Config → httpd.conf**.
- *Instalasi XAMPP diblokir antivirus*: izinkan sementara, atau pasang ke `C:\xampp` (bukan `Program Files`).

---

## Langkah 0: Repo pertamamu

🟢 **Prasyarat:** bagian [Persiapan](#persiapan-dan-standar-karya) selesai, termasuk `git config`.

🟢 **Tujuan:** punya repo GitHub sendiri yang berisi kerangka ini, dengan namamu di dalamnya, dalam 15 menit.

**Lakukan**
1. Masuk ke GitHub. Di halaman repo ini, klik tombol hijau **Use this template** → **Create a new repository**.
2. Isi **Repository name**: `web-profil-<namapanggilan>`, huruf kecil tanpa spasi. Contoh: `web-profil-rina`.
3. Pilih **Public**, lalu klik **Create repository**.
4. Salin alamat repo barumu (tombol hijau **Code** → HTTPS), lalu di terminal:
   ```bash
   cd Documents
   git clone https://github.com/<username>/web-profil-<namapanggilan>.git
   cd web-profil-<namapanggilan>
   code .
   ```
5. Buka `index.html`. Ganti isi `<title>` dengan namamu, mis. `Profil Rina — Web Developer`.
6. Di `<section id="tentang">`, tulis 2–3 kalimat tentang dirimu (bukan menyalin contoh).

**Cek berhasil**
- Di GitHub, repo `web-profil-<namapanggilan>` ada di akunmu dan berlabel "generated from ... starter-web-profil".
- Saat `index.html` dibuka di browser, judul tab berisi namamu.

**Kalau macet**
- *`git` tidak dikenali*: Git belum terpasang atau terminal belum dibuka ulang sesudah instalasi. Pasang Git (lihat Persiapan), tutup lalu buka lagi terminal.
- *Diminta login saat `git push`*: GitHub tidak menerima kata sandi akun untuk push. Gunakan login lewat browser yang muncul (Git Credential Manager), atau buat *personal access token*.
- *Tombol "Use this template" tidak ada*: kamu belum login GitHub, atau sedang membuka repo hasil fork orang lain. Buka repo templat aslinya.

**Commit**
```bash
git add index.html
git commit -m "Langkah 0: judul dan bagian tentang saya"
git push
```

### Jalur tanpa instal (kalau laptopmu bermasalah di hari pertama)

🟢 **Tujuan:** tetap bisa mulai dan membuat commit pertama walau VS Code, Git, atau XAMPP belum terpasang.

**Lakukan**
1. Kerjakan langkah 1–3 di atas (Use this template → nama repo → Create).
2. Buka repo barumu di GitHub, lalu tekan tombol **`.`** (titik) di keyboard. Editor **github.dev** terbuka di browser.
   (Atau ganti `github.com` di alamat menjadi `github.dev`.)
3. Klik `index.html` di panel kiri. Ganti `<title>` dan isi `<section id="tentang">` seperti langkah 5–6.
4. Klik ikon **Source Control** (ikon cabang di panel kiri), tulis pesan commit, lalu klik **Commit & Push**.

**Cek berhasil:** kembali ke `github.com/<username>/web-profil-<namapanggilan>`. Di bagian atas daftar berkas, commit terakhir
berisi pesanmu.

**Kalau macet**
- *Tombol titik tidak membuka apa pun*: kursor sedang berada di kotak isian. Klik bagian kosong halaman dulu, lalu tekan `.`.
- *Tombol Commit abu-abu*: belum ada perubahan yang disimpan. Tekan Ctrl+S di berkas yang diubah.
- *Tidak bisa melihat hasil halaman*: github.dev tidak menjalankan PHP dan tidak punya pratinjau. Untuk Sesi 1 cukup;
  lihat hasilnya sesudah GitHub Pages aktif (Sesi 4) atau sesudah alat terpasang.

> Jalur ini hanya untuk hari pertama. **Pasang alat di bagian Persiapan secepatnya**: mulai Sesi 2 kamu butuh PHP (XAMPP)
> di laptopmu. Sesudah alat terpasang, `git clone` repo-mu (langkah 4) dan lanjutkan dari laptop.

> **Repo inilah yang kamu tautkan di Standar Karya BuktiKarya, kolom GitHub.** Tidak perlu memikirkan proyek lain dulu.

---

## Sesi 1: Halaman dan tata letak

Rujukan belajar unit: J.620100.005.01, J.620100.015.01, J.620100.016.01 (lihat [Lampiran](#unit-skkni--bagian-proyek)).

### 1.1 🟢 Kerangka HTML semantik

**Tujuan:** halaman profil punya struktur yang jelas memakai elemen yang sesuai maknanya.

**Lakukan** — isi `index.html` di dalam elemen yang sudah ada. Contoh pola (tulis isinya sendiri):
```html
<header>
  <h1>Nama Kamu</h1>
  <nav>
    <ul>
      <li><a href="#tentang">Tentang</a></li>
      <li><a href="#keahlian">Keahlian</a></li>
      <li><a href="#proyek">Proyek</a></li>
      <li><a href="#kontak">Kontak</a></li>
    </ul>
  </nav>
</header>

<section id="keahlian">
  <h2>Keahlian</h2>
  <ul>
    <li>HTML</li>
    <!-- tambahkan keahlianmu sendiri -->
  </ul>
</section>
```
Aturan:
- Satu `<h1>` saja di seluruh halaman (namamu). Judul bagian memakai `<h2>`.
- Pakai `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` sesuai fungsinya, bukan `<div>` untuk semuanya.
- Setiap `<img>` wajib punya `alt` yang menjelaskan gambarnya.

**Cek berhasil**
- Buka `index.html` di browser: semua bagian tampil berurutan, klik menu "Kontak" melompat ke bagian kontak.
- Klik kanan → **Inspect**: tidak ada tanda merah di tab Console.

**Kalau macet**
- *Menu tidak melompat*: `href="#kontak"` harus sama persis dengan `id="kontak"` (huruf kecil, tanpa spasi).
- *Halaman kosong*: ada tag yang belum ditutup. Di VS Code, cari garis merah atau pakai **Format Document** (Shift+Alt+F) untuk melihat struktur.
- *Karakter aneh (Ã©)*: baris `<meta charset="UTF-8">` terhapus. Kembalikan di dalam `<head>`.

**Commit**
```bash
git add index.html
git commit -m "Sesi 1: kerangka HTML semantik header, tentang, keahlian, proyek, kontak"
git push
```

### 1.2 🟢 Tampilan dengan CSS terpisah

**Tujuan:** tampilan diatur di `css/style.css`, bukan di dalam HTML.

**Lakukan** — di `css/style.css`, bagian 1:
```css
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  color: #222;
}

section {
  padding: 2rem 1rem;
  max-width: 900px;
  margin: 0 auto;
}
```
Jangan memakai atribut `style="..."` di HTML. Semua aturan tampilan masuk ke berkas CSS.

**Cek berhasil:** sesudah disimpan dan browser di-refresh (Ctrl+F5), huruf dan jarak berubah.

**Kalau macet**
- *CSS tidak berpengaruh*: periksa `<link rel="stylesheet" href="css/style.css">` di `<head>`, nama folder `css` dan berkas `style.css` (huruf kecil).
- *Perubahan tidak muncul*: browser memakai salinan lama. Tekan Ctrl+F5.
- *Hanya sebagian yang berubah*: ada aturan yang salah ketik (kurang `;` atau `}`). Lihat garis merah di VS Code.

**Commit:** `git commit -am "Sesi 1: gaya dasar di css/style.css"`

### 1.3 🟢 Header dan navigasi dengan flexbox

**Tujuan:** nama dan menu berada dalam satu baris yang rapi.

**Lakukan** — bagian 2 `style.css`:
```css
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  padding: 1rem;
}

nav ul {
  display: flex;
  gap: 1rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

**Cek berhasil:** nama di kiri, menu berjajar di kanan, tanpa titik daftar.

**Kalau macet**
- *Menu tetap menurun ke bawah*: `display: flex` dipasang di `nav`, bukan di `nav ul`. Flexbox berlaku untuk anak langsung elemen yang diberi `display: flex`.
- *Masih ada titik di depan menu*: tambahkan `list-style: none` pada `nav ul`.
- *Semua menempel*: tambahkan `gap`.

**Commit:** `git commit -am "Sesi 1: header dan navigasi flexbox"`

### 1.4 🟢 Responsif untuk HP

**Tujuan:** halaman tetap enak dibaca di layar selebar HP.

**Lakukan** — bagian 4 `style.css`:
```css
@media (max-width: 600px) {
  header {
    flex-direction: column;
    align-items: flex-start;
  }
  nav ul {
    flex-direction: column;
    gap: 0.5rem;
  }
}
```

**Cek berhasil:** Inspect → ikon HP/tablet (Toggle device toolbar) → pilih ukuran HP. Menu tersusun ke bawah, tidak ada teks yang terpotong, tidak ada geser ke samping.

**Kalau macet**
- *Tampilan HP sama dengan laptop*: baris `<meta name="viewport" ...>` di `<head>` hilang.
- *Ada geser ke samping*: gambar terlalu lebar. Tambahkan `img { max-width: 100%; height: auto; }`.
- *Aturan `@media` tidak jalan*: kurung kurawal `{ }` milik `@media` belum ditutup.

**Commit:** `git commit -am "Sesi 1: tampilan responsif untuk HP"`

### 1.5 🟢 Rapi: folder, nama, indentasi

**Tujuan:** orang lain bisa membaca kode dan folder-mu dengan mudah.

**Lakukan**
- Nama berkas dan folder huruf kecil, tanpa spasi (`foto-profil.jpg`, bukan `Foto Profil.JPG`).
- Gambar masuk folder `img/` (buat sendiri). CSS hanya di `css/`, JavaScript hanya di `js/`.
- Indentasi konsisten 2 spasi. Di VS Code: **Format Document** (Shift+Alt+F).
- Beri komentar singkat pada bagian CSS yang tidak langsung jelas.

**Cek berhasil:** di GitHub, daftar berkas repo-mu rapi dan semua tautan gambar tampil.

**Kalau macet**
- *Gambar tidak muncul di GitHub Pages tetapi muncul di laptop*: huruf besar-kecil nama berkas berbeda (`Foto.jpg` vs `foto.jpg`). Server membedakan keduanya.
- *Format Document tidak bekerja*: pilih bahasa berkas di pojok kanan bawah VS Code (HTML/CSS).

**Commit:** `git commit -am "Sesi 1: rapikan struktur folder dan indentasi"`

### 1.6 🟢 Personalisasi wajib

**Tujuan:** halaman ini jelas milikmu, bukan salinan templat.

**Lakukan**
- Isi **Tentang saya**, **Keahlian**, dan minimal satu **Proyek** dengan data dirimu sendiri.
- Pilih **warna utama** dan **font** sendiri (ubah di `style.css`), lalu catat alasannya dalam satu komentar CSS.
- Tambahkan satu foto atau ilustrasi milikmu (atau gambar berlisensi bebas, sebutkan sumbernya).

**Cek berhasil:** jika halamanmu disandingkan dengan halaman teman, keduanya jelas berbeda isi dan tampilannya.

**Commit:** `git commit -am "Sesi 1: personalisasi isi, warna, dan font"`

### Prompt tanya AI (Sesi 1)
> "Saya membuat header dengan `display: flex` di `nav`, tetapi menu tetap tersusun ke bawah. Ini kode CSS saya: [tempel
> kode]. Tolong jelaskan **kenapa** ini terjadi tanpa menuliskan ulang kode saya."

### Daftar periksa Sesi 1
- [ ] Satu `<h1>`, judul bagian `<h2>`, elemen semantik dipakai sesuai fungsi
- [ ] Semua gambar punya `alt`
- [ ] CSS hanya di `css/style.css` (tanpa `style="..."`)
- [ ] Header dan menu memakai flexbox
- [ ] Tampilan HP rapi (diuji di Toggle device toolbar)
- [ ] Nama berkas huruf kecil tanpa spasi, indentasi rapi
- [ ] Isi, warna, dan font milik sendiri
- [ ] Minimal 5 commit dengan pesan yang jelas, sudah di-push

### Kirim Tugas Mingguan Pertemuan 1
Salin tautan commit terakhirmu (GitHub → **Commits** → klik commit → salin alamatnya), lalu tulis 2–3 kalimat refleksi: apa yang
berhasil, apa yang macet, apa yang akan dicoba berikutnya.

---

## Sesi 2: Formulir dan validasi

Rujukan belajar unit: J.620100.005.01, J.620100.010.01, J.620100.017.02 (lihat [Lampiran](#unit-skkni--bagian-proyek)).

Mulai sesi ini kamu membutuhkan **PHP**. Jalankan XAMPP (Apache **Start**), lalu pindahkan atau clone repo-mu ke
`C:\xampp\htdocs\` supaya bisa dibuka di `http://localhost/web-profil-<namapanggilan>/`.

### 2.1 🟢 Formulir kontak dengan label

**Tujuan:** formulir kontak yang jelas: setiap isian punya label dan jenis input yang tepat.

**Lakukan** — di `<section id="kontak">`:
```html
<h2>Kontak</h2>
<form id="form-kontak" action="proses.php" method="post" novalidate>
  <label for="nama">Nama</label>
  <input type="text" id="nama" name="nama" required minlength="2" maxlength="80">

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="pesan">Pesan</label>
  <textarea id="pesan" name="pesan" required minlength="10" maxlength="1000"></textarea>

  <p id="pesan-galat" role="alert"></p>
  <button type="submit">Kirim</button>
</form>
```
- `for` pada `<label>` harus sama dengan `id` pada input. Dengan begitu, klik label memindahkan kursor ke isian.
- `name` adalah nama yang diterima PHP. `id` dipakai label dan JavaScript.
- `novalidate` mematikan pesan bawaan browser supaya pesan validasi datang dari JavaScript-mu (2.2). Atribut `required`,
  `minlength`, dan `type="email"` tetap dipakai sebagai aturan.

**Cek berhasil:** buka `http://localhost/web-profil-<namapanggilan>/`. Klik tulisan "Email": kursor pindah ke kotak email.

**Kalau macet**
- *Halaman `localhost` tidak terbuka*: Apache belum Start di XAMPP, atau folder repo tidak berada di dalam `htdocs`.
- *Klik label tidak memindahkan kursor*: `for="..."` dan `id="..."` berbeda ejaan.
- *Formulir tampil berantakan*: label dan input berjajar. Di CSS, beri `label { display: block; margin-top: 1rem; }`
  dan `input, textarea { width: 100%; }`.

**Commit:** `git commit -am "Sesi 2: formulir kontak dengan label dan jenis input"`

### 2.2 🟢 Validasi di browser dengan JavaScript

**Tujuan:** pengguna mendapat pesan yang jelas sebelum data dikirim.

**Lakukan** — di `js/app.js`:
```js
const form = document.getElementById("form-kontak");
const galat = document.getElementById("pesan-galat");

function periksa(data) {
  const salah = [];
  if (data.nama.trim().length < 2) salah.push("Nama minimal 2 huruf.");
  if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(data.email)) salah.push("Format email belum benar.");
  if (data.pesan.trim().length < 10) salah.push("Pesan minimal 10 huruf.");
  return salah;
}

form.addEventListener("submit", (event) => {
  const data = {
    nama: form.nama.value,
    email: form.email.value,
    pesan: form.pesan.value,
  };
  const salah = periksa(data);
  if (salah.length > 0) {
    event.preventDefault();          // batalkan pengiriman
    galat.textContent = salah.join(" ");
  } else {
    galat.textContent = "";
  }
});
```
Tulis sendiri pesan galatnya dengan bahasamu. Jangan hanya "Error".

**Cek berhasil**
- Klik **Kirim** dengan isian kosong: muncul pesan, halaman tidak berpindah.
- Isi dengan benar: halaman berpindah ke `proses.php` (masih kosong; diisi di 2.3).

**Kalau macet**
- *Tidak terjadi apa pun saat Kirim*: buka Inspect → **Console**. Pesan merah seperti `form is null` berarti
  `id="form-kontak"` di HTML berbeda dengan yang dicari di JavaScript.
- *Pesan muncul tetapi halaman tetap berpindah*: `event.preventDefault()` tidak terpanggil, biasanya karena salah ketik
  nama fungsi atau kurung.
- *Perubahan `app.js` tidak berpengaruh*: tekan Ctrl+F5, dan pastikan `<script src="js/app.js">` ada sebelum `</body>`.

**Commit:** `git commit -am "Sesi 2: validasi formulir di sisi klien"`

### 2.3 🟢 `proses.php`: terima, validasi ulang, simpan ke berkas

**Tujuan:** server memeriksa ulang data dan menyimpannya ke `data/pesan.json`.

**Lakukan** — di `proses.php`:
```php
<?php
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    http_response_code(405);
    exit('Halaman ini hanya menerima kiriman formulir.');
}

$nama  = trim($_POST['nama']  ?? '');
$email = trim($_POST['email'] ?? '');
$pesan = trim($_POST['pesan'] ?? '');

$salah = [];
if (mb_strlen($nama) < 2)                        $salah[] = 'Nama minimal 2 huruf.';
if (!filter_var($email, FILTER_VALIDATE_EMAIL))   $salah[] = 'Format email belum benar.';
if (mb_strlen($pesan) < 10)                      $salah[] = 'Pesan minimal 10 huruf.';

$berkas = __DIR__ . '/data/pesan.json';
if (!$salah) {
    $semua = file_exists($berkas) ? json_decode(file_get_contents($berkas), true) : [];
    $semua[] = ['nama' => $nama, 'email' => $email, 'pesan' => $pesan, 'waktu' => date('c')];
    file_put_contents($berkas, json_encode($semua, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE), LOCK_EX);
}
?>
<!DOCTYPE html>
<html lang="id">
<head><meta charset="UTF-8"><title>Pesan</title><link rel="stylesheet" href="css/style.css"></head>
<body>
<main>
  <?php if ($salah): ?>
    <h1>Pesan belum terkirim</h1>
    <ul><?php foreach ($salah as $s): ?><li><?= htmlspecialchars($s) ?></li><?php endforeach; ?></ul>
  <?php else: ?>
    <h1>Terima kasih, <?= htmlspecialchars($nama) ?></h1>
    <p>Pesanmu sudah disimpan.</p>
  <?php endif; ?>
  <p><a href="index.html#kontak">Kembali</a></p>
</main>
</body>
</html>
```
Kenapa validasi dua kali? JavaScript bisa dimatikan atau dilewati. Hanya pemeriksaan di server yang bisa dipercaya.
`htmlspecialchars` mencegah isian berisi kode HTML ikut dijalankan di halaman.

**Cek berhasil**
- Kirim formulir yang benar: tampil "Terima kasih, <nama>", dan berkas `data/pesan.json` muncul berisi pesanmu.
- Uji server tanpa JavaScript: hapus sementara `novalidate`, matikan JavaScript (Inspect → ⋮ → Settings → Disable
  JavaScript), kirim isian salah. PHP tetap menolak dengan daftar galat.

**Kalau macet**
- *Browser menampilkan isi kode PHP*: halaman dibuka sebagai berkas (`file:///...`), bukan lewat `http://localhost/...`.
- *`Permission denied` saat menyimpan*: folder `data/` tidak bisa ditulis. Pastikan folder ada (ada `.gitkeep`) dan
  tidak dibuka sebagai read-only.
- *`Call to undefined function mb_strlen()`*: ekstensi `mbstring` mati. Di XAMPP: Config → php.ini → hapus `;` di depan
  `extension=mbstring`, lalu Restart Apache.

**Commit**
```bash
git add proses.php
git commit -m "Sesi 2: proses.php memvalidasi ulang dan menyimpan ke data/pesan.json"
```
> **Jangan commit `data/pesan.json`** berisi pesan orang lain. Tambahkan berkas `.gitignore` berisi baris `data/pesan.json`.
> Commit `.gitignore`-nya: `git add .gitignore && git commit -m "Sesi 2: abaikan data pesan"`.

### 2.4 🟢 Personalisasi wajib

**Tujuan:** formulir dan pesan sesuai dirimu.

**Lakukan**
- Tambahkan satu isian milikmu sendiri yang masuk akal untuk web profilmu (mis. "Keperluan" berupa `<select>`:
  kerja sama, pertanyaan, lainnya). Validasi isian itu di JavaScript **dan** di PHP.
- Tulis ulang semua pesan galat dan pesan terima kasih dengan gayamu.
- Rapikan tampilan formulir dengan warna halamanmu.

**Cek berhasil:** isian baru ikut tersimpan di `data/pesan.json`, dan isian kosong ditolak di browser maupun server.

**Commit:** `git commit -am "Sesi 2: isian keperluan + validasi klien dan server"`

### Prompt tanya AI (Sesi 2)
> "Kenapa formulir saya tetap perlu divalidasi di PHP padahal sudah divalidasi dengan JavaScript? Jelaskan dengan contoh
> serangan sederhana, tanpa menuliskan kode untuk saya."

### Daftar periksa Sesi 2
- [ ] Setiap isian punya `<label for>` yang cocok dengan `id`
- [ ] Validasi JavaScript menampilkan pesan dan membatalkan kiriman yang salah
- [ ] `proses.php` memeriksa ulang semua isian
- [ ] Data tersimpan di `data/pesan.json`; berkas itu tidak di-commit (`.gitignore`)
- [ ] Keluaran memakai `htmlspecialchars`
- [ ] Satu isian tambahan milik sendiri, divalidasi di dua sisi
- [ ] Commit per langkah, sudah di-push

### Kirim Tugas Mingguan Pertemuan 2
Tautan commit yang memuat formulir, validasi, dan `proses.php`, ditambah refleksi 2–3 kalimat.

### Ide artikel
Sesudah Sesi 2, tulis artikel pendek dengan [kerangka 5 kalimat](#ide-artikel-yang-saya-bangun-di-sesi-12), lalu
tautkan di Standar Karya.

---

## Jeda: tugas mandiri

🟢 **Wajib**
- [ ] Selesaikan semua daftar periksa Sesi 1 dan Sesi 2.
- [ ] Uji tampilan HP sekali lagi sesudah formulir ditambahkan.
- [ ] Baca ulang pesan commit-mu: apakah orang lain paham apa yang berubah di tiap commit?

🔵 **Lanjut**
- [ ] Mulai jalur database: pasang dan buka **phpMyAdmin** (`http://localhost/phpmyadmin`), lalu baca
  [3.5](#35--jalur-lanjut-database) lebih dulu.

---

## Sesi 3: Interaksi halaman

Rujukan belajar unit: J.620100.010.01, J.620100.017.02, J.620100.019.02 (lihat [Lampiran](#unit-skkni--bagian-proyek)).

### 3.1 🟢 Daftar proyek dari array dan fungsi

**Tujuan:** daftar proyek dibuat oleh JavaScript dari data, bukan ditulis berulang di HTML.

**Lakukan** — di `js/app.js` (di bawah kode Sesi 2). Ganti isi array dengan proyekmu sendiri:
```js
const proyek = [
  { judul: "Web profil", deskripsi: "Halaman profil pribadi", tag: ["html", "css"] },
  // tambahkan proyekmu sendiri
];

function kartuProyek(p) {
  const kartu = document.createElement("article");
  kartu.className = "kartu-proyek";
  const judul = document.createElement("h3");
  judul.textContent = p.judul;
  const isi = document.createElement("p");
  isi.textContent = p.deskripsi;
  kartu.append(judul, isi);
  return kartu;
}

function tampilkan(daftar) {
  const wadah = document.getElementById("daftar-proyek");
  wadah.replaceChildren(...daftar.map(kartuProyek));
}

tampilkan(proyek);
```
Di `index.html`, dalam `<section id="proyek">`, tambahkan `<h2>Proyek</h2>` dan `<div id="daftar-proyek"></div>`.
Pakai `textContent`, bukan `innerHTML`, untuk teks dari data.

**Cek berhasil:** kartu proyek tampil sebanyak isi array. Tambah satu objek di array → refresh → kartu bertambah.

**Kalau macet**
- *Tidak ada kartu, Console: `Cannot read properties of null`*: `id="daftar-proyek"` belum ada di HTML, atau ejaannya beda.
- *Kartu tampil tanpa gaya*: tambahkan aturan `.kartu-proyek` di CSS (mis. border, padding, flex untuk wadahnya).
- *`SyntaxError`*: koma di antara objek array terlupa, atau kurung kurawal belum ditutup.

**Commit:** `git commit -am "Sesi 3: daftar proyek dari array dan fungsi"`

### 3.2 🟢 Event: saring proyek dengan tombol

**Tujuan:** isi halaman berubah ketika pengguna menekan tombol.

**Lakukan** — di HTML, di atas `#daftar-proyek`:
```html
<div id="saring">
  <button type="button" data-tag="semua">Semua</button>
  <button type="button" data-tag="html">HTML</button>
  <button type="button" data-tag="css">CSS</button>
</div>
```
Di `app.js`:
```js
document.getElementById("saring").addEventListener("click", (event) => {
  const tag = event.target.dataset.tag;
  if (!tag) return;
  const hasil = tag === "semua" ? proyek : proyek.filter((p) => p.tag.includes(tag));
  tampilkan(hasil);
});
```

**Cek berhasil:** klik "CSS" → hanya proyek bertag `css` yang tampil. Klik "Semua" → semua kembali.

**Kalau macet**
- *Klik tidak berpengaruh*: `data-tag` di HTML dan isi `tag` di array berbeda (mis. `CSS` vs `css`).
- *Semua hilang saat menyaring*: properti `tag` di salah satu objek tidak berupa array (`["css"]`).
- *Error `proyek is not defined`*: kode saring berada di atas deklarasi `const proyek`. Pindahkan ke bawahnya.

**Commit:** `git commit -am "Sesi 3: saring proyek dengan event klik"`

### 3.3 🟢 Satu library lewat CDN

**Tujuan:** memilih, memasang, dan mencatat satu library siap pakai.

**Lakukan**
1. Pilih **satu** library yang memang berguna untuk halamanmu, mis. ikon (Bootstrap Icons, Lucide) atau galeri foto (GLightbox).
2. Di halaman resmi library, salin tautan CDN **dengan nomor versi** (bukan `latest`). Contoh pola:
   ```html
   <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
   ```
3. Pakai di halaman (mis. ikon di menu kontak).
4. Buat bagian **"Library yang dipakai"** di README repo-mu: nama, versi, alasan memilih, tautan dokumentasi, dan cara
   memperbarui versinya (ganti nomor versi di tautan CDN, uji ulang halaman).

**Cek berhasil:** library tampil di halaman; Inspect → **Network** menunjukkan berkas library dimuat (status 200).

**Kalau macet**
- *Tidak tampil, Network 404*: nomor versi atau alamat salah ketik. Salin ulang dari dokumentasi resmi.
- *Tampil di laptop tetapi tidak di HP*: tidak ada internet, atau memakai `http://` alih-alih `https://`.
- *Bentrok gaya*: library mengubah font/warna. Muat CSS library **sebelum** `css/style.css` supaya gayamu menang.

**Commit:** `git commit -am "Sesi 3: library ikon v1.11.3 lewat CDN + catatan di README"`

### 3.4 🟢 Ambil data JSON dengan `fetch()`

**Tujuan:** data proyek dibaca dari berkas JSON, dengan pesan saat memuat, kosong, dan galat.

**Lakukan**
1. Pindahkan isi array proyek ke berkas `data/proyek.json` (format JSON: kunci dan teks memakai tanda kutip ganda).
2. Ganti `tampilkan(proyek);` dengan:
   ```js
   let proyek = [];
   async function muatProyek() {
     const wadah = document.getElementById("daftar-proyek");
     wadah.textContent = "Memuat proyek…";
     try {
       const res = await fetch("data/proyek.json");
       if (!res.ok) throw new Error("HTTP " + res.status);
       proyek = await res.json();
       if (proyek.length === 0) {
         wadah.textContent = "Belum ada proyek.";
         return;
       }
       tampilkan(proyek);
     } catch (err) {
       wadah.textContent = "Daftar proyek gagal dimuat. Coba muat ulang halaman.";
       console.error(err);
     }
   }
   muatProyek();
   ```
   (Ubah `const proyek = [...]` di 3.1 menjadi `let proyek = []` di atas.)

**Cek berhasil**
- Proyek tampil dari `data/proyek.json`.
- Ganti sementara nama berkas di `fetch` menjadi salah → muncul pesan galat. Kosongkan array di JSON → "Belum ada proyek."

**Kalau macet**
- *Galat `CORS` / `Failed to fetch`*: halaman dibuka sebagai berkas (`file:///`). Buka lewat `http://localhost/...`.
- *`Unexpected token` di JSON*: JSON tidak menerima koma terakhir atau tanda kutip tunggal.
- *Data lama tetap tampil*: Ctrl+F5.

**Commit:** `git commit -am "Sesi 3: data proyek dari JSON dengan fetch + keadaan memuat/kosong/galat"`

### 3.5 🔵 Jalur lanjut: database

**Tujuan:** pesan formulir disimpan dan ditampilkan dari MySQL.

**Lakukan**
1. Buat `sql/skema.sql`:
   ```sql
   CREATE DATABASE IF NOT EXISTS webprofil CHARACTER SET utf8mb4;
   USE webprofil;
   CREATE TABLE IF NOT EXISTS pesan (
     id INT AUTO_INCREMENT PRIMARY KEY,
     nama VARCHAR(80) NOT NULL,
     email VARCHAR(120) NOT NULL,
     pesan TEXT NOT NULL,
     dibuat TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```
   Jalankan lewat phpMyAdmin → tab **SQL** → tempel → **Go**.
2. Buat `koneksi.php` (pengaturan lokal XAMPP; jangan pernah commit kata sandi server sungguhan):
   ```php
   <?php
   $pdo = new PDO('mysql:host=127.0.0.1;dbname=webprofil;charset=utf8mb4', 'root', '', [
       PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
   ]);
   ```
3. Di `proses.php`, ganti bagian simpan ke JSON dengan query berparameter:
   ```php
   require __DIR__ . '/koneksi.php';
   $stmt = $pdo->prepare('INSERT INTO pesan (nama, email, pesan) VALUES (?, ?, ?)');
   $stmt->execute([$nama, $email, $pesan]);
   ```
4. Buat `pesan.php` yang menampilkan pesan terbaru (`SELECT ... ORDER BY dibuat DESC LIMIT 20`) dengan `htmlspecialchars`.
5. Opsional: ubah dan hapus pesan (UPDATE/DELETE dengan `prepare`).

**Cek berhasil:** kirim formulir → baris baru muncul di phpMyAdmin dan di `pesan.php`.

**Kalau macet**
- *`could not find driver`*: ekstensi `pdo_mysql` mati di php.ini. Hapus `;` di depan `extension=pdo_mysql`, Restart Apache.
- *`Access denied for user 'root'`*: kata sandi root MySQL-mu tidak kosong. Sesuaikan di `koneksi.php` (lokal saja).
- *`Unknown database`*: `sql/skema.sql` belum dijalankan.

**Commit:** `git commit -am "Sesi 3 lanjut: simpan dan tampilkan pesan dari MySQL (PDO)"`

### 3.6 🟢 Personalisasi wajib
- Data proyek di `data/proyek.json` berisi proyekmu sendiri (minimal 3), dengan tag yang kamu tentukan.
- Tombol saring mengikuti tag milikmu.
- Library dipilih sendiri, dengan alasan tertulis di README.

**Commit:** `git commit -am "Sesi 3: data proyek dan tag milik sendiri"`

### Prompt tanya AI (Sesi 3)
> "Apa bedanya `textContent` dan `innerHTML`, dan kenapa `innerHTML` berbahaya untuk data dari pengguna? Beri penjelasan
> konsep saja."

### Daftar periksa Sesi 3
- [ ] Daftar proyek dibuat dari data dengan fungsi
- [ ] Tombol saring mengubah isi halaman
- [ ] Satu library dari CDN dengan versi tetap, tercatat di README
- [ ] Data dari `data/proyek.json` lewat `fetch`, dengan pesan memuat/kosong/galat
- [ ] 🔵 Pesan tersimpan di MySQL lewat PDO dan query berparameter
- [ ] Commit per langkah, sudah di-push

### Kirim Tugas Mingguan Pertemuan 3
Tautan commit yang memuat daftar proyek dinamis dan library (🔵: juga database), ditambah refleksi 2–3 kalimat.

---

## Sesi 4: Penyelesaian dan pengajuan bukti

Rujukan belajar unit: J.620100.015.01, J.620100.016.01 (lihat [Lampiran](#unit-skkni--bagian-proyek)).

### 4.1 🟢 Refactor dengan daftar periksa best practice

**Tujuan:** kode lebih mudah dibaca dan dirawat tanpa mengubah perilaku halaman.

**Lakukan** — periksa satu per satu, perbaiki yang belum:
- [ ] Nama variabel dan fungsi menjelaskan isinya (`daftarProyek`, bukan `x`)
- [ ] Tidak ada kode yang disalin berulang; bagian berulang dijadikan fungsi
- [ ] Tidak ada `console.log` sisa uji coba
- [ ] Tidak ada gaya di dalam HTML (`style="..."`)
- [ ] Berkas tersusun: `css/`, `js/`, `data/`, `img/`, `sql/`
- [ ] Indentasi rapi (Format Document) dan komentar hanya di bagian yang tidak langsung jelas
- [ ] Gambar dikecilkan (di bawah ±300 KB) supaya halaman cepat dimuat
- [ ] Inspect → **Lighthouse** → Analyze: catat skor Performance dan Accessibility sebelum dan sesudah perbaikan

**Cek berhasil:** halaman tetap berfungsi sama; skor Lighthouse tidak turun.

**Kalau macet**
- *Halaman rusak sesudah refactor*: kembalikan ke commit terakhir yang baik dengan `git diff` untuk melihat perubahan, atau
  `git checkout -- <berkas>` untuk membatalkan perubahan berkas yang belum di-commit.
- *Lighthouse tidak ada*: pakai Chrome atau Edge, buka lewat `http://localhost/...`.

**Commit:** `git commit -am "Sesi 4: refactor nama, fungsi, dan ukuran gambar"`

### 4.2 🟢 README proyekmu sendiri

**Tujuan:** orang lain bisa memahami dan menjalankan proyekmu dari README.

**Lakukan** — ganti isi README ini (panduan) dengan README proyekmu. Simpan panduan ini sebagai `docs/PANDUAN.md` bila
masih perlu. Isi minimal:
```markdown
# Web Profil <Nama>
Ringkasan satu kalimat.

## Fitur
- ...

## Cara menjalankan
1. Pasang XAMPP, Start Apache (dan MySQL untuk fitur database).
2. Salin folder ke `C:\xampp\htdocs\`.
3. (Database) Jalankan `sql/skema.sql` di phpMyAdmin.
4. Buka `http://localhost/<nama-folder>/`.

## Tangkapan layar
![Tampilan laptop](docs/laptop.png)
![Tampilan HP](docs/hp.png)

## Library yang dipakai
- <nama> <versi> — alasan

## Yang saya pelajari
- ...
```
Simpan tangkapan layar di `docs/`.

**Cek berhasil:** buka repo di GitHub: README tampil dengan gambar, dan teman bisa menjalankan proyekmu hanya dengan
mengikuti langkahnya.

**Kalau macet**
- *Gambar tidak tampil di GitHub*: jalur salah atau huruf besar-kecil nama berkas berbeda.
- *Format berantakan*: baris kosong diperlukan sebelum dan sesudah daftar dan blok kode.

**Commit:** `git commit -am "Sesi 4: README proyek dengan cara menjalankan dan tangkapan layar"`

### 4.3 🟢 GitHub Pages untuk bagian statis

**Tujuan:** halaman statis bisa dibuka siapa pun lewat internet.

**Lakukan**
1. GitHub → repo-mu → **Settings** → **Pages**.
2. **Source**: Deploy from a branch → **main** → `/ (root)` → **Save**.
3. Tunggu 1–2 menit, buka alamat `https://<username>.github.io/web-profil-<namapanggilan>/`.
4. GitHub Pages **tidak menjalankan PHP atau MySQL**. Bagian itu dibuktikan dengan **tangkapan layar** atau **video
   pendek** dari laptopmu (kirim formulir → tampil terima kasih → data tersimpan). Simpan di `docs/` atau unggah videonya
   dan tautkan di README.

**Cek berhasil:** halaman terbuka di HP lewat alamat GitHub Pages; daftar proyek tampil (data JSON ikut termuat).

**Kalau macet**
- *404 di GitHub Pages*: berkas utama harus bernama `index.html` di akar repo; tunggu beberapa menit sesudah Save.
- *Gaya tidak termuat*: jalur CSS diawali `/` (mis. `/css/style.css`). Pakai jalur relatif `css/style.css`.
- *Formulir error di GitHub Pages*: itu wajar (tanpa PHP). Tulis di README bahwa formulir berjalan di lokal.

**Commit:** `git commit -am "Sesi 4: tautan GitHub Pages dan bukti bagian PHP di README"`

### 4.4 🟢 Mengajukan bukti di BuktiKarya

**Tujuan:** mengajukan bukti kemampuan dengan menunjuk lokasi yang bisa langsung diperiksa.

**Lakukan**
1. Masuk ke BuktiKarya → kegiatan kelasmu → ajukan bukti untuk kemampuan yang diminta.
2. Tempel **tautan commit** (bukan hanya tautan repo), supaya pemeriksa melihat versi yang kamu maksud.
3. Untuk setiap kemampuan, tunjuk lokasi dengan format **`berkas · baris`**, contoh: `index.html · baris 12-30` atau
   `js/app.js · baris 40-58`. Untuk video: menit, contoh `menit 1:20-2:05`.
4. Jelaskan dengan kalimatmu sendiri apa yang kamu buat di lokasi itu dan kenapa begitu.
5. Sebelum kirim, buka sendiri setiap tautan dalam jendela penyamaran (tanpa login) untuk memastikan bisa dibuka.

**Cek berhasil:** sistem menerima pengajuan tanpa peringatan lokasi; tautan terbuka tanpa login.

**Kalau macet**
- *Nomor baris tidak ditemukan*: berkas di commit itu lebih pendek dari nomor baris yang kamu tulis. Buka berkas di tautan
  commit dan salin nomor barisnya dari sana.
- *Tautan tidak bisa dibuka orang lain*: repo masih Private. Ubah ke Public di Settings.
- *Bingung kemampuan mana*: baca ulang deskripsi kemampuan di BuktiKarya, lalu cari bagian proyek yang paling cocok.

### 4.5 🟢 Personalisasi wajib
- README proyek ditulis dengan kata-katamu sendiri, termasuk bagian "Yang saya pelajari".
- Tangkapan layar dan video berasal dari laptopmu.

### Prompt tanya AI (Sesi 4)
> "Ini daftar periksa best practice saya dan potongan kode saya: [tempel]. Bagian mana yang menurutmu belum memenuhi daftar
> itu, dan kenapa? Jangan perbaiki kodenya, cukup tunjukkan dan jelaskan."

### Daftar periksa Sesi 4
- [ ] Refactor selesai; skor Lighthouse dicatat
- [ ] README proyek: fitur, cara menjalankan, tangkapan layar, library
- [ ] GitHub Pages aktif; bagian PHP/MySQL dibuktikan dengan tangkapan layar/video
- [ ] Bukti diajukan dengan tautan commit dan lokasi `berkas · baris`
- [ ] Semua tautan terbuka tanpa login

### Kirim Tugas Mingguan Pertemuan 4
Tautan commit final yang memuat README cara menjalankan, ditambah refleksi 2–3 kalimat.

---

## Lampiran

Daftar periksa per sesi ada di akhir setiap sesi ([Sesi 1](#daftar-periksa-sesi-1), [Sesi 2](#daftar-periksa-sesi-2), [Sesi 3](#daftar-periksa-sesi-3), [Sesi 4](#daftar-periksa-sesi-4)).

### Ide artikel: "Yang saya bangun di Sesi 1–2"
Kerangka 5 kalimat (LinkedIn post atau blog), sertakan satu tangkapan layar dan tautan repo:
1. Minggu ini saya membangun ______ (halaman profil / formulir kontak) dari kerangka kosong.
2. Bagian tersulit adalah ______, dan saya mengatasinya dengan ______.
3. Hal pertama yang saya pelajari: ______.
4. Hal kedua dan ketiga: ______ dan ______.
5. Kodenya bisa dilihat di ______ (tautan repo); berikutnya saya akan mencoba ______.

### Unit SKKNI ↔ bagian proyek
> **Rujukan belajar, bukan penilaian BNSP/LSP.** Tabel ini membantu melihat bagian proyek mana yang berkaitan dengan unit
> skema Asisten Pengembang Web (SKKNI No. 282 Tahun 2016). Menyelesaikan repo ini tidak berarti memenuhi unit tersebut.

| Unit | Judul unit | Bagian proyek |
|---|---|---|
| J.620100.005.01 | Mengimplementasikan User Interface | Sesi 1 (HTML/CSS), Sesi 2 (formulir) |
| J.620100.010.01 | Menerapkan Perintah Eksekusi Bahasa Pemrograman Berbasis Teks, Grafik, dan Multimedia | Sesi 2 (menjalankan PHP), Sesi 3 (JavaScript) |
| J.620100.015.01 | Menyusun Fungsi, File atau Sumber Daya Pemrograman yang Lain dalam Organisasi yang Rapi | Sesi 1.5, Sesi 4 |
| J.620100.016.01 | Menulis Kode dengan Prinsip sesuai Guidelines dan Best Practices | Sesi 1.5, Sesi 4 |
| J.620100.017.02 | Mengimplementasikan Pemrograman Terstruktur | Sesi 2 (akses file), Sesi 3 (array, fungsi) |
| J.620100.019.02 | Menggunakan Library atau Komponen Pre-Existing | Sesi 3 (library CDN) |

### Glosarium
- **Commit**: satu titik simpan perubahan di Git, dengan pesan yang menjelaskan apa yang berubah.
- **Repo (repository)**: folder proyek beserta seluruh riwayat perubahannya.
- **Semantik**: memakai elemen HTML sesuai maknanya (`<nav>` untuk navigasi, `<footer>` untuk kaki halaman).
- **Flexbox**: cara CSS menyusun elemen dalam baris atau kolom.
- **Responsif**: tampilan menyesuaikan lebar layar.

---

## Kelas yang memakai
- *(diisi sesudah dipakai kelas)*

Lisensi: MIT. Repo ini tidak berisi data pribadi siapa pun.
