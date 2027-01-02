# 📋 Sejarah perubahan

Versi terkini di bahagian atas. Setiap versi boleh dipasang terus di atas versi sebelumnya; page, tetapan dan rekod trip kekal.

> ⚠️ Semua versi beta telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menggunakannya pada beberapa buah Proton Preve (CFE turbo dan NA), sebuah Proton Suprima S turbo, sebuah Proton X50 dan Perodua Alza 1.5. Lakukan ujian pertama semasa kereta berhenti.

## 1.0-beta3.6

**2 Januari 2027** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.6.apk)

![Beta 3.6: meter analog, page Media, peta 3D, susun meter, page Sambung adapter dan Kereta lain pada player kereta](gambar/beta3.6.png)

### 🏎️ Meter analog

- Lima rupa baharu untuk page Utama: **GT** (kuning, putih atau hitam), **Hyper**, **Malam**, **Lumba** dan **Krom** (siang atau malam). Keempat-empat rupa digital kekal.
- Setiap rupa mempunyai susunan untuk turbo dan NA. Sentuh meter boost untuk menukar unit.

### 🎛️ Susun meter sendiri

- Tahan meter pada page Utama, atau sentuh pensel di sebelah nama page. Sentuh satu meter untuk menukar datanya, atau seret untuk bertukar tempat.
- Meter analog: pilih susunan asal, atau satu besar, dua besar, tiga atau enam meter.
- Rupa digital: data pada setiap tempat boleh ditukar.
- Amaran merah coolant tetap berfungsi walaupun meter coolant tiada pada page itu.

### 🗺️ Peta 3D

- Bangunan 3D semasa peta didekatkan, dengan pilihan **Auto**, **Siang** atau **Malam**, serta 3D atau 2D.
- **Arah jalan di dalam app** (percubaan, dihidupkan pada 2 Januari 2027 tanpa update app): belum diuji di jalan sebenar dan tidak mengetahui kesesakan. Waze dan Google Maps masih boleh dipilih seperti biasa.

### 🎵 Page Media

- Gambar lagu menjadi latar page secara lembut.
- Lima visualizer untuk bahagian tengah dial: **Bilah**, **Turbin**, **Terowong**, **Sfera** dan **Ombak**. Tahan bahagian tengah dial untuk memilih.
- Android meminta kebenaran Mikrofon bagi membaca bunyi yang sedang dimainkan. Bunyi itu tidak dirakam, disimpan atau dihantar. Tanpa kebenaran ini, gambar lagu kekal di tengah dial.

### 🚗 Kereta lain dan diesel

- Pilihan enjin baharu, **Kereta lain**: turbo atau tidak, saiz enjin 0.6 hingga 4.0 L, petrol atau diesel. Tukar pada bila-bila masa di **Tetapan → Umum**.
- Penggunaan minyak, tork dan kuasa dibaca terus daripada ECU jika kereta menyediakannya.
- Diesel: penggunaan minyak, kuasa dan tork dikosongkan jika ECU tidak memberikannya, kerana kiraan app hanya betul untuk petrol.
- Jika ECU hanya memberi boost yang diminta, app memaparkannya sebagai **Boost sasaran**.

### 🔌 Page Sambung adapter

- App mencari dan pair adapter Bluetooth sendiri, kemudian menunjukkan di mana sambungan terhenti: telefon, adapter, soket OBD2 atau kereta.
- Mesej yang lebih jelas untuk kereta lama dan adapter v2.1.
- Player kereta: selepas sambungan pertama berjaya, app bertanya sekali sama ada mahu dibuka sendiri bersama player. App juga boleh dibuka apabila player bangun daripada tidur.

### 👋 Bunyi alu-aluan

- Dimainkan semasa app dibuka, dengan suara Bahasa Melayu atau English, atau fail bunyi anda sendiri. Tukar, perlahankan atau matikan di **Tetapan → Trip & player**.

### ✏️ Paparan

- Butang "Tambah gauge" dan "Ubah page" digantikan dengan satu pensel kecil di sebelah nama page.
- **Kualiti paparan: Penuh atau Ringan** di **Tetapan → Paparan**. Penuh ialah rupa asal. Ringan untuk player yang kurang lancar.
- Lukisan gauge lebih ringan dalam kedua-dua pilihan, dengan rupa yang sama.

### 🛡️ Dibaiki

- App tidak lagi berhenti beberapa minit pada sesetengah telefon semasa skrin gelap.
- App tidak lagi tertutup sendiri apabila dibuka pada player yang sedang sibuk.
- Senarai data yang tidak dijawab ditanya sekali lagi, supaya bacaan yang disokong kereta tidak hilang.
- Adapter yang memilih masa menunggu terlalu pendek diberi masa yang tetap, supaya jawapan tidak terlepas.
- Pembaikan keselamatan Beta 3.5.1 turut disertakan.

Diuji dengan ujian automatik, emulator, kereta simulasi dan sebuah telefon sebenar, **belum pada kereta sebenar**. Page, tetapan dan rekod trip anda kekal.

## 1.0-beta3.5.1

**1 Januari 2027** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.5.1.apk)

Satu pembaikan keselamatan sahaja. Sila kemas kini sebelum memandu.

### 🛡️ Dibaiki

- **Permintaan yang terpotong tidak lagi sampai ke ECU.** Apabila adapter senyap beberapa saat dan masih sibuk, adapter membuang huruf pertama permintaan seterusnya dan menghantar bakinya kepada kereta. Permintaan bacaan boleh menjadi arahan lain, contohnya reset ECU atau padam kod fault. Dalam laporan yang diterima setakat ini, kes ini dilihat pada sebuah kereta, dan ECU kereta itu menolak arahan tersebut. Semua versi sebelum ini terjejas, melalui Bluetooth dan kabel USB.
- App kini memastikan adapter sudah bersedia sebelum bertanya semula kepada kereta. Jawapan yang lewat juga tidak lagi boleh dianggap sebagai jawapan bagi bacaan lain.
- Gauge masih boleh kosong beberapa saat apabila adapter senyap. Ini disengajakan, supaya bacaan lama tidak kelihatan seperti bacaan semasa.

Pembaikan ini diuji dengan ujian automatik dan adapter simulasi yang diganggu secara rawak, belum dengan kereta sebenar. Rupa, page, tetapan dan rekod trip anda kekal.

## 1.0-beta3.5

**29 Disember 2026** | [Muat turun APK](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.5.apk)

![Beta 3.5: empat rupa page Utama, page Peta dan page Media pada player kereta](gambar/beta3.5.png)

### 🗺️ Page Peta

- Peta memenuhi hampir seluruh skrin dengan jalan di hadapan sentiasa ke atas. Sentuh kompas untuk utara ke atas.
- Jejak di belakang kereta dilukis sebagai bilah yang berwarna mengikut kelajuan. Nama jalan dan nombor laluan dipaparkan di sudut atas.
- Warna peta bertukar sendiri antara siang dan malam.
- **Arah jalan:** pilih Rumah, Kerja, Bengkel atau tempat terakhir, atau taip nama tempat, kemudian tekan **Pergi**. Waze atau Google Maps dibuka dan memberi arah.
- **Kotak coolant:** coolant dan boost (beban enjin bagi NA) kekal kelihatan di atas Waze atau Google Maps. Kotak menjadi merah apabila enjin terlalu panas.
- Peta memerlukan internet, GPS dan kebenaran lokasi. Laluan anda tidak disimpan dan tidak masuk dalam laporan.

### 🎵 Page Media

- Kawal lagu daripada Spotify, YouTube Music dan app lain dengan butang besar. Dial bilah bergerak mengikut lagu, dan boleh disentuh untuk melompat ke bahagian lain.
- Memerlukan akses notifikasi, dibenarkan sekali dalam tetapan Android. App hanya mengambil maklumat lagu.
- Radio FM dan Bluetooth audio milik player mungkin tidak muncul. Lagu terus daripada USB belum disokong.

### 🏁 Empat rupa page Utama

- **Bilah**, **Dua dial**, **Lengkung** dan **Litar**. Pilih di **Tetapan → Paparan → Rupa page Utama**, dan gabungkan dengan mana-mana tema gauge.
- Setiap rupa mempunyai susunan sendiri untuk CFE Turbo dan NA: boost bagi turbo, beban enjin bagi NA.
- Selepas update, page Utama anda menggunakan **Bilah**, yang paling hampir dengan susunan lama.
- **Menu disorok semasa memandu** supaya gauge memenuhi skrin. Sentuh skrin untuk memaparkannya. Fungsi ini boleh dimatikan di tempat yang sama.

### 🕒 Jam dan tarikh

- Jam dan tarikh besar di bar atas, jauh daripada meter, pada setiap page.

### 📡 Laporan online dan imbasan penuh

- App boleh menghantar laporan teknikal melalui internet, **hanya selepas anda menekan Benarkan**. Pilihan ini boleh ditukar di **Tetapan → Update & laporan**.
- Butang **Hantar laporan** pada page Adapter. **Imbasan penuh** membaca adapter, kod fault dan setiap sensor yang disokong oleh kereta, semasa enjin hidup dan kereta berhenti.
- Tiada lokasi, nombor telefon, nombor plat atau rekod trip dalam laporan. Lihat isinya di **Kandungan laporan**.

### 🔔 Notis kod fault baharu

- Notis senyap apabila kod aktif yang baharu ditemui, sekali bagi setiap kod, semasa kereta berhenti. Boleh dimatikan di **Tetapan → Amaran pilihan**.

### 🔄 Pembetulan

- Data kereta demo tidak lagi masuk dalam laporan selepas mod demo ditutup.
- "Turbo sedia" tidak lagi memenuhi skrin sepanjang perjalanan. Panduan muncul hanya apabila ada sesuatu untuk diikuti.

Muat turun kini 9.5 MB (sebelum ini 1.7 MB) kerana app membawa enjin peta. Fungsi baharu telah diuji dengan ujian automatik, emulator, kereta simulasi dan sebuah telefon sebenar. Kami menunggu laporan daripada kereta anda.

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
