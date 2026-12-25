# Web Profil — Nama Kamu

> **Ini repo pertamamu untuk Standar Karya.** Bagian di atas garis tebal adalah **milikmu**: isi sedikit demi sedikit
> mengikuti langkah SK-0 sampai SK-5 di panduan. Panduan lengkapnya ada di bawah garis tebal.
> Pada SK-3 kamu menghapus bagian panduan dari README-mu (panduan aslinya tetap bisa dibuka di
> [repo templat](https://github.com/komarudin-syarif/starter-web-profil)).

## Tentang saya
<!-- SK-0: ganti kalimat di bawah ini dengan satu kalimat tentang dirimu -->
Satu kalimat tentang dirimu.

## Profil profesional
<!-- SK-2: ganti tautan di bawah ini dengan tautanmu sendiri -->
- Halaman profil: https://USERNAME.github.io/web-profil-NAMA/
- Profil BuktiKarya: https://buktikarya.id/contributors/NAMA-KAMU
- LinkedIn: https://www.linkedin.com/in/NAMA-KAMU

## Artikel saya
<!-- SK-1: judul dan tautan artikelmu yang sudah terbit; kerangkanya di docs/artikel.md -->
- Judul artikel — tautan artikel

## Proyek ini
<!-- SK-3: masalah, fitur, cara menjalankan, tangkapan layar, yang dipelajari -->
Diisi pada SK-3.

## Rencana kerja tim
<!-- SK-4 -->
Lihat [docs/rencana-tim.md](docs/rencana-tim.md).

## Penggunaan AI
<!-- SK-5 -->
Diisi pada SK-5. Jawaban skenario etika AI ada di [docs/etika-ai.md](docs/etika-ai.md).

---
---

# Panduan repo pertama (Standar Karya)

Panduan ini untuk kamu yang **belum pernah** memakai terminal, Git, maupun GitHub. Setiap perintah dijelaskan:
**di mana diketik, apa artinya, kenapa dilakukan, dan apa yang terlihat kalau berhasil.** Langkah ditulis untuk
**Windows** lebih dulu; catatan untuk macOS/Linux ada di bawahnya.

Repo ini dipakai **semua learner**, apa pun bidangmu (web, data, jaringan, FTTH, digital marketing, dan lainnya).
Kamu tidak perlu bisa coding: halaman profilnya sudah jadi, kamu cukup mengganti teks dan foto.

## Contoh hasil akhir

Begini hasil yang dituju sesudah SK-0 sampai SK-5 selesai (repo contoh fiktif
[web-profil-contoh](https://github.com/komarudin-syarif/web-profil-contoh)):

![Contoh hasil akhir: halaman profil di GitHub Pages dan riwayat commit SK-0 sampai SK-5](docs/img/contoh-hasil-akhir.png)

Satu repo, satu halaman profil yang bisa dibuka siapa pun, dan riwayat commit yang menunjukkan pekerjaanmu langkah
demi langkah. Repo yang sama terus kamu pakai dan kembangkan di kegiatan berikutnya.

**Format setiap langkah**
- **Tujuan**: apa yang dicapai, satu kalimat.
- **Lakukan**: yang kamu kerjakan, perintah siap salin.
- **Cek berhasil**: apa yang harus terlihat.
- **Kalau macet**: penyebab umum dan cara memperbaikinya.
- **Commit**: pesan commit yang dipakai.

## Daftar isi
- [Contoh hasil akhir](#contoh-hasil-akhir)
- [1. Persiapan](#1-persiapan)
- [2. Langkah 0: buat repo pertamamu dari templat](#2-langkah-0-buat-repo-pertamamu-dari-templat)
- [3. Git lokal dan online, langkah demi langkah](#3-git-lokal-dan-online-langkah-demi-langkah)
- [4. Halaman profil siap pakai](#4-halaman-profil-siap-pakai)
- [5. Markdown dasar untuk README](#5-markdown-dasar-untuk-readme)
- [SK-1 Standar Artikel & Blog](#sk-1-standar-artikel--blog)
- [SK-2 Standar GitHub & LinkedIn Profesional](#sk-2-standar-github--linkedin-profesional)
- [SK-3 Standar Project & Dokumentasi](#sk-3-standar-project--dokumentasi)
- [SK-4 Standar Kolaborasi Tim](#sk-4-standar-kolaborasi-tim)
- [SK-5 Etika Penggunaan AI dalam Proses Kerja](#sk-5-etika-penggunaan-ai-dalam-proses-kerja)
- [Cara owner/pemeriksa mengecek](#cara-ownerpemeriksa-mengecek)
- [Kalau macet](#kalau-macet)
- [Ide artikel: kerangka 5 kalimat](#ide-artikel-kerangka-5-kalimat)
- [Penutup dan cheatsheet](#penutup-dan-cheatsheet)

**Peta modul Standar Karya ↔ repo ini**

| Modul di BuktiKarya | Yang dikerjakan di repo | Berkas yang diisi | Pesan commit | Yang ditempel di BuktiKarya |
|---|---|---|---|---|
| (bukan modul) | repo dari templat, commit pertama, halaman profil awal | README "Tentang saya", `index.html` | `SK-0: Repo pertama saya` | — |
| Modul 1 · Standar Artikel & Blog | kerangka + artikel terbit | `docs/artikel.md`, README "Artikel saya" | `SK-1: Standar Artikel & Blog` | tautan artikel yang terbit |
| Modul 2 · Standar GitHub & LinkedIn Profesional | profil BuktiKarya, halaman profil terbit, LinkedIn | `index.html`, README "Profil profesional" | `SK-2: Standar GitHub & LinkedIn Profesional` | tautan repo + tautan profil profesional |
| Modul 3 · Standar Project & Dokumentasi | README mengikuti standar project | README "Proyek ini", `docs/img/` | `SK-3: Standar Project & Dokumentasi` | — (modul ini hanya kuis) |
| Modul 4 · Standar Kolaborasi Tim | draf rencana kerja tim | `docs/rencana-tim.md` | `SK-4: Standar Kolaborasi Tim` | teks rencana (salin dari berkas) |
| Modul 5 · Etika Penggunaan AI dalam Proses Kerja | jawaban 3 skenario + catatan penggunaan AI | `docs/etika-ai.md`, README "Penggunaan AI" | `SK-5: Etika Penggunaan AI` | teks jawaban (salin dari berkas) |

Kuis setiap modul tetap dikerjakan di kursus Standar Karya. Repo ini tempat kerjamu, dan pemeriksa memakainya untuk
mengecek dengan cepat.

---

## 1. Persiapan

### 1.1 Apa itu terminal

Terminal adalah jendela tempat kamu memberi perintah ke komputer dengan mengetik, bukan dengan mengeklik.
Git dijalankan lewat perintah seperti ini, jadi kita memakai terminal untuk menyimpan dan mengirim pekerjaan ke GitHub.

### 1.2 Pasang alat: akun GitHub, Git, VS Code

**Tujuan:** punya akun GitHub dan dua aplikasi di laptopmu, Git dan VS Code.

**Lakukan**
1. **Akun GitHub.** Buka https://github.com/signup, daftar dengan surel yang aktif, lalu konfirmasi surelmu.
   Pilih **username** yang rapi dan profesional (huruf kecil, tanpa kata aneh), karena username itu muncul di alamat
   halaman profilmu. Contoh: `rinaandini`.
2. **Git.** Buka https://git-scm.com/downloads → **Windows** → unduh dan jalankan penginstalnya. Biarkan semua pilihan
   bawaan, kecuali satu: pada layar **"Choosing the default editor used by Git"** pilih
   **"Use Visual Studio Code as Git's default editor"**. Klik **Next** sampai **Install** selesai.
3. **VS Code.** Buka https://code.visualstudio.com/ → unduh untuk Windows → pasang. Pada layar **Select Additional
   Tasks**, pastikan **"Add to PATH"** tercentang (supaya perintah `code .` bisa dipakai nanti).
4. Tutup semua jendela terminal yang sedang terbuka (kalau ada), supaya Git yang baru terpasang dikenali.

**Cek berhasil:** di menu Start, kamu menemukan **Git Bash** dan **Visual Studio Code**.

**Kalau macet**
- *Penginstal diblokir antivirus/SmartScreen*: klik **More info → Run anyway** hanya bila berkas diunduh dari alamat
  resmi di atas.
- *Laptop sekolah/kampus tidak boleh memasang aplikasi*: pakai [jalur tanpa instal](#16-jalur-tanpa-instal-githubdev)
  dulu, lalu minta bantuan pengelola laboratorium.

> macOS: Git biasanya sudah ada (ketik `git --version` di aplikasi **Terminal**; bila belum, macOS menawarkan
> pemasangan). Linux: `sudo apt install git`. VS Code: unduh dari alamat yang sama.

### 1.3 Membuka terminal

Ada dua cara. Pakai yang paling mudah untukmu.

**Cara A — Git Bash dari menu Start (Windows)**
1. Tekan tombol **Windows** di keyboard, ketik `git bash`, lalu tekan **Enter**.
2. Muncul jendela hitam bertuliskan namamu dan tanda `$`. Itulah terminal.

![Ilustrasi: membuka Git Bash dari menu Start](docs/img/ilustrasi-git-bash-start.png)

**Cara B — klik kanan di folder → "Open Git Bash here"**
1. Buka **File Explorer**, masuk ke folder yang kamu mau.
2. Klik kanan di area kosong folder. Di Windows 11, pilih **Show more options** dulu, lalu **Open Git Bash here**.
3. Terminal terbuka **langsung di folder itu**.

![Ilustrasi: klik kanan di folder lalu Open Git Bash here](docs/img/ilustrasi-open-git-bash-here.png)

**Cara C — Terminal di dalam VS Code** (dipakai sesudah proyek dibuka di VS Code)
1. Di VS Code, klik menu **Terminal → New Terminal**.
2. Panel terminal muncul di bagian bawah VS Code. Bila tertulis `powershell`, klik panah kecil **˅** di samping tanda
   **+** pada panel itu, lalu pilih **Git Bash**.

![Ilustrasi: Terminal → New Terminal di VS Code](docs/img/ilustrasi-terminal-vscode.png)

> Dalam panduan ini, kotak berlatar abu-abu seperti di bawah adalah **perintah yang kamu ketik di terminal**, lalu
> tekan **Enter**. Jangan ikut mengetik tanda `$`. Baris yang diawali `#` hanya penjelasan.
> ```bash
> $ pwd
> ```
> Menyalin dan menempel di Git Bash: tempel dengan **Shift+Insert** atau klik kanan → **Paste**
> (Ctrl+V tidak selalu bekerja di Git Bash).

> macOS: buka aplikasi **Terminal** (Cmd+Spasi, ketik `terminal`). Linux: **Ctrl+Alt+T**.

### 1.4 Folder kerja Documents/proyek

**Tujuan:** semua repo-mu tersimpan di satu tempat yang rapi: `Documents/proyek`.

Kenapa satu folder khusus? Supaya repo mudah ditemukan, tidak tercampur dengan unduhan atau tugas lain, dan kamu
selalu tahu harus membuka terminal di mana.

Tiga perintah dasar untuk berpindah folder di terminal:

| Perintah | Artinya | Contoh hasil |
|---|---|---|
| `pwd` | *print working directory*: "aku sedang di folder mana?" | `/c/Users/Rina` |
| `ls` | *list*: tampilkan isi folder ini | `Desktop  Documents  Downloads  Music` |
| `cd <nama>` | *change directory*: pindah ke folder `<nama>` | (tidak menampilkan apa pun bila berhasil) |
| `cd ..` | naik satu folder ke atas | |

**Lakukan** — buka Git Bash (Cara A), lalu ketik satu per satu:
```bash
pwd
# terlihat: /c/Users/<nama-akun-windows>   ← ini folder rumahmu

cd Documents
mkdir proyek
# mkdir = make directory: membuat folder baru bernama "proyek"

cd proyek
pwd
# terlihat: /c/Users/<nama-akun-windows>/Documents/proyek
```

**Cek berhasil:** `pwd` menampilkan alamat yang diakhiri `/Documents/proyek`. Di File Explorer, folder
**Documents → proyek** sekarang ada (masih kosong).

**Kalau macet**
- *`cd: Documents: No such file or directory`*: kamu tidak sedang di folder rumah. Ketik `cd ~` (kembali ke folder
  rumah), lalu ulangi `cd Documents`. Di beberapa laptop, Documents berada di OneDrive: coba `cd ~/OneDrive/Documents`.
- *`mkdir: cannot create directory 'proyek': File exists`*: foldernya sudah ada. Tidak apa-apa, lanjutkan `cd proyek`.

### 1.5 Kenalkan dirimu ke Git: git config

**Tujuan:** setiap commit tercatat atas namamu, dengan surel yang sama dengan akun GitHub-mu.

Git mencatat **siapa** yang membuat setiap perubahan. Bila nama dan surel di laptopmu sama dengan akun GitHub,
GitHub mengenali commit itu sebagai milikmu (foto profilmu muncul di riwayat commit). Bila berbeda, commit tercatat
atas nama asing dan pemeriksa tidak bisa memastikan itu pekerjaanmu.

**Lakukan** — ketik di terminal, **dari folder mana saja** (`--global` berarti pengaturan ini berlaku untuk semua repo
di laptopmu, jadi cukup sekali):
```bash
git config --global user.name "Nama Lengkap Kamu"
git config --global user.email "surel-yang-dipakai-di-github@contoh.com"
```
Mau surelmu tidak tampil publik? Di GitHub: foto profil → **Settings → Emails** → centang **Keep my email addresses
private**, lalu salin alamat yang berakhiran `@users.noreply.github.com` dan pakai alamat itu di perintah kedua.

**Cek berhasil**
```bash
git config --list
```
Di daftar yang muncul ada baris `user.name=Nama Lengkap Kamu` dan `user.email=...` sesuai yang kamu ketik.
Daftar panjang? Tekan **q** untuk keluar.

**Kalau macet**
- *`git: command not found`*: Git belum terpasang, atau terminal dibuka sebelum Git dipasang. Tutup terminal, buka lagi.
- *Salah ketik nama*: jalankan lagi perintah yang sama dengan isi yang benar; nilai lama tertimpa.

### 1.6 Jalur tanpa instal (github.dev)

**Tujuan:** tetap bisa mulai hari ini walau Git atau VS Code belum bisa dipasang di laptopmu.

**Lakukan**
1. Kerjakan [Langkah 0](#2-langkah-0-buat-repo-pertamamu-dari-templat) (semuanya di browser).
2. Buka repo barumu di GitHub, lalu tekan tombol **`.`** (titik) di keyboard. Editor **github.dev** terbuka di browser.
   Atau ganti `github.com` di alamat menjadi `github.dev`.
3. Klik berkas di panel kiri (mis. `README.md`), ubah, lalu tekan **Ctrl+S**.
4. Klik ikon **Source Control** (ikon cabang di panel kiri), tulis pesan commit (mis. `SK-0: Repo pertama saya`), lalu
   klik **Commit & Push**.

**Cek berhasil:** kembali ke `github.com/<username>/web-profil-<namapanggilan>`. Di atas daftar berkas, commit
terakhir berisi pesanmu.

**Kalau macet**
- *Tombol titik tidak membuka apa pun*: kursor sedang di kotak isian. Klik bagian kosong halaman dulu, lalu tekan `.`.
- *Tombol Commit abu-abu*: belum ada perubahan yang disimpan. Tekan **Ctrl+S** di berkas yang diubah.

> Jalur ini hanya untuk hari pertama. Pasang Git dan VS Code secepatnya, lalu lanjutkan dari
> [3.1 git clone](#31-git-clone-salin-repo-ke-laptop). Semua commit yang sudah kamu buat di github.dev tetap ada.

---

## 2. Langkah 0: buat repo pertamamu dari templat

**Tujuan:** punya repo GitHub sendiri bernama `web-profil-<namapanggilan>` yang berisi halaman profil dan panduan ini.

Repo (*repository*) adalah folder proyek beserta seluruh riwayat perubahannya. **Templat** adalah repo yang boleh kamu
salin menjadi repo baru milikmu sendiri, dengan riwayat yang mulai dari nol.

**Lakukan**
1. Masuk (login) ke GitHub.
2. Buka https://github.com/komarudin-syarif/starter-web-profil.
3. Klik tombol hijau **Use this template** → **Create a new repository**.

   ![Ilustrasi: tombol Use this template → Create a new repository (tombol ini hanya tampil bila sudah login)](docs/img/ilustrasi-use-this-template.png)

4. Isi **Repository name**: `web-profil-<namapanggilan>`, huruf kecil tanpa spasi. Contoh: `web-profil-rina`.
5. Pilih **Public** (supaya pemeriksa dan GitHub Pages bisa membukanya), lalu klik **Create repository**.

**Cek berhasil:** kamu berada di `https://github.com/<username>/web-profil-<namapanggilan>`, dan di bawah nama repo
tertulis **generated from komarudin-syarif/starter-web-profil**.

**Kalau macet**
- *Tombol "Use this template" tidak ada*: kamu belum login, atau sedang membuka repo hasil salinan orang lain. Buka
  alamat repo templat di atas.
- *"Name already exists"*: kamu sudah pernah membuat repo dengan nama itu. Pakai repo yang sudah ada, atau tambahkan
  angka (`web-profil-rina2`).

> **Repo inilah yang kamu tautkan di Standar Karya BuktiKarya** (isian "Tautan tempat karyamu disimpan" di Modul 2).

---

## 3. Git lokal dan online, langkah demi langkah

Kamu punya **dua salinan** repo yang sama:
- **lokal**: di laptopmu, tempat kamu mengubah berkas;
- **online**: di GitHub, tempat orang lain (dan pemeriksa) melihat hasilmu.

Git yang menjaga keduanya tetap sama. Siklus yang akan kamu ulang terus:

```mermaid
flowchart LR
  A["Laptop: ubah berkas"] --> B["Simpan (Ctrl+S)"]
  B --> C["git status"]
  C --> D["git add"]
  D --> E["git commit -m 'SK-n: ...'"]
  E --> F["git push"]
  F --> G[("GitHub")]
  G -- "git pull" --> A
```

### 3.1 git clone: salin repo ke laptop

**Tujuan:** repo online-mu tersalin ke `Documents/proyek` di laptop.

`git clone` artinya **menyalin repo dari GitHub ke laptop**, lengkap dengan riwayatnya, dan sekaligus mengingat alamat
asalnya (supaya nanti `git push` tahu harus mengirim ke mana).

**Lakukan**
1. Di halaman repo barumu di GitHub, klik tombol hijau **Code** → tab **HTTPS** → klik ikon **salin** (dua kotak)
   di samping alamat yang berakhiran `.git`.

   ![Tombol Code, tab HTTPS, dan ikon salin alamat repo](docs/img/code-https.png)

2. Buka Git Bash, masuk ke folder kerjamu, lalu clone:
   ```bash
   cd ~/Documents/proyek
   git clone https://github.com/<username>/web-profil-<namapanggilan>.git
   # tempel alamat yang kamu salin (Shift+Insert), lalu Enter
   ```
3. Lihat hasilnya:
   ```bash
   ls
   # terlihat: web-profil-<namapanggilan>   ← folder baru hasil clone
   cd web-profil-<namapanggilan>
   ls
   # terlihat: LICENSE  README.md  css  docs  img  index.html
   ```

**Cek berhasil:** muncul folder baru `Documents/proyek/web-profil-<namapanggilan>` berisi berkas yang sama dengan di
GitHub. Terminal menampilkan `(main)` di ujung baris, artinya kamu sedang berada di dalam repo Git.

**Kalau macet**
- *`fatal: repository ... not found`*: alamat salah ketik, atau repo masih Private dan kamu belum login. Salin ulang
  alamat dari tombol **Code**.
- *`fatal: destination path ... already exists`*: kamu sudah pernah clone. Cukup `cd web-profil-<namapanggilan>`.

### 3.2 Buka proyek di VS Code

**Tujuan:** melihat dan mengubah berkas repo di VS Code.

**Lakukan** — pilih salah satu:
- Dari terminal yang sedang berada di folder repo:
  ```bash
  code .
  # "." artinya "folder ini"
  ```
- Atau dari VS Code: menu **File → Open Folder…** → pilih `Documents/proyek/web-profil-<namapanggilan>` →
  **Select Folder**. Bila muncul pertanyaan "Do you trust the authors…", klik **Yes, I trust the authors**.

**Kenali panel VS Code**

![Ilustrasi: panel Explorer, editor, dan terminal di VS Code](docs/img/ilustrasi-vscode-panel.png)

- **Explorer** (kiri): daftar berkas dan folder. Klik berkas untuk membukanya.
- **Editor** (tengah): tempat mengubah isi berkas. Titik bulat di tab berarti ada perubahan yang **belum disimpan**.
- **Terminal** (bawah, dari menu **Terminal → New Terminal**): terminal yang sudah berada di folder repo.

**Cek berhasil:** di panel Explorer terlihat `README.md`, `index.html`, folder `css`, `docs`, dan `img`.

**Kalau macet**
- *`code: command not found`*: pilihan "Add to PATH" tidak tercentang saat memasang VS Code. Pakai cara
  **File → Open Folder**, atau pasang ulang VS Code dengan pilihan itu.

### 3.3 Siklus harian: ubah, simpan, status, add, commit, push

Lima perintah ini kamu pakai di setiap modul. Pelajari artinya sekali, lalu ulangi.

| Langkah | Diketik di | Artinya | Kenapa |
|---|---|---|---|
| ubah + **Ctrl+S** | editor VS Code | menyimpan berkas di laptop | Git hanya melihat berkas yang sudah disimpan |
| `git status` | terminal, di folder repo | "berkas mana yang berubah?" | memastikan perubahanmu terdeteksi |
| `git add <berkas>` | terminal | menandai berkas untuk ikut commit | kamu memilih perubahan mana yang disimpan |
| `git commit -m "pesan"` | terminal | membuat titik simpan dengan pesan | riwayat yang bisa dibaca pemeriksa |
| `git push` | terminal | mengirim commit ke GitHub | supaya salinan online sama dengan laptop |

### 3.4 Commit pertamamu (SK-0)

**Tujuan:** README-mu memuat nama dan satu kalimat tentang dirimu, tersimpan sebagai commit `SK-0`, dan terlihat di GitHub.

**Lakukan**
1. Di VS Code, buka `README.md`. Di baris paling atas, ganti `Nama Kamu` dengan namamu.
2. Di bawah **## Tentang saya**, ganti `Satu kalimat tentang dirimu.` dengan kalimatmu sendiri.
   Contoh: `Saya siswa SMK jurusan TKJ yang sedang belajar membuat halaman profil dan menulis dokumentasi.`
3. Tekan **Ctrl+S**.
4. Di terminal (folder repo):
   ```bash
   git status
   ```
   Terlihat `modified:   README.md` berwarna merah: Git tahu berkas itu berubah, tetapi belum ditandai.
5. Tandai berkasnya:
   ```bash
   git add README.md
   git status
   ```
   Sekarang `modified:   README.md` berwarna hijau: siap ikut commit.
6. Buat commit:
   ```bash
   git commit -m "SK-0: Repo pertama saya"
   ```
   Terlihat ringkasan seperti `[main 1a2b3c4] SK-0: Repo pertama saya` dan `1 file changed`.
7. Kirim ke GitHub:
   ```bash
   git push
   ```
   **Pertama kali push**, Windows membuka jendela **Connect to GitHub**. Klik **Sign in with your browser**, lalu di
   browser klik **Authorize git-ecosystem** (atau masuk dulu ke GitHub bila diminta). Sesudah itu push berlanjut sendiri
   dan login ini diingat untuk berikutnya.

**Cek berhasil:** terminal menampilkan baris seperti `main -> main`. Buka repo-mu di GitHub dan muat ulang halaman:
README di bagian bawah halaman menampilkan namamu, dan di atas daftar berkas tertulis `SK-0: Repo pertama saya`.

**Kalau macet**
- *`nothing to commit, working tree clean`*: berkas belum disimpan (**Ctrl+S**) atau kamu mengubah berkas di folder lain.
- *`Author identity unknown`*: `git config` belum dijalankan. Kerjakan [1.5](#15-kenalkan-dirimu-ke-git-git-config).
- *Login gagal / `Permission denied` / `403`*: lihat [Kalau macet](#kalau-macet).

**Commit:** `SK-0: Repo pertama saya`

### 3.5 Melihat riwayat di GitHub

**Tujuan:** tahu cara melihat semua commit-mu, seperti yang dilakukan pemeriksa.

**Lakukan**
1. Di halaman repo, klik tulisan **commits** (jam kecil dengan angka, di kanan atas daftar berkas).
2. Terlihat daftar commit terbaru di atas, masing-masing dengan pesan, nama, dan waktu.
3. Klik salah satu pesan commit: terlihat baris yang ditambah (hijau) dan dihapus (merah).
4. Di terminal, riwayat yang sama bisa dilihat dengan:
   ```bash
   git log --oneline
   # contoh: 1a2b3c4 (HEAD -> main, origin/main) SK-0: Repo pertama saya
   ```

![Riwayat commit di GitHub](docs/img/riwayat-commit.png)

**Cek berhasil:** commit `SK-0: Repo pertama saya` ada di daftar, dengan nama akun GitHub-mu.

**Kalau macet**
- *Nama di commit bukan namamu / tanpa foto*: surel di `git config` berbeda dengan surel akun GitHub. Perbaiki
  ([1.5](#15-kenalkan-dirimu-ke-git-git-config)); commit berikutnya akan tercatat benar.

### 3.6 Latihan: perbaikan kecil sebagai commit kedua

**Tujuan:** mengulang siklus sekali lagi sampai lancar.

**Lakukan**
1. Perbaiki satu hal kecil di `README.md`, misalnya salah ketik atau kalimat yang kurang jelas. Simpan (**Ctrl+S**).
2. Ulangi siklusnya:
   ```bash
   git status
   git add README.md
   git commit -m "SK-0: perbaiki kalimat tentang saya"
   git push
   ```

**Cek berhasil:** di GitHub, daftar commit memuat dua commit SK-0, yang terbaru di atas.

### 3.7 git pull: ambil perubahan dari GitHub

**Tujuan:** laptopmu mendapat perubahan yang dibuat langsung di GitHub (mis. lewat github.dev atau tombol edit).

**Lakukan**
1. Di GitHub, buka `README.md` → ikon pensil (**Edit this file**) → tambahkan satu kata → **Commit changes…** →
   isi pesan `SK-0: coba ubah dari GitHub` → **Commit changes**.
2. Di terminal laptop:
   ```bash
   git pull
   ```

**Cek berhasil:** terminal menampilkan `1 file changed`, dan `README.md` di VS Code ikut berubah.

> **Kebiasaan baik:** jalankan `git pull` setiap kali mulai bekerja, terutama bila kamu juga memakai github.dev atau
> laptop lain. Ini mencegah galat `rejected (fetch first)` saat push.

---

## 4. Halaman profil siap pakai

`index.html` dan `css/style.css` **sudah jadi**. Kamu cukup mengganti teks, tautan, dan foto. Halaman ini netral bidang:
cocok untuk web, data, jaringan, FTTH, digital marketing, dan bidang lain.

### 4.1 Ganti teks dan foto

**Tujuan:** halaman profil berisi nama, judul singkat, dan fotomu.

**Lakukan**
1. Di VS Code, buka `index.html`. Cari baris yang diawali catatan `GANTI:`.
2. Ganti hanya **teks di antara tanda `>` dan `<`**:
   ```html
   <h1>Nama Kamu</h1>
   ```
   menjadi
   ```html
   <h1>Rina Andini</h1>
   ```
   Lakukan juga untuk `<title>`, judul singkat, bagian **Tentang saya**, dan **Keahlian**.
3. **Foto:** simpan fotomu (wajah jelas, latar rapi) ke folder `img` dengan nama `foto.jpg`. Lalu di `index.html` ubah
   `src="img/foto.svg"` menjadi `src="img/foto.jpg"`, dan isi `alt="Foto Rina Andini"`.
   Belum mau memakai foto? Biarkan ilustrasinya.
4. Tidak wajib: ganti warna utama di `css/style.css` pada baris `--warna-utama`.
5. Simpan semua berkas (**Ctrl+S**).

**Kalau macet**
- *Halaman berantakan sesudah diubah*: ada tanda `<`, `>`, atau `"` yang ikut terhapus. Tekan **Ctrl+Z** sampai
  kembali, lalu ubah teksnya saja.
- *Foto tidak muncul*: nama berkas tidak sama persis. `foto.JPG` dan `foto.jpg` dianggap berbeda. Ganti nama berkas
  menjadi huruf kecil semua.

### 4.2 Melihat hasil di laptop

**Tujuan:** melihat halaman sebelum dikirim ke GitHub.

**Lakukan** — pilih salah satu:
- **Klik dua kali** `index.html` di File Explorer: halaman terbuka di browser. Sesudah mengubah dan menyimpan berkas,
  tekan **F5** di browser untuk melihat perubahan.
- Atau pasang ekstensi **Live Server** di VS Code (ikon kotak-kotak **Extensions** di kiri → cari `Live Server` →
  **Install**), lalu klik kanan `index.html` → **Open with Live Server**. Halaman diperbarui sendiri setiap kali kamu
  menyimpan.

**Cek berhasil:** namamu, judul singkat, dan fotomu tampil. Perkecil jendela browser: tampilan menyesuaikan lebar layar.

**Commit**
```bash
git status
git add index.html img
git commit -m "SK-0: halaman profil berisi nama dan foto"
git push
```

### 4.3 Terbitkan dengan GitHub Pages

**Tujuan:** halaman profilmu bisa dibuka siapa pun di `https://<username>.github.io/web-profil-<namapanggilan>/`.

GitHub Pages adalah layanan gratis GitHub yang menerbitkan `index.html` di repo-mu sebagai halaman web.

**Lakukan**
1. Di GitHub, buka repo-mu → **Settings** (ikon roda gigi di deretan menu atas repo).
2. Di menu kiri, klik **Pages**.
3. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Pada **Branch**, pilih **main** dan folder **/ (root)**, lalu klik **Save**.

   ![Ilustrasi: Settings → Pages → Deploy from a branch → main → / (root) → Save](docs/img/ilustrasi-pages-settings.png)

5. Tunggu 1–2 menit, lalu muat ulang halaman **Settings → Pages**. Di bagian atas muncul
   **"Your site is live at https://<username>.github.io/web-profil-<namapanggilan>/"**. Klik **Visit site**.

**Cek berhasil:** halaman profilmu terbuka di alamat itu, juga dari HP. Setiap `git push` berikutnya ikut memperbarui
halaman ini dalam 1–2 menit.

**Kalau macet**
- *404 "There isn't a GitHub Pages site here"*: tunggu beberapa menit lagi; pastikan Source = main dan / (root); pastikan
  nama berkas tepat `index.html` (huruf kecil) di akar repo; repo harus **Public**.
- *Tampilan tanpa warna/gaya*: folder `css` atau berkas `style.css` berganti nama. Kembalikan ke `css/style.css`.

---

## 5. Markdown dasar untuk README

README ditulis dengan **Markdown**: teks biasa dengan beberapa tanda sederhana, yang ditampilkan rapi oleh GitHub.

| Kamu tulis | Tampil sebagai |
|---|---|
| `# Judul besar` | judul tingkat 1 |
| `## Judul bagian` | judul tingkat 2 |
| `**tebal**` | **tebal** |
| `- butir` | daftar berbutir |
| `1. langkah` | daftar bernomor |
| `[teks tautan](https://alamat)` | [teks tautan](https://github.com) |
| `![keterangan gambar](docs/img/gambar.png)` | gambar dari folder repo |

**Contoh sebelum dan sesudah** (bagian "Profil profesional" README):

Sebelum:
```markdown
## Profil profesional
- Halaman profil: https://USERNAME.github.io/web-profil-NAMA/
```
Sesudah:
```markdown
## Profil profesional
- Halaman profil: https://rinaandini.github.io/web-profil-rina/
- Profil BuktiKarya: https://buktikarya.id/contributors/rina-andini
```

Aturan kecil yang sering terlupa:
- Beri **satu baris kosong** sebelum dan sesudah daftar, tabel, dan blok kode.
- Nama berkas gambar huruf kecil tanpa spasi, mis. `docs/img/tampilan-hp.png`.
- Lihat hasilnya di VS Code dengan **Ctrl+Shift+V** (pratinjau Markdown) sebelum commit.

---

## SK-1 Standar Artikel & Blog

**Tujuan:** artikel pendek pertamamu terbit di blog, dan kerangkanya tersimpan di repo.

**Yang dikerjakan**
1. Kerjakan kuis Modul 1 di kursus Standar Karya.
2. Buka `docs/artikel.md`. Isi judul dan [kerangka 5 kalimat](#ide-artikel-kerangka-5-kalimat).
3. Kembangkan kerangka itu menjadi artikel di blog pribadi (Blogspot, Medium, WordPress, atau lainnya), sertakan satu
   tangkapan layar halaman profilmu atau repo-mu. Terbitkan.
4. Tulis tautan artikel yang terbit di `docs/artikel.md` dan di README bagian **Artikel saya**.

**Berkas yang diisi:** `docs/artikel.md`; README bagian **Artikel saya**.

**Commit**
```bash
git add docs/artikel.md README.md
git commit -m "SK-1: Standar Artikel & Blog"
git push
```

**Yang ditempel di BuktiKarya:** buka BuktiKarya → **Beranda** → ubin **Standar Karya** → Modul 1 → isian
**Artikel di Blog Pribadi** → tempel **tautan artikel yang sudah terbit** (bukan tautan repo) → **Kirim**.
(Bila organisasimu mengaktifkan **Artikel di Blog Edusoft**, ikuti petunjuk di isian itu.)

**Contoh hasil yang benar**

![Contoh SK-1: README bagian Artikel saya dan commit SK-1 di riwayat](docs/img/sk-1-artikel.png)

![Contoh isian Standar Karya di BuktiKarya](docs/img/sk-isian-buktikarya.png)

---

## SK-2 Standar GitHub & LinkedIn Profesional

**Tujuan:** identitas profesionalmu tersusun dalam tiga lapis yang saling menautkan: profil BuktiKarya, halaman profil
GitHub Pages, dan LinkedIn.

### Lapis 1 — Profil publik BuktiKarya sebagai identitas utama

Kenapa yang pertama? Di profil BuktiKarya-lah **bukti terverifikasi** milikmu dikumpulkan: karya yang sudah diperiksa
dan kemampuan yang sudah diputuskan. LinkedIn (Lapis 3) adalah identitas profesionalmu lintas bidang, dan tautannya
**wajib** di Standar Karya.

**Lakukan**
1. Masuk ke BuktiKarya → menu **Profil** (Edit Profil).
2. **Foto (URL):** tempel tautan foto profilmu. Cara termudah: pakai tautan fotomu di halaman profil GitHub Pages,
   mis. `https://<username>.github.io/web-profil-<namapanggilan>/img/foto.jpg`.
3. **Tentang:** kalimat pertama = **judul singkat**, contoh *"Web developer pemula · SMK Negeri Contoh"*. Lanjutkan
   dengan ringkasan 2–3 kalimat: bidangmu, yang sedang kamu kerjakan, dan yang ingin kamu kuasai. Jangan tulis alamat,
   nomor HP, atau data keluarga.
4. **LinkedIn (URL)** dan **GitHub (URL):** isi sesudah Lapis 3, atau sekarang bila sudah punya.
5. **Bidang** mengikuti kegiatan yang kamu ikuti; tidak perlu diisi sendiri.
6. Klik **Lihat seperti orang lain melihat** untuk memeriksa tampilan publiknya, lalu salin alamat profilmu
   (`https://buktikarya.id/contributors/<nama-kamu>`).

> Umurmu di bawah 18 tahun? Apa yang tampil di profil publik mengikuti izin wali. Ikuti saja yang tertulis di layar.

### Lapis 2 — Halaman profil GitHub Pages

**Lakukan**
1. Di `index.html`, bagian **Profil & kontak**: ganti tautan BuktiKarya dengan alamat profilmu dari Lapis 1, dan
   tautan GitHub dengan `https://github.com/<username>`.
2. Di bagian **Karya pilihan**: ganti `USERNAME` dan `NAMA` pada tautan repo dengan milikmu.
3. Di README bagian **Profil profesional**: isi ketiga tautan (halaman profil, BuktiKarya, LinkedIn).
4. Sebaliknya, di BuktiKarya → **Profil** → **GitHub (URL)**: tempel alamat halaman profilmu
   (`https://<username>.github.io/web-profil-<namapanggilan>/`) atau alamat akun GitHub-mu.
5. Pastikan halaman Pages sudah hidup ([4.3](#43-terbitkan-dengan-github-pages)).

### Lapis 3 — LinkedIn (wajib di Standar Karya)

**Lakukan**
1. Buat akun di https://www.linkedin.com/ (bila belum punya), atau rapikan yang sudah ada.
2. **Foto:** foto yang sama dengan halaman profilmu.
3. **Headline:** judul singkat yang sama, contoh *"Web developer pemula · SMK Negeri Contoh"*.
4. **About:** ringkasan 2–3 kalimat yang sama dengan BuktiKarya.
5. **Featured:** di profil LinkedIn klik **Add section → Recommended → Add featured → Add a link**, lalu tambahkan
   dua tautan: profil BuktiKarya-mu dan repo `web-profil-<namapanggilan>`.
6. Salin alamat profilmu (bentuknya `https://www.linkedin.com/in/<nama-kamu>`), tempel di README, di `index.html`, dan
   di BuktiKarya → **Profil** → **LinkedIn (URL)**.
7. Periksa dari jendela penyamaran (tanpa login) bahwa profilmu bisa dibuka publik.

Nanti setiap hasil terverifikasi bisa kamu bagikan ke LinkedIn langsung dari BuktiKarya.

**Berkas yang diisi:** `index.html` (Profil & kontak, Karya pilihan); README bagian **Profil profesional**.

**Commit**
```bash
git add index.html README.md
git commit -m "SK-2: Standar GitHub & LinkedIn Profesional"
git push
```

**Yang ditempel di BuktiKarya** (Beranda → ubin **Standar Karya** → Modul 2):
- **Tautan tempat karyamu disimpan:** alamat repo `https://github.com/<username>/web-profil-<namapanggilan>`.
- **Tautan profil profesional:** isi dengan alamat profil **LinkedIn**-mu (wajib). Learner di bawah 16 tahun yang
  belum boleh membuat akun LinkedIn: isi profil profesional lain yang bisa dibuka publik, sesuai petunjuk di layar.

**Contoh hasil yang benar**

![Contoh SK-2: halaman profil GitHub Pages yang hidup](docs/img/sk-2-pages.png)

![Contoh SK-2: README bagian Profil profesional dan commit SK-2 di riwayat](docs/img/sk-2-profil.png)

---

## SK-3 Standar Project & Dokumentasi

**Tujuan:** README repo-mu mengikuti standar dokumentasi project, sehingga orang lain paham isinya tanpa bertanya.

**Yang dikerjakan**
1. Kerjakan kuis Modul 3 di kursus Standar Karya.
2. Hapus **bagian panduan** dari README-mu: semua baris mulai dari garis tebal (`---` ganda) di bawah
   "Penggunaan AI" sampai akhir berkas. Panduan aslinya tetap ada di repo templat.
3. Isi README bagian **Proyek ini** dengan lima sub-bagian:
   ```markdown
   ## Proyek ini
   ### Masalah
   Satu–dua kalimat: kenapa halaman ini dibuat, untuk siapa.
   ### Fitur
   - Halaman profil dengan foto, judul singkat, keahlian, dan karya pilihan
   - Tampilan menyesuaikan layar HP
   ### Cara menjalankan
   1. Buka https://<username>.github.io/web-profil-<namapanggilan>/, atau
   2. Clone repo ini lalu klik dua kali index.html.
   ### Tangkapan layar
   ![Tampilan laptop](docs/img/tampilan-laptop.png)
   ![Tampilan HP](docs/img/tampilan-hp.png)
   ### Yang saya pelajari
   - ...
   ```
4. Buat dua tangkapan layar halamanmu (laptop dan HP) dan simpan di `docs/img/` dengan nama seperti di atas.
   Tangkapan di Windows: **Windows+Shift+S** → pilih area → buka aplikasi **Snipping Tool** → **Simpan**.
   Tampilan HP: di browser tekan **F12** → ikon HP/tablet (**Toggle device toolbar**) → pilih ukuran HP.

**Berkas yang diisi:** README bagian **Proyek ini**; `docs/img/tampilan-laptop.png`, `docs/img/tampilan-hp.png`.

**Commit**
```bash
git add README.md docs/img
git commit -m "SK-3: Standar Project & Dokumentasi"
git push
```

**Yang ditempel di BuktiKarya:** tidak ada (Modul 3 hanya kuis). Pemeriksa melihat hasilnya langsung di README.

**Contoh hasil yang benar**

![Contoh SK-3: README bagian Proyek ini dan commit SK-3 di riwayat](docs/img/sk-3-dokumentasi.png)

---

## SK-4 Standar Kolaborasi Tim

**Tujuan:** draf rencana kerja tim tersusun: siapa mengerjakan apa, kapan, dan bagaimana tim berkoordinasi.

**Yang dikerjakan**
1. Kerjakan kuis Modul 4 di kursus Standar Karya.
2. Isi `docs/rencana-tim.md`. Magang atau mengerjakan proyek sendirian? Susun rencana untuk tim tempat magang atau
   proyekmu.

**Berkas yang diisi:** `docs/rencana-tim.md`.

**Commit**
```bash
git add docs/rencana-tim.md
git commit -m "SK-4: Standar Kolaborasi Tim"
git push
```

**Yang ditempel di BuktiKarya:** Beranda → ubin **Standar Karya** → Modul 4 → isian **Draf Rencana Kerja Tim** → salin
isi `docs/rencana-tim.md` (tanpa judul catatan di atasnya) → tempel → **Kirim**.

**Contoh hasil yang benar**

![Contoh SK-4: docs/rencana-tim.md terisi dan commit SK-4 di riwayat](docs/img/sk-4-rencana-tim.png)

---

## SK-5 Etika Penggunaan AI dalam Proses Kerja

**Tujuan:** kamu menjawab tiga skenario etika AI dengan kalimatmu sendiri dan mencatat jujur penggunaan AI di repo ini.

**Yang dikerjakan**
1. Kerjakan kuis Modul 5 di kursus Standar Karya.
2. Di `docs/etika-ai.md`, salin ketiga skenario dari Modul 5 lalu tulis jawabanmu.
3. Di README bagian **Penggunaan AI**, tulis 2–3 kalimat: alat AI apa yang kamu pakai, untuk apa, dan bagian mana yang
   kamu tulis sendiri. Tidak memakai AI sama sekali? Tulis itu.

**Berkas yang diisi:** `docs/etika-ai.md`; README bagian **Penggunaan AI**.

**Commit**
```bash
git add docs/etika-ai.md README.md
git commit -m "SK-5: Etika Penggunaan AI"
git push
```

**Yang ditempel di BuktiKarya:** Beranda → ubin **Standar Karya** → Modul 5 → isian **Jawaban 3 Skenario Etika AI** →
salin ketiga jawaban dari `docs/etika-ai.md` → tempel → **Kirim**.

**Contoh hasil yang benar**

![Contoh SK-5: README bagian Penggunaan AI dan commit SK-5 di riwayat](docs/img/sk-5-etika-ai.png)

---

## Cara owner/pemeriksa mengecek

Pemeriksa membuka repo-mu dan mengecek lima hal, berurutan:
1. **Riwayat commit** (tombol *commits*): ada commit `SK-0` sampai `SK-5`, berurutan, atas nama akunmu.
2. **README bagian atas**: Tentang saya, Profil profesional (tiga tautan), Artikel saya, Proyek ini (lima
   sub-bagian), Penggunaan AI terisi.
3. **Berkas `docs/`**: `artikel.md`, `rencana-tim.md`, dan `etika-ai.md` terisi, dan isinya sama dengan yang kamu
   tempel di BuktiKarya.
4. **GitHub Pages hidup**: `https://<username>.github.io/web-profil-<namapanggilan>/` terbuka dan menautkan ke profil
   BuktiKarya-mu.
5. **Tautan di BuktiKarya** sama dengan yang tertulis di README.

Bandingkan dengan [contoh hasil akhir](#contoh-hasil-akhir) sebelum kamu mengirim.

---

## Kalau macet

**`fatal: not a git repository (or any of the parent directories): .git`**
- *Penyebab:* terminal tidak sedang berada di folder repo.
- *Perbaiki:* `cd ~/Documents/proyek/web-profil-<namapanggilan>`, lalu ulangi perintahmu. Tanda berhasil: muncul
  `(main)` di ujung baris terminal.

**Diminta login / `Permission denied` / `remote: Write access to repository not granted` / `403`**
- *Penyebab:* GitHub tidak menerima kata sandi akun untuk push, atau kamu login dengan akun lain.
- *Perbaiki:* saat jendela **Connect to GitHub** muncul, pilih **Sign in with your browser** dan login dengan akun
  pemilik repo. Bila tersimpan akun yang salah: tekan tombol Windows → ketik **Credential Manager** → **Windows
  Credentials** → hapus entri `git:https://github.com` → push lagi.

**`! [rejected] main -> main (fetch first)`**
- *Penyebab:* ada commit di GitHub yang belum ada di laptopmu (mis. dibuat di github.dev).
- *Perbaiki:* `git pull`, lalu `git push` lagi. Bila muncul jendela editor berisi pesan *Merge branch…*, simpan dan
  tutup saja (Ctrl+S lalu tutup tab).

**GitHub Pages menampilkan 404**
- *Penyebab:* Pages belum dinyalakan, masih diproses, sumbernya salah, atau repo Private.
- *Perbaiki:* periksa **Settings → Pages**: Source = *Deploy from a branch*, Branch = *main* dan */ (root)*. Tunggu
  2–5 menit. Pastikan `index.html` ada di akar repo dan repo **Public**.

**Lupa `git add`: commit kosong atau perubahan tidak ikut**
- *Tandanya:* `git commit` menampilkan `nothing added to commit`, atau di GitHub berkasmu belum berubah.
- *Perbaiki:* `git status` → `git add <berkas>` → `git commit -m "..."` → `git push`. Ingat urutannya: **simpan → add
  → commit → push**.

**Salah menulis pesan commit (belum di-push)**
- *Perbaiki:* `git commit --amend -m "SK-n: pesan yang benar"`. Sudah terlanjur di-push? Biarkan saja; buat commit
  berikutnya dengan pesan yang benar.

---

## Ide artikel: kerangka 5 kalimat

Kerangka untuk artikel blog atau unggahan LinkedIn. Sertakan satu tangkapan layar dan tautan repo:
1. Minggu ini saya membangun ______ (halaman profil, repo pertama) dari templat.
2. Bagian tersulit adalah ______, dan saya mengatasinya dengan ______.
3. Hal pertama yang saya pelajari: ______.
4. Hal kedua dan ketiga: ______ dan ______.
5. Hasilnya bisa dilihat di ______ (tautan halaman profil atau repo); berikutnya saya akan mencoba ______.

---

## Penutup dan cheatsheet

**Pola ini kamu ulang untuk setiap proyek berikutnya:** buat repo (dari templat atau kosong), clone ke
`Documents/proyek`, ubah → simpan → status → add → commit → push, tulis README yang jelas, dan tautkan hasilnya ke
profil BuktiKarya-mu. Ikut kelas lanjutan, mis. kelas web? Materinya ada di
[panduan-kelas-web](https://github.com/komarudin-syarif/panduan-kelas-web); kamu tetap bekerja di repo ini.

**Cheatsheet**

| Mau apa | Perintah | Diketik di |
|---|---|---|
| Aku di folder mana? | `pwd` | terminal |
| Lihat isi folder | `ls` | terminal |
| Pindah folder | `cd nama-folder` · naik: `cd ..` · ke rumah: `cd ~` | terminal |
| Buat folder | `mkdir nama-folder` | terminal |
| Kenalkan diri (sekali) | `git config --global user.name "Nama"` dan `git config --global user.email "surel"` | terminal, di mana saja |
| Cek pengaturan | `git config --list` (keluar: `q`) | terminal |
| Salin repo ke laptop | `git clone https://github.com/<username>/<repo>.git` | terminal, di `Documents/proyek` |
| Buka di VS Code | `code .` | terminal, di folder repo |
| Apa yang berubah? | `git status` | terminal, di folder repo |
| Tandai berkas | `git add nama-berkas` · semua: `git add .` | terminal, di folder repo |
| Simpan titik | `git commit -m "SK-n: pesan"` | terminal, di folder repo |
| Kirim ke GitHub | `git push` | terminal, di folder repo |
| Ambil dari GitHub | `git pull` | terminal, di folder repo |
| Lihat riwayat | `git log --oneline` (keluar: `q`) | terminal, di folder repo |
| Simpan berkas | **Ctrl+S** | VS Code |
| Pratinjau README | **Ctrl+Shift+V** | VS Code |

---

Gambar berlabel "Ilustrasi" adalah gambar penjelas, bukan tangkapan layar asli; gambar lain diambil dari repo contoh
fiktif [web-profil-contoh](https://github.com/komarudin-syarif/web-profil-contoh) (nama dan foto ilustrasi).
Lisensi: MIT. Repo ini tidak berisi data pribadi siapa pun.
