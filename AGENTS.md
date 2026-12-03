# website

Situs unduhan aplikasi NUMA (konversi not angka ke MIDI). Satu berkas: `index.html`.

## Tempat yang harus diisi pemilik

- Kedua installer, `NUMA-Setup.exe` (117 MB) dan `NUMA-Setup.msi` (122 MB), tidak disimpan di repo. GitHub menolak berkas di atas 100 MB, jadi keduanya menempel sebagai aset rilis dan sudah masuk `.gitignore`. Unggah ulang keduanya setiap kali membuat rilis baru.
- `index.html`: tombol unduh memakai `https://github.com/xrgsss/web-numa/releases/latest/download/<nama-berkas>`, jadi rilis baru tidak perlu mengubah HTML. Nama aset peka huruf besar-kecil, jadi nama berkas yang diunggah ke rilis harus persis `NUMA-Setup.exe` dan `NUMA-Setup.msi`. Kalau nama salah, tautannya 404.
- Unggah aset jangan lewat halaman rilis di browser: untuk berkas di atas 100 MB halaman itu gagal dengan pesan "Something went really wrong". `gh release create` juga putus di tengah dengan `http2: client connection force closed`. Yang berhasil: buat rilis draf dulu, unggah tiap berkas dengan `curl --http1.1 -T <berkas>` ke `https://uploads.github.com/repos/xrgsss/web-numa/releases/<id>/assets?name=<nama>`, lalu terbitkan drafnya. Rilis `v1.0.0` (id 438090890) dibuat dengan cara ini.
- `index.html`: versi yang tampil sekarang `1.0.0`, di hero dan di seksi Unduh. Samakan dengan nomor versi rilis sebelum situs dipublikasikan.
- `index.html`: `og:image` memakai `icon.png` secara relatif. Ganti ke URL absolut setelah situs punya alamat.
- `icon.png` harus tetap di folder yang sama dengan `index.html`. Berkas ini dipakai sebagai favicon, apple-touch-icon, tanda navigasi, dan og:image.
- Contoh notasi di halaman memakai contoh yang sama dengan tombol Muat Contoh di aplikasi (3 birama). Piano roll di hero adalah ilustrasi pemetaan pitch, bukan tangkapan layar aplikasi.

## Catatan teknis

- Ukuran berkas di halaman (117 MB dan 122 MB) dihitung dari berkas asli dalam satuan yang dipakai Windows Explorer. Ukur ulang kalau installer diganti.
- `icon.png` dipakai sebagai favicon, apple-touch-icon, tanda di navigasi, dan og:image. Berkas itu harus tetap berada di folder yang sama dengan `index.html`.
- Aksen halaman biru dari ikon: `#589dfb` di tema gelap dan `#1f47b8` di tema terang, dengan teks aksen `#8ab8ff` di tema gelap. Tombol utama putih dengan teks gelap, supaya biru tetap satu-satunya warna.
- Tema gelap dan terang memakai atribut `data-tema` di `<html>`, tersimpan di localStorage dengan kunci `numa-tema`. Nilai kontras tiap pasangan tercatat di `DESIGN.md`; ukur ulang dengan `skills/antislop-human/contrast-check.py` sebelum mengubah warna.
- Navigasi ponsel memakai kelas `js` di `<html>`: tanpa JavaScript, daftar menu tetap tampil dan tombol menu disembunyikan.
- Piano roll adalah elemen HTML/CSS, bukan gambar. Posisi blok diatur lewat `grid-row` dan `grid-column`.
- `.latar` adalah lapisan `position:fixed` berisi kisi dua `linear-gradient` di `::before`, 88px di desktop dan 64px di bawah 640px. Kisi itu sumbu pitch dan ketuk dari piano roll, bukan tekstur hiasan. Jangan menambah pola lain di atasnya, dan jangan memindahkannya ke dalam `main`.
- Tidak ada pendar di halaman. Jangan menambah `box-shadow` bercahaya, titik menyala, atau gradien pendar di tombol, panel, badge, atau batas. Aksen biru hanya warna isi blok nada, angka tahap, label format, dan penanda fokus.
- Tidak ada `backdrop-filter`, tidak ada kaca, tidak ada gradien halaman. Permukaan memakai `--permukaan`, `--permukaan-2`, dan `--permukaan-3` yang matte. Jangan mengembalikan kaca tanpa bertanya.
- Satu bayang di halaman, hanya di `.jendela` lewat `--bayang-jendela`. Panel lain rata dengan garis 1px.
- Sudut: jendela 16px, panel 14px, kontrol 10px, pil 999px hanya untuk tombol. Jangan memakai pil untuk panel atau tautan.
- Batas kontrol memakai `--garis-kontrol` (3.31:1 gelap, 3.42:1 terang) dan `--garis-aksi` (4.08:1 dan 3.95:1), diukur terhadap isinya sendiri. `--garis` dan `--garis-tebal` hanya untuk pemisah dan tepi panel, jangan dipakai sebagai batas kontrol.
- Navigasi adalah batang datar yang menempel di atas, tanpa pil dan tanpa blur. Transparan di puncak halaman; kelas `.menggulir` memasang latar `--bg` dan garis bawah setelah `scrollY > 8`. Panel menu ponsel memakai isi pekat `--permukaan`, bukan kaca, karena ia menumpuk teks halaman.
- `.menu-toggle` memakai `inline-flex` dengan `align-items`/`justify-content:center` dan `flex:none`. Tanpa `align-items`, kotak teks melar setinggi tombol dan label menempel di atas. Tanpa `flex:none`, tombol menyusut di batang flex. `line-height` harus ditulis setelah `font:inherit`, karena shorthand `font` meresetnya.
- Tautan aktif ditandai `aria-current` oleh IntersectionObserver di skrip bawah. Tanpa JavaScript tautan tetap berfungsi, hanya penandanya tidak ada.
- Animasi: `geser-kisi` (kisi satu sel per 40 detik), `masuk` (hero berurutan sekali saat muat), `sapu` (playhead sekali saat `.jendela.aktif`), `menu-masuk` (panel ponsel), dan `putar` (ikon tema). Judul hero memakai animasi numerik dari skrip: huruf berganti angka lalu kembali. Skrip mengukur lebar tiap kata pada teks asli lewat Range, membagi lebar itu ke sel huruf, dan mengecilkan angka dengan `scaleX` agar muat tanpa menimpa. Setelah selesai judul dikembalikan ke teks biasa dan `aria-label` dilepas. Semua hanya `transform`/`opacity` dan tidak menggeser tata letak. `prefers-reduced-motion` mematikannya lewat `animation:none !important` dan skrip judul tidak berjalan. Parallax kisi digerakkan JS hanya untuk `pointer:fine` dan tidak dipasang saat reduced-motion.
- Pita `.jendela` tidak memakai tiga titik lampu jendela tiruan. Isinya nama ilustrasi dan tiga bacaan aplikasi (tempo, birama, do), jadi pitanya membawa isi.

<!-- antislop:start -->
## antislop
For UI, copy, people, mobile layout, or code comments work, read `skills/antislop/SKILL.md` (core) and then the skill for the task:
- UI / visual: `skills/antislop-ui/SKILL.md`
- Copy & text: `skills/antislop-copywriting/SKILL.md`
- People: `skills/antislop-human/SKILL.md`
- Mobile / responsive: `skills/antislop-layoutmobile/SKILL.md`
- Code comments: `skills/antislop-code/SKILL.md`
Before starting, follow the core's "Two Usage Modes" section in strict order: explicit session instruction first, then global preference, then ask. A session instruction always wins. For a resolved mode, say `antislop active: <mode> (session override).` or `antislop active: <mode> (global preference).` once before presenting findings or making edits, using the actual mode and source. Acknowledging the user's request without naming the source does not replace this notice.
Only an explicit choice of antislop during or after selects a session mode. A request to review, audit, or avoid file edits does not select a mode; read the global preference in that case. Another skill's mode does not select antislop's mode.
If the mode is unresolved, ask during/after and end the response; wait for the answer before any UI review, planning, or concept. For read-only tasks, put the active-mode notice only at the start of the final answer, never in progress messages. For editing tasks, announce before the first edit and omit it from the final answer.
To update antislop later: download `antislop.md` again, or run `npx antislop-ai --update` if it was installed as skill folders.
<!-- antislop:end -->
