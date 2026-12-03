# DESIGN.md - NUMA (situs unduhan aplikasi)

Arah ini ditetapkan pemilik lewat referensi gelap total: dasar hampir hitam, kisi garis rambut, judul besar rata kiri, dan satu jendela aplikasi di bawahnya. Arah ini menggantikan arah "studio audio gelap" yang memakai kaca biru. Berkas ini mencatat arah baru supaya sesi berikutnya tidak menebak.

## Identitas
- Produk: NUMA, aplikasi desktop untuk mengubah not angka menjadi berkas MIDI (.mid).
- Audiens: penulis not angka, guru, dan pemain musik yang bekerja dengan notasi angka.
- Nada: tenang, teknis, jujur. Menampilkan isi panel aplikasi apa adanya, tanpa angka pengguna atau klaim yang belum terbukti.

## Palet
Netral gelap ditambah satu aksen biru dari ikon aplikasi. Tombol utama tidak memakai aksen: tombol itu putih, supaya biru tetap satu-satunya warna di halaman.

Gelap (bawaan, alasan: aplikasi desktop musik lazim dibuka di ruang kerja gelap, dan pemilik memilih arah ini):
- Dasar `#08080a`. Permukaan `#0e0e12`, pita jendela `#141419`, kontrol terangkat `#1b1b21`.
- Teks `#f4f4f5` (18.21:1 di atas dasar), teks redup `#a2a2a8` (7.88:1 di atas dasar, 7.59:1 di atas permukaan, 7.23:1 di atas pita).
- Aksen `#589dfb` (7.27:1 di atas dasar, 7.00:1 di atas permukaan), diambil dari ujung terang gradien ikon. Teks aksen memakai `#8ab8ff` (9.89:1 di atas dasar, 9.52:1 di atas permukaan) supaya angka tahap dan label kecil tetap terbaca. Teks di atas blok aksen `#08080a` (7.27:1).
- Tombol utama: isi `#f4f4f5`, teks `#08080a` (18.21:1). Hover `#ffffff`.

Terang:
- Dasar `#f6f6f7`. Permukaan `#ffffff`, pita `#fbfbfc`, kontrol terangkat `#f0f0f3`.
- Teks `#0b0b0d` (18.21:1 di atas dasar), teks redup `#54545b` (6.95:1 di atas dasar, 7.51:1 di atas permukaan, 7.26:1 di atas pita).
- Aksen sebagai teks memakai `#1f47b8` (7.33:1 di atas dasar, 7.92:1 di atas putih). Blok nada memakai `#1f47b8` dengan teks putih (7.92:1).
- Tombol utama: isi `#0b0b0d`, teks `#ffffff` (19.66:1). Hover `#25252d`.

Batas kontrol diukur terhadap isinya sendiri, bukan terhadap teks: garis kontrol 3.31:1 (gelap) dan 3.42:1 (terang), garis aksi 4.08:1 dan 3.95:1. Ketiganya di atas ambang 3:1 untuk batas komponen non-teks.

Aksen halaman diambil dari ikon aplikasi, jadi tanda produk dan warna antarmuka sefamili. Ikon tetap memakai gradien aslinya; jangan mengganti `icon.png` tanpa alasan.

## Kisi latar
Kisi 1px dengan jarak 88px di desktop dan 64px di ponsel, satu langkah kontras di atas dasar (`rgba(255,255,255,.035)` gelap, `rgba(0,0,0,.045)` terang).

Alasannya bukan hiasan: piano roll di aplikasi adalah bidang pitch kali ketuk, jadi kisi halaman memakai sistem koordinat produk yang sama dengan isi jendela di bawahnya. Kisi tidak boleh dipakai sebagai tekstur di dalam seksi atau di dalam panel.

Kisi bergeser pelan ke kanan bawah, satu sel per 40 detik, lewat `transform` pada `.latar::before`. Lapisan itu dilebihkan satu sel di keempat sisi, dan polanya berulang tiap sel, jadi titik kembali ke awal tidak terlihat. Hanya `transform` yang dianimasikan; `prefers-reduced-motion` mematikannya.

## Material
Semua permukaan matte. Tidak ada `backdrop-filter`, tidak ada kaca, tidak ada gradien halaman.

- Panel: isi `--permukaan`, garis 1px `--garis`, sudut 14px.
- Jendela aplikasi: isi `--permukaan`, pita `--permukaan-2`, garis 1px `--garis-tebal`, sudut 16px.
- Satu bayang di halaman, hanya di jendela: `0 50px 90px -30px rgba(0,0,0,.9)`. Panel lain rata.
- Sudut: jendela 16px, panel 14px, kontrol 10px, pil 999px khusus tombol. Pil hanya untuk tombol, tidak untuk panel, tautan, atau input.
- Jendela tidak memakai tiga titik lampu jendela tiruan. Pitanya berisi nama ilustrasi dan tiga bacaan yang memang ditampilkan aplikasi (tempo, birama, do), jadi pitanya membawa isi, bukan kostum.

## Tipografi
- Judul dan teks: Archivo. Alasan: grotesk lebar dengan ujung tegas, terasa seperti label peralatan, bukan font antarmuka bawaan.
- Data dan notasi: IBM Plex Mono. Alasan: dipakai untuk tempo, birama, nama berkas, status panel, dan dokumen not angka, jadi teks teknis punya suara sendiri.
- Judul hero: bobot 800, tinggi baris 0.98, jarak huruf -0.04em, lebar maksimal 10.5em supaya pecah jadi dua baris. Judul seksi: bobot 700, -0.03em.

## Dial
ENERGY 3 (kontras tajam, judul besar, satu warna terang) / RHYTHM 2 (hero lalu jendela, daftar tahap bergaris, pasangan dokumen dan langkah, daftar unduh) / MOTION 2 (hero masuk berurutan, kisi bergeser dan mengikuti kursor, playhead menyapu sekali, umpan balik mikro).

MOTION 2 karena pemilik meminta halaman terasa hidup. Semua gerak berhenti sendiri; tidak ada yang berulang kecuali kisi, dan tidak ada elemen antarmuka yang bergerak tanpa dipicu.

## Gerak
- Hero masuk sekali saat muat: judul, subjudul, aksi, meta, lalu jendela. Masing-masing naik 12px dan muncul dalam 500ms, jeda 70ms. Tujuannya menetapkan urutan baca. Seksi lain tidak ikut beranimasi.
- Judul hero memakai animasi numerik: setiap huruf sempat berganti angka selama sekitar 0.9 detik, lalu kembali ke huruf aslinya dari kiri ke kanan. Lebar tiap kata diukur dari teks asli sebelum dipecah, lalu dibagi ke huruf-hurufnya, jadi pemenggalan baris tidak berubah. Angka diskalakan horizontal agar muat di sel hurufnya, jadi tidak ada angka yang saling menimpa. Setelah selesai judul dikembalikan ke teks biasa. Pembaca layar membaca `aria-label` yang berisi teks asli selama animasi, dan tanpa JavaScript atau saat reduced-motion judul tetap teks biasa.
- Kisi bergeser satu sel per 40 detik, diagonal, dan mengikuti kursor paling jauh 8px. Parallax hanya dipasang di perangkat berkursor presisi.
- Playhead piano roll menyapu dari ketuk 1 ke 16 dalam 4.5 detik, sekali, saat jendela 40% terlihat, lalu berhenti. Itu perilaku aplikasi sendiri, jadi ilustrasinya menjadi demo kecil.
- Umpan balik: tombol turun 1px saat ditekan, ikon tema berputar 180 derajat saat diganti, panel menu ponsel turun 6px saat dibuka.
- Semua gerak hanya `transform` dan `opacity`, tidak menggeser tata letak. `prefers-reduced-motion` mematikan semuanya, termasuk parallax yang tidak dipasang sama sekali.

## Motif identitas
Kisi piano roll. Kisi adalah sumbu pitch dan ketuk yang sama dengan isi aplikasi, dan satu-satunya pola di halaman. Angka tahap 01 sampai 05 mengikuti penomoran panel di aplikasi.

## Navigasi
Batang datar menempel di atas, transparan saat di puncak halaman supaya menyatu dengan hero dan kisi, lalu memakai latar `--bg` dan garis bawah 1px setelah halaman digulir. Tanpa pil dan tanpa blur. Isinya: ikon dan nama di kiri, dua tautan, tombol Unduh berbentuk pil putih, lalu tombol tema berisi dengan garis di ujung kanan. Tautan dan tombol tema 44px. Tautan aktif ditandai `aria-current` lewat IntersectionObserver; tanpa JavaScript tautan tetap berfungsi, hanya penandanya tidak ada.

Di ponsel, tautan dan tombol Unduh turun ke panel terpisah di bawah batang. Panel memakai isi pekat `--permukaan` dengan garis `--garis-tebal`, bukan kaca, karena ia menumpuk teks halaman.

## Ponsel
- Semua kontrol minimal 44px.
- Aksi utama di hero melebar penuh di bawah 520px; tautan `.msi` tetap selebar teksnya.
- Titik cahaya disembunyikan di bawah 980px, kisi mengecil ke 64px di bawah 640px.
- Kolom label piano roll 52px. Di bawah 520px huruf solfège di dalamnya disembunyikan dan angka di dalam blok nada dinolkan, supaya blok selebar 17px tidak pecah.
- Dokumen not angka memakai `overflow-x:auto`; baris `1 2 3 4 | 5 - 5/ 6/ | 7' 0 1'' - |` tidak boleh memaksa halaman melebar.
- Jendela tidak memaksa lebar: lebar mengikuti `.wrap`, dan pitanya membungkus di layar sempit.

## Batasan yang dijaga
- Tidak ada pendar dan tidak ada titik cahaya di halaman. Keduanya dihapus atas permintaan pemilik.
- Satu panah di halaman, hanya pada tautan `.msi`, karena arahnya memang ke bawah halaman. Tombol unduh tidak memakai panah.
- Tidak ada angka versi karangan. Versi yang tampil sekarang 1.0.0 dan perlu dikonfirmasi pemilik. Ukuran berkas dihitung dari berkas installer asli di folder situs (117 MB dan 122 MB).
- Seksi unduh menyajikan dua format sebagai daftar dua baris, bukan dua kartu kembar: format, kegunaan, nama berkas, ukuran, lalu tombol. Tombol `.exe` berisi putih, tombol `.msi` bergaris, karena `.exe` adalah jalur yang dipakai mayoritas orang.
- Tema terang dan gelap sama-sama lengkap; pilihan tersimpan di localStorage dengan kunci `numa-tema` dan mengikuti preferensi sistem pada kunjungan pertama.
- Piano roll di hero adalah ilustrasi pemetaan pitch, bukan tangkapan hasil konversi, dan labelnya harus tetap ada. Isi panel di seksi fitur adalah teks keadaan kosong dari aplikasi, bukan data karangan.
- `og:image` masih relatif dan perlu diganti URL absolut setelah situs punya alamat.

## Catatan override
- R-07 (kisi latar) dipakai dengan alasan tertulis di atas: kisi adalah sumbu produk, bukan tekstur.
- R-13 (pendar) tidak dipakai sama sekali: tidak ada pendar di halaman. Aksen biru hanya muncul sebagai warna isi blok nada, angka tahap, label format, dan penanda fokus.
- R-30 (meniru produk lain) tidak berlaku sebagai pelanggaran karena pemilik meminta arah ini. Yang diambil bahasa visualnya; isi jendela tetap piano roll NUMA dan teksnya tetap bahasa Indonesia.
- R-10 (kaca) tidak lagi dipakai di halaman ini, jadi override lama untuk kaca tidak berlaku.
