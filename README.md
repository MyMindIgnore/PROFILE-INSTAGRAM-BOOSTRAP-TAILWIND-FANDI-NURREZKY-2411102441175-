BOOSTRAP

1. Mengapa memilih konfigurasi col tertentu untuk tiap breakpoint?
alasan utamanya supaya nyaman dilihat dan nyaman dipakai di semua perangkat dari hp smpai ke layar monitor yang lebi besar
- Di HP (col-12): Layar HP kan sempit Jadi, aku pasang 1 kolom aja biar fotonya kelihatan jelas dan gede
- Pengguna tinggal scroll ke bawah aja, persis kayak pakai aplikasi Instagram beneran.
- Di Desktop (col-lg-3): Di laptop atau PC, layarnya paling luas. Pakai 4 kolom itu udah pas
- Pengguna bisa langsung lihat banyak foto sekaligus.

2. Gimana caranya tombol Follow/Edit Profile dibikin gampang diakses di HP?
Kunci dari pertanyaan ini adalah ergonomi, terutama kemudahan jangkauan ibu jari disaat memakai ponsel, pengguna umumnya memegangnya dari bawah sehingga area bawah layar adalah yang paling mudah diakses.
jadi cara pendekatannya yang baik adalah memindahkan tombol-tombol tersebut ke bawah bio pada tampilan mobile, tetapi tetap menempatkannya di samping nama profil pada layar yang lebih besar.
Anda dapat mencapainya dengan menggunakan utilitas (ORDER) dari Bootstrap.

3. Jika postingan bertambah jadi 50, apa potensi masalah dan bagaimana solusi gridmu mengatasinya?
kalau ada 50 postingan lebih, bakal ada dua masalah besar:
- Loading-nya Lemot: Halaman web bakal berat banget karena harus memuat 50+ gambar sekaligus.
- Bikin Capek Scroll: Bayangin harus scroll sepanjang apa untuk lihat foto paling bawah atau sampai ke footer ga praktis

grid Bootstrap ga secara langsung menyelesaikan masalah ini, tapi grid ini jadi pondasi buat solusinya. Solusinya pake Pagination (penomoran halaman).
jadi, postingannya aku pecah, misalnya 12 foto per halaman. Nanti di bagian bawah galeri ada tombol angka 1, 2, 3, 4, 5... untuk pindah halaman.


TAILWIND

1. Jelaskan keputusan grid-cols/gap ditiap breakpoint — kenapa begitu?
Saya pake grid-cols-1 dan gap-4. Alesannya, layar hape kan sempit, jadi kalo fotonya dibikin satu kolom, ukurannya bisa lebih gede dan jelas diliat. gap-4 saya pake biar ada jeda yang enak diliat antar foto.
Di Tablet (md:): Saya ganti jadi md:grid-cols-3 dengan gap-1. Di ukuran tablet, nampilin 3 kolom itu pas, nggak terlalu rame dan nggak terlalu kosong. Jaraknya saya pepetin pake gap-1 biar dapet feel kayak galeri Instagram asli yang fotonya nempel-nempel.
Di Desktop (lg:): Saya naikin lagi jadi lg:grid-cols-4 (atau lg:grid-cols-5, sesuai kodemu) dan tetap pake gap-1. Layar desktop kan luas banget, jadi nampilin lebih banyak foto sekaligus bikin experience-nya lebih oke. Pengguna bisa liat lebih banyak konten tanpa perlu banyak scroll."

2. Bagaimana kamu memanfaatkan utility responsive Tailwind untuk memecahkan masalah layout yang muncul di mobile?
Info Profil Berantakan: Awalnya, foto profil, username, dan statistik (follower, following) saya jejerin ke samping pake flex flex-row. Di desktop sih oke, tapi di hape jadi mepet-mepet banget. Solusinya, saya bikin jadi default-nya flex flex-col items-center (numpuk ke bawah, rata tengah), terus baru di layar medium ke atas saya ubah jadi md:flex-row. Jadinya, di hape rapi ke bawah, di tablet/desktop rapi ke samping.
Tombol Kegedean: Tombol 'Follow' sama 'Message' kalo dijejerin di hape makan tempat banget. Solusinya, saya kasih class w-full di kedua tombol itu sebagai default. Jadi di hape, tombolnya bakal memanjang full selebar layar dan otomatis numpuk ke bawah. Pas di layar md ke atas, baru saya kasih md:w-auto biar lebarnya ngikutin teks aja.
Teks Header Kekecilan: Nama username di header, kalo pake ukuran teks yang sama, di desktop jadi keliatan kecil. Jadi, saya pake text-2xl sebagai default buat hape, terus saya gedein lagi pake lg:text-4xl buat layar yang lebih besar."

3. Jelaskan trade-off antara memakai banyak utility classes vs membuat component CSS tersendiri
Setelah pake Tailwind di project ini, saya jadi ngerti soal trade-off antara pake banyak utility class dibandingin bikin komponen CSS sendiri.
Plusnya
kerja makin cepat ga perlu bolak-balik file HTML-CSS buat ganti warna, ukuran, spasi, tinggal ketik class di HTML.
ga Pusing Mikirin nama Nggak ada lagi mikirin nama class yang bagus kayak .profile-card-header-button.
aman dari bug Styling-nya lokal di elemen itu aja, jadi kecil kemungkinan ngerusak tampilan bagian lain.


