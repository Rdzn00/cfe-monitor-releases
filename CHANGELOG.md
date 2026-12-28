# 📋 Sejarah perubahan

Versi terkini di bahagian atas. Setiap versi boleh dipasang terus di atas versi sebelumnya; page, tetapan dan rekod trip kekal.

> ⚠️ Semua versi beta telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menggunakannya pada beberapa buah Proton Preve (CFE turbo dan NA), sebuah Proton Suprima S turbo dan sebuah Perodua Alza 1.5. Lakukan ujian pertama semasa kereta berhenti.

## 1.0-beta3.4

**28 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.4.apk)

![Beta 3.4: dashboard pada player melalui kabel USB, dan page Tetapan baharu pada telefon](gambar/beta3.4.png)

### 🔌 Adapter kabel USB

- Adapter ELM327 jenis kabel USB kini boleh disambungkan terus pada player atau telefon Android. Bluetooth tidak diperlukan.
- Pasangkan kabel, buka **Sambung adapter**, kemudian pilih kabel tersebut. App mencari kelajuan kabel secara automatik dan mengingatinya.
- Cip yang disokong: FTDI, CH340, CP210x, PL2303 dan CDC.
- Jika kabel tercabut, semua bacaan terus menjadi "––". Selepas dipasang semula, app menyambung sendiri dan meneruskan trip yang sama.

### ⚡ Bacaan lebih laju

- Pada kereta yang mempunyai beberapa komputer, gauge kini membaca komputer enjin sahaja. Pada dua kereta penguji, bacaan meningkat kira-kira 40%: 5.1 kepada 7.4 dan 8.4 kepada 11.6 bacaan sesaat.
- Kod fault masih dibaca daripada semua komputer.
- App menyambung sehingga 4.6 saat lebih cepat pada adapter yang tidak menjawab tiga bacaan serentak.
- Bacaan yang diasingkan kini dicuba bergabung semula, supaya kelajuan pulih selepas gangguan.

### ⚙️ Page Tetapan baharu

- Tetapan kini disusun dalam tujuh kumpulan: Umum, Paparan, Amaran enjin, Amaran pilihan, Pembantu turbo, Trip & player, serta Update & info. Setiap kumpulan muat dalam satu skrin pada saiz tulisan biasa.
- Pada player, senarai kumpulan berada di kiri dan isinya di kanan.
- Semua tetapan lama kekal, bersama nilai yang telah anda simpan.

### 🔄 Pembetulan

- Kelajuan dan bacaan lain tidak lagi hilang selama beberapa minit selepas sambungan lemah seketika.
- Amaran enjin terlalu panas tidak lagi terhenti kerana coolant menunggu giliran pada adapter yang perlahan.
- Senarai data tidak lagi kosong pada sesetengah adapter.
- Satu jawapan yang tercicir semasa menyambung tidak lagi menjadikan bacaan perlahan sehingga sambungan tamat.

### 💬 Laporan dan mesej

- Butang **Salin laporan** kini berada di bahagian atas page Adapter, di sebelah **Uji semula**.
- Laporan kini menyatakan jenis kabel USB, bilangan komputer kereta yang menjawab dan alamat setiap satu.
- App memaklumkan apabila adapter tidak menjawab seperti ELM327, contohnya adapter yang dibuat untuk aplikasi pengeluarnya sahaja.

### 🧪 Percubaan: K-line

- Jika ECU tidak ditemui melalui carian biasa, app mencuba K-line (ISO 14230 dan ISO 9141-2) secara terus. Fungsi ini belum terbukti pada mana-mana kereta. Kereta yang memerlukan kod khas pengeluar masih tidak dapat dibaca.

Kabel USB dan bacaan yang lebih laju telah dicuba oleh penguji pada kereta sebenar melalui versi percubaan. K-line, pembetulan di atas dan page Tetapan baharu telah diuji dengan kereta simulasi dan emulator sahaja.

## 1.0-beta3.3

**26 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.3.apk)

![Pembukaan baharu CFE Monitor pada player kereta dan telefon](gambar/beta3.3.gif)

### 🌡️ Pembetulan bacaan coolant dan amarannya

- Coolant, kelajuan, throttle dan suhu udara masuk tidak lagi hilang pada kereta yang menjawab dua bacaan serentak tetapi tidak menjawab tiga. Sebelum ini, bacaan tersebut kerap menjadi "––".
- Amaran enjin terlalu panas kini kekal aktif pada kereta tersebut. Sebelum ini, amaran itu senyap selama bacaan coolant kosong.
- App menguji berapa bacaan serentak yang dijawab oleh kereta semasa menyambung. Kereta yang menjawab tiga bacaan mengekalkan kelajuannya.
- Bacaan yang tidak dijawab bersama bacaan lain terus diminta semula secara berasingan.

Pembaikan ini berdasarkan laporan seorang penguji CFE Turbo, dan telah diuji dengan kereta simulasi yang meniru laporan tersebut. Ia belum diuji pada kereta sebenar.

### ✨ Pembukaan baharu

- Logo menyala, bilah dial terbuka sehingga zon merah, kemudian dial dan logo bergerak ke kedudukannya pada dashboard. Animasi ini mengikut warna dial pilihan anda.
- Animasi dimainkan sekali setiap kali app dimulakan. Sambungan ke adapter berjalan pada masa yang sama.
- Sentuh skrin untuk melangkaunya. Amaran enjin juga menamatkannya serta-merta.
- Animasi tidak dimainkan jika animasi dimatikan dalam tetapan Android.

### 🔄 Pembetulan dan laporan

- Angka FPS tidak lagi berganda pada telefon yang melaporkan setiap frame dua kali, contohnya 240 fps pada skrin 120 Hz.
- Baris FPS kini dipaparkan dalam English apabila app menggunakan English.
- **Salin laporan** kini menyatakan had bacaan serentak dan bacaan yang perlu diminta secara berasingan.

## 1.0-beta3.2

**25 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.2.apk)

![Beta 3.2: amaran kelajuan dan boost pada player kereta, dan tetapannya pada telefon](gambar/beta3.2.png)

### 🚨 Amaran kelajuan dan boost

- Tetapkan had kelajuan dan had boost anda sendiri dalam **Tetapan → Amaran pilihan**. Kedua-duanya dimatikan pada asalnya.
- Apabila had dicapai, bar kuning dan tiga bip pendek muncul selama 4 saat, kemudian senyap sendiri. Angka tersebut kekal merah selagi melebihi had.
- Had boost mengikut unit pilihan anda, bar atau psi. Amaran boost hanya tersedia untuk enjin turbo.
- Amaran enjin, seperti suhu coolant, sentiasa didahulukan dengan skrin merah dan bunyi yang berbeza.

### 🔌 Adapter murah lebih serasi

- App kini meminta data dalam saiz yang lebih mudah dikendalikan oleh adapter ELM327 murah.
- Keupayaan adapter diuji semasa menyambung, supaya adapter yang baik mengekalkan kelajuannya.
- Adapter yang tidak menjawab arahan pilihan tidak lagi menggagalkan sambungan.

### 📺 Lebih kemas pada player Android

- Bar sistem player kekal tersorok semasa tetapan gauge, **Tambah page** atau helaian lain dibuka, jadi page tidak lagi teranjak.
- Pada Android 10 ke bawah, page kini menggunakan skrin penuh tanpa jalur kosong di bahagian atas dan bawah.
- Notifikasi amaran tidak lagi timbul di atas dashboard semasa app sedang dibuka. Semasa app lain digunakan, notifikasi itu masih muncul.
- Ayat Bahasa Melayu dalam app telah dikemaskan supaya lebih jelas dan konsisten.

### 🔄 Pembetulan dan laporan

- Ujian adapter yang terganggu tidak lagi meninggalkan angka "0.0 bacaan sesaat". App memaklumkan bahawa adapter sempat senyap dan boleh diuji semula.
- **Salin laporan** kini memuatkan perbualan dengan adapter, supaya masalah sambungan lebih mudah dikenal pasti. Laporan tidak mengandungi nama, nombor plat atau alamat Bluetooth.

## 1.0-beta3.1

**24 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.1.apk)

![Beta 3.1: km/L atau L/100km, bar atau psi](gambar/beta3.1.png)

### ⛽ Unit pilihan anda

- Guna minyak dalam km/L atau L/100km, dan boost turbo dalam bar atau psi.
- Unit ditukar dengan menekan gauge tersebut sekali, atau melalui **Tetapan → Unit**.
- Purata trip, rekod trip dan pemasa pecutan memaparkan unit yang dipilih.
- Puncak boost dalam senarai trip dan larian kini dipaparkan bersama unitnya.
- Fail CSV kekal dalam L/100km dan bar, supaya rekod lama dan baharu boleh dibandingkan.

### 👆 Perubahan cara guna

- Pada page pilihan anda, tahan gauge minyak atau boost untuk mengubah gaya atau saiz, atau membuangnya. Gauge lain masih dibuka dengan sekali tekan.

### 🔄 Pembetulan

- Muat turun update yang dibatalkan semasa internet perlahan tidak lagi merosakkan muat turun seterusnya.

## 1.0-beta3

**24 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.apk)

![Beta 3: Mod NA, kos minyak dalam RM dan peringatan servis](gambar/beta3.png)

### 🚗 Mod NA

![Page Utama untuk enjin CFE Turbo di sebelah page Utama untuk enjin NA](gambar/beta3-enjin.png)

- Pilihan enjin CFE Turbo atau NA pada kali pertama app dibuka, dan dalam Tetapan.
- Untuk enjin NA, bar boost digantikan dengan beban enjin, page Turbo dengan page Minyak, dan pembantu turbo dengan panduan memanaskan enjin.
- Graf trip, pemasa pecutan, mod demo dan anggaran minyak turut menyesuaikan diri dengan enjin yang dipilih.
- Page yang telah anda ubah sendiri tidak disentuh.

### ⛽ Kos minyak dalam RM

![Kos satu trip pada player kereta, dan jumlah kos bulanan pada telefon](gambar/beta3-kos.png)

- Kos setiap trip, sen setiap km dan jumlah setiap bulan, berdasarkan harga seliter yang anda masukkan.
- Trip lama mengekalkan harga pada hari trip itu direkod.
- Anggaran boleh dibetulkan menggunakan resit antara dua isian tangki penuh. Angka resit yang terlalu jauh berbeza ditolak tanpa mengubah kiraan.

### 🔧 Peringatan servis

![Senarai servis pada telefon, dan peringatan minyak enjin pada player kereta](gambar/beta3-servis.png)

- Peringatan untuk minyak enjin, minyak CVT dan plug, mengikut jarak atau tempoh.
- Jarak setiap trip ditambah pada odometer yang anda masukkan. Odometer boleh dibetulkan pada bila-bila masa.
- Jarak servis asal boleh diubah, atau dimasukkan daripada pelekat servis bengkel.
- Peringatan tidak dipaparkan semasa kereta bergerak.

### ✨ Penambahbaikan

- Papan nombor bersaiz besar, supaya papan kekunci player tidak menutup skrin.
- Unit gauge tidak lagi terpotong pada skrin player 1024x600.

## 1.0-beta2.1

**23 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta2.1.apk)

### 🔄 Update dalam app

- App menyemak versi baharu apabila dibuka dengan sambungan internet, atau melalui **Tetapan → Semak update**.
- Saiz, cap jari dan tandatangan setiap fail disemak sebelum pemasangan dibuka.
- Notis update tidak dipaparkan semasa kereta bergerak atau trip sedang direkod.
- Akses internet digunakan untuk update sahaja. Data kereta tidak dihantar.

Pengguna versi 1.0-beta2 dan ke bawah perlu memasang versi yang lebih baharu secara manual sekali sahaja.

## 1.0-beta2

**23 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta2.apk)

- **📈 Rekod trip:** bermula dan tamat secara automatik mengikut enjin, dengan graf, main semula dan eksport CSV.
- **🏁 Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h, dengan perbandingan larian terbaik.
- **🌀 Pembantu turbo:** had RPM semasa enjin sejuk, dan kiraan detik sebelum enjin dimatikan.
- **🌐 Bahasa:** Bahasa Melayu dan English, termasuk 143 kod fault.
- **📺 Player kereta:** susun atur melintang untuk skrin 800x480 hingga 1280x720.
- **🔔 Amaran:** kini berbunyi juga semasa app merekod di belakang app lain.

## 1.0-beta1

**23 Disember 2026** | Versi pertama

- Sambungan ELM327 Bluetooth, dengan sambungan semula secara automatik.
- Page Utama dan sehingga 10 page pilihan sendiri: 29 data, 6 gaya gauge, 3 saiz dan 3 tema.
- Kod fault dengan maksud dalam Bahasa Melayu.
- Amaran suhu coolant, suhu intake dan voltan bateri.
- Ujian adapter, meter FPS dan mod demo.
