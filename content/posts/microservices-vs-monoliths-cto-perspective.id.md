---
title: 'Microservices atau Monolith: Apa yang Sebenarnya Diputuskan CTO'
excerpt: >-
  Usulan memecah sistem biasanya soal jumlah tim, jadwal rilis, dan siapa yang
  ditelepon jam dua pagi.
seoTitle: 'Microservices atau Monolith: Keputusan dari Sisi CTO'
seoDescription: >-
  Alasan teknis di balik usulan memecah sistem, biaya bulanannya, dan pertanyaan
  yang bisa pemilik bisnis ajukan sebelum menyetujuinya.
ctaTitle: Bawa sistem dan tim yang Anda punya sekarang
ctaDescription: >-
  Obrolan pertama gratis dan tanpa deck, langsung dengan engineer. Sebutkan
  sistemnya dan jumlah orang yang mengerjakannya. Kalau sampai discovery, bentuk
  sistem, biaya jalannya per bulan, dan rencana tertulisnya tetap milik Anda.
tags:
  - arsitektur sistem
  - microservices
  - biaya operasional
  - ukm
date: '2026-11-30'
updated: '2026-11-30'
category: software-development
author: tika-aurora
pillar: software-architecture-future-proofing-for-business-owners
image: >-
  https://images.unsplash.com/photo-1683322499436-f4383dd59f5a?ixid=M3w4MTQwNzl8MHwxfHNlYXJjaHwxfHxzZXJ2ZXIlMjByYWNrJTIwY2FibGVzfGVufDF8MHx8fDE3OTYwMDIwMTR8MA&ixlib=rb-4.1.0&w=1920&q=80&fm=jpg&fit=max
imageAlt: a bunch of blue wires connected to each other
imageCredit:
  name: Scott Rodgerson
  profileUrl: 'https://unsplash.com/@scottrodgerson?utm_source=arktik&utm_medium=referral'
  photoUrl: >-
    https://unsplash.com/photos/a-bunch-of-blue-wires-connected-to-each-other-PSpf_XgOM5w?utm_source=arktik&utm_medium=referral
quality:
  owner: 8
  ops: 7
  developer: 8
  voice: 7
  bahasa: 7
  rounds: 1
---
Kalau CTO atau developer Anda menyarankan sistemnya dipecah menjadi beberapa layanan, alasannya biasanya ada di cara tim bekerja. Berapa banyak orang yang harus saling menunggu sebelum bisa rilis, dan siapa yang ditelepon kalau ada yang mati jam dua pagi.

Argumen itu bisa Anda ikuti tanpa latar belakang teknis. Tanyakan berapa biaya menjalankan setiap pecahan per bulan, lalu siapa yang merawatnya setelah serah terima. Tanyakan juga bagian mana dari sistem yang memang berubah dengan kecepatan berbeda. Pilihan struktural lain yang sebaiknya Anda pegang sendiri ada di [panduan arsitektur software untuk pemilik bisnis](/blog/software-development/guides/software-architecture-future-proofing-for-business-owners/).

## Keputusannya ada di jumlah tim dan siapa yang jaga malam

Monolith berarti satu aplikasi: satu kode, satu tempat deploy, satu database utama. Microservices berarti aplikasi itu dipecah menjadi beberapa program kecil yang jalan sendiri-sendiri dan saling bicara lewat jaringan. Pesanan, pembayaran, dan laporan masing-masing jadi program terpisah.

Pemecahan itu lahir dari masalah organisasi. Di perusahaan dengan lima atau enam tim, semua orang menunggu satu jadwal rilis yang sama. Satu tim yang belum selesai menahan empat tim lainnya. Dengan layanan terpisah, masing-masing tim bisa merilis bagiannya sendiri hari itu juga tanpa minta izin tim lain.

Alasan kedua soal luas kerusakan. Kalau modul laporan bikin aplikasinya macet, pada monolith yang macet seluruh aplikasi, termasuk checkout. Selama macet itu, kasir tidak bisa menyelesaikan pesanan yang sudah di depan mata. Pada sistem terpisah, laporan bisa mati tanpa menghentikan pesanan yang masuk.

Dua kondisi itu nyata, dan dua-duanya mengandaikan beberapa tim dengan jadwal rilis sendiri. Sebagian besar UKM punya satu tim, kadang tiga orang, kadang satu developer dan satu vendor. Untuk tim sebesar itu, antrean rilis yang mau dipecahkan belum ada. Kami membahas versi pertanyaan ini dari sisi pembeli, mana yang cocok untuk ukuran bisnis Anda, di [tulisan soal microservices dibanding monolith](/blog/software-development/microservices-vs-monolith-which-fits-your-business/).

## Apa yang ditimbang seorang CTO ketika menyarankan pemecahan

Kemandirian rilis biasanya jadi alasan pertama. Tim pembayaran bisa memperbaiki satu bug tanpa menunggu pekerjaan tim gudang selesai diuji. Biayanya: setiap layanan butuh jalur rilis, pengujian, dan konfigurasinya sendiri. Satu jalur dikali enam layanan berarti enam hal yang harus dijaga tetap jalan.

Pertimbangan kedua soal isolasi kegagalan. Pemecahan mengurung kerusakan di satu tempat hanya kalau layanan itu tidak ikut mengubah data milik layanan lain. Di luar itu, yang bertambah justru jenis kerusakan baru. Dua program yang bicara lewat jaringan bisa gagal karena jaringannya, bukan karena programnya. Kegagalan jaringan antar bagian aplikasi sendiri tidak ada di sistem yang berjalan dalam satu proses.

Yang ketiga soal beban yang tidak merata. Kalau pencarian produk dipakai seribu kali lebih sering daripada halaman admin, memisahkannya memungkinkan Anda menambah kapasitas hanya di bagian yang panas. Pada satu aplikasi utuh, kapasitas naik untuk semuanya sekaligus, termasuk bagian yang sepi.

Yang terakhir soal rekrutmen, dan ini jarang diucapkan terang-terangan. Layanan kecil lebih mudah diserahkan ke developer baru, karena dia hanya perlu memahami satu kotak. Sisi lainnya, orang itu kini harus paham cara layanannya bicara dengan lima kotak lain. Kecuali alasan setiap pemisahan ditulis bersama kodenya, developer baru harus menebak cara enam kotak itu saling bicara.

Setiap pertimbangan tadi masuk akal. Untuk setiap alasan tadi, minta juga pasangannya: apa yang jadi lebih mahal kalau usulan ini disetujui.

## Tagihan yang tidak disebut di presentasi

Sistem yang dipecah butuh perkakasnya sendiri. Program yang tadinya memanggil fungsi di file sebelah sekarang memanggil lewat jaringan. Panggilan lewat jaringan bisa lambat, gagal, atau terkirim dua kali. Penanganan untuk ketiga kemungkinan itu harus ditulis sendiri di setiap layanan.

Log juga pecah. Satu pesanan yang bermasalah meninggalkan jejak di empat tempat, jadi butuh satu tempat terpusat untuk mengumpulkannya kembali. Monitoring ikut berkembang: yang dicek hidup atau mati bukan lagi satu aplikasi, melainkan enam, plus jalur di antaranya. Layanan pengumpul log dan monitoring itu ditagih bulanan, bukan sekali bayar di akhir proyek.

Tempat uji juga bertambah, yaitu salinan sistem yang dipakai mencoba perubahan sebelum dipakai pelanggan. Menguji perubahan yang melibatkan tiga layanan berarti menyalakan ketiganya di tempat uji, dan tempat uji itu ikut menghabiskan biaya server. Kami menjelaskan perkakas rilis dan pengujian otomatis yang dibutuhkan untuk mengurusnya dalam bahasa pembeli di [tulisan soal CI/CD untuk pemilik bisnis](/blog/software-development/ci-cd-explained-for-business-owners/).

Yang paling mahal, dan paling sulit diperkirakan, adalah mencari masalah yang melewati batas layanan. Pelanggan melapor statusnya tidak berubah, dan developer harus menelusuri apakah pesanannya sampai ke layanan pembayaran, apakah jawabannya kembali, dan apakah ada yang hilang di tengah. Jam penelusuran itu ditagihkan ke Anda, dan di sistem satu aplikasi penelusurannya jauh lebih pendek. Kami merinci biaya yang muncul ketika bentuk sistem tidak cocok dengan ukuran bisnisnya di [tulisan soal biaya nyata arsitektur yang buruk](/blog/software-development/real-cost-of-poor-system-architecture/).

## Pertanyaan yang bisa Anda ajukan tanpa paham teknologinya

Mulai dari kecepatan perubahan. Bagian mana dari sistem ini yang berubah setiap bulan, dan bagian mana yang tidak disentuh setahun? Pemecahan paling masuk akal di garis antara dua kecepatan itu, bukan di garis yang kelihatan rapi di diagram.

Lanjutkan ke kegagalan. Kalau layanan ini mati sendirian, pekerjaan mana yang berhenti di toko dan gudang, dan mana yang tetap jalan? Minta jawabannya dalam kalimat operasional, misalnya kasir masih bisa menerima pesanan tapi struk tidak tercetak.

Pertanyaan ketiga: untuk mengubah satu kolom di satu halaman, berapa tempat yang harus dibuka developer, dan berapa layanan yang harus dirilis ulang bersamaan? Kalau jawabannya empat tempat untuk satu perubahan kecil, batas-batasnya ditarik di tempat yang salah.

Minta dua angka berdampingan. Biaya server dan layanan pendukung per bulan untuk bentuk satu aplikasi, lalu angka yang sama untuk bentuk yang dipecah.

Terakhir, tanyakan siapa yang merawat semua ini kalau orang yang membangunnya tidak ada bulan depan, dan di mana alasan setiap pemisahan ditulis. Ajukan pertanyaan ini langsung ke engineer yang mengerjakan sistemnya, bukan lewat account manager yang meneruskannya.

## Bentuk tengah yang akhirnya dipakai sebagian besar bisnis

Yang biasanya cocok adalah satu aplikasi dengan batas internal yang jelas. Pesanan, stok, dan penagihan punya bagiannya sendiri di dalam satu kode, dengan aturan bahwa satu bagian tidak boleh mengubah isi bagian lain langsung. Bagi admin dan kasir, tampilannya tetap satu sistem yang dibuka dari satu link login. Rilisnya tetap satu, biaya jalannya tetap satu, tapi garis pemisahnya sudah ada.

Di atas itu, satu atau dua hal ditarik keluar kalau sifatnya memang berbeda. Kalau ikut di dalam, pekerjaan itu menyeret aplikasi utamanya. Pekerjaan terjadwal yang jalan tengah malam dan memakan banyak memori termasuk di situ. Begitu juga pemroses dokumen yang perlu waktu lama per file, atau integrasi dengan pihak ketiga yang lambat dan sering timeout.

Batas internal pantas dinaikkan menjadi layanan terpisah kalau tiga hal terjadi bersamaan. Bagian itu dipakai dengan intensitas yang jauh berbeda dari sisanya. Ia bisa mati tanpa menghentikan pekerjaan utama. Dan ada orang atau tim tersendiri yang mengurusnya. Kalau yang terpenuhi baru satu, biayanya lebih besar daripada manfaatnya.

## Menjaga keputusan tetap bisa diubah

Bentuk sistem tidak harus ditetapkan sekali untuk selamanya. Yang membuatnya bisa ditinjau ulang adalah catatan alasannya: kenapa pemroses dokumen dipisah, kenapa stok dan pesanan tetap satu, dan asumsi beban seperti apa yang dipakai saat itu. Kami menyimpan alasan semacam itu bersama kodenya, dan membangun dengan teknologi yang sudah umum dipakai. Jadi orang berikutnya mewarisi pertimbangannya juga.

Syarat kedua soal kepemilikan. Berapa pun jumlah pecahan sistemnya, kode, server, domain, dan semua akun terdaftar atas nama bisnis Anda sejak hari pertama. Menata ulang bentuk sistem tidak perlu izin siapa pun, dan tidak ada bagiannya yang bergantung pada kami tetap ada.

Yang ketiga soal cara memesannya. Ruang lingkup dan harga disepakati tertulis sebelum setiap tahap. Anda memutuskan bentuk sistem untuk tahap yang sedang dibayar, lalu meninjaunya lagi ketika beban atau jumlah orang di tim berubah. Kalau arahnya ternyata keliru, Anda berhenti setelah tahap mana pun tanpa perdebatan.

## Sebelum Anda menyetujui arsitekturnya

Bawa pertanyaan bentuk sistem ke tahap awal, sebelum ada yang menulis kode. Yang perlu Anda pegang tertulis adalah bentuknya dan biaya menjalankannya per bulan. Pastikan juga nama pemilik akun dan server sudah jelas, berapa pun pecahan sistemnya nanti.

Sebutkan saja sistem yang ada sekarang, berapa orang yang mengerjakannya, dan bagian mana yang paling sering diubah. Kita telusuri bersama apakah pemecahan memang menyelesaikan masalah yang ada, atau cuma menambah tagihan bulanan. Kalau memang ada yang pantas dibangun, discovery memberi rencana tertulis dan harga tetap untuk tahap pertama, dan dokumennya tetap milik Anda, lanjut atau tidak. Obrolan pertamanya gratis, tanpa deck, langsung dengan engineer. Gunakan formulir kontak yang membuka WhatsApp, atau kirim email ke hello@arktik.id.
