![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 ELM327, sama ada Bluetooth atau kabel USB.

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

CFE Monitor boleh digunakan secara percuma. Jika bermanfaat, anda boleh [menyokong projek ini](#-sokong-projek).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menggunakannya pada **beberapa buah Proton Preve** (CFE turbo dan NA), **sebuah Proton Suprima S turbo**, **sebuah Proton X50** dan **Perodua Alza 1.5**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3.6

**[Muat turun CFE-Monitor-1.0-beta3.6.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.6.apk)** (11.7 MB, 2 Januari 2027)

## ✨ Fungsi baharu Beta 3.6

![Beta 3.6: meter analog, page Media, peta 3D, susun meter, page Sambung adapter dan Kereta lain pada player kereta](gambar/beta3.6.png)

### 🏎️ Meter analog

Lima rupa baharu untuk page Utama: **GT**, **Hyper**, **Malam**, **Lumba** dan **Krom**. Pilih di **Tetapan → Paparan → Rupa page Utama → Analog**.

### 🎛️ Susun meter sendiri

Tahan meter pada page Utama untuk menukar data, menukar tempat atau memilih susunan lain. Berfungsi pada meter analog dan keempat-empat rupa digital.

### 🗺️ Peta 3D

Bangunan 3D, dengan pilihan **Auto**, **Siang** atau **Malam**. Paparan 2D masih boleh dipilih. Arah jalan boleh diikuti di dalam app (percubaan), atau dalam Waze dan Google Maps seperti biasa.

### 🎵 Page Media yang baharu

Gambar lagu menjadi latar page, dan lima visualizer boleh dipilih untuk bahagian tengah dial. Tahan bahagian tengah dial untuk menukarnya.

### 🚗 Kereta lain

Bukan CFE Turbo atau NA? Pilih **Kereta lain**, kemudian tetapkan turbo atau tidak, saiz enjin dan jenis minyak, termasuk diesel.

### 🔌 Page Sambung adapter

App mencari dan pair adapter Bluetooth untuk anda, dan menunjukkan di mana sambungan terhenti. Belum ada adapter? Mod demo berada pada page yang sama.

### 👋 Bunyi alu-aluan

Dimainkan semasa app dibuka, dalam Bahasa Melayu atau English. Tukar atau matikan di **Tetapan → Trip & player**.

### 🛡️ Dibaiki

- App tidak lagi berhenti beberapa minit pada sesetengah telefon semasa skrin gelap.
- App tidak lagi tertutup sendiri apabila dibuka pada player yang sedang sibuk.
- Pembaikan keselamatan Beta 3.5.1 turut disertakan. **Jika anda masih menggunakan Beta 3.5 atau ke bawah, sila kemas kini sebelum memandu.**

> Beta 3.6 telah diuji dengan ujian automatik, emulator dan sebuah telefon sebenar, **belum pada kereta sebenar**. Lakukan ujian pertama semasa kereta berhenti, kemudian buka **Adapter → Hantar laporan**.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`2054e12d98a0ab0a245f6e613ee558299188e542081065e6865ccae6f3c41c86`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan empat rupa digital dan lima meter analog. Susun meter, page, gauge dan unit mengikut pilihan anda sendiri.
- **Peta 3D:** jalan di hadapan dan jejak mengikut kelajuan, siang atau malam. Arah jalan di dalam app (percubaan, tanpa maklumat kesesakan), atau dalam Waze dan Google Maps dengan kotak coolant dan boost di atasnya.
- **Media:** kawal lagu daripada app lain tanpa meninggalkan dashboard, dengan lima visualizer.
- **Kereta lain:** turbo atau tidak, saiz enjin 0.6 hingga 4.0 L, petrol atau diesel.
- **Rekod trip:** direkod secara automatik, dengan graf dan main semula.
- **Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h.
- **Kos minyak dan peringatan servis:** dikira daripada setiap trip anda.
- **Pembantu turbo:** panduan semasa enjin masih sejuk dan selepas boost tinggi.
- **Bluetooth atau kabel USB:** pilih adapter yang sesuai dengan player atau telefon anda.
- **Amaran pilihan:** had kelajuan dan boost yang anda tetapkan sendiri.
- **Kod fault:** baca dan fahami kod daripada ECU, dengan notis senyap apabila kod baharu muncul.
- **Bahasa Melayu dan English**, dengan susun atur melintang untuk player kereta.

## 📲 Cara memasang

1. Buka pautan muat turun di atas pada telefon atau player Android anda.
2. Buka fail APK dan benarkan pemasangan daripada sumber tersebut.
3. Pilih enjin anda: **CFE Turbo**, **NA** atau **Kereta lain**.
4. Page **Sambung adapter** dibuka sendiri. Belum ada adapter? Pilih **mod demo** pada page itu.
5. Untuk kereta: tutup aplikasi OBD lain, pasangkan adapter pada port OBD2, pusingkan kunci ke ON, kemudian ikut langkah pada page tersebut.
   - **Bluetooth:** tekan **Cari adapter**. Nama adapter biasanya `OBDII`, dan PIN biasanya `1234` atau `0000`. Jika player anda tidak membenarkannya, pair dahulu dalam tetapan Bluetooth.
   - **Kabel USB:** pasangkan kabel pada player atau telefon, dan benarkan akses apabila Android memintanya.

Versi baharu boleh dipasang terus di atas versi lama. Page, tetapan dan rekod trip anda kekal.

## 🔄 Update

**Pengguna 1.0-beta2.1 hingga Beta 3.5.1:** Beta 3.6 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Untuk versi seterusnya, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Update & laporan → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas.
- Adapter ELM327 jenis **Bluetooth biasa** atau **kabel USB** (cip FTDI, CH340, CP210x, PL2303 atau CDC). Adapter BLE dan WiFi belum disokong.
- Untuk Bluetooth, peranti anda perlu boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Untuk kabel USB, port USB pada peranti perlu menyokong peranti luar (USB host).
- Dibina untuk Proton Preve dan Suprima S, turbo (CFE) atau NA, dan turut menyokong model kereta lain yang menggunakan data standard OBD2. Pilih **Kereta lain** untuk kereta tersebut; setakat ini Perodua Alza 1.5 dan sebuah Proton X50 telah dilaporkan berfungsi.
- Untuk page Peta: GPS, kebenaran lokasi, internet, dan peranti yang menyokong OpenGL ES 3.0. Bahagian lain app berfungsi tanpa semua ini.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS. Ia tidak dihantar.
- **Laporan teknikal dihantar hanya selepas anda membenarkannya.** App bertanya sekali, dan jawapan anda boleh ditukar pada bila-bila masa di **Tetapan → Update & laporan**. Laporan memuatkan model peranti dan versi Android, jenis enjin, maklumat adapter, keadaan Bluetooth dan beberapa fungsi app (contohnya visualizer berjaya atau tidak), data yang disokong oleh ECU, kelajuan bacaan, suhu coolant biasa dan perbualan dengan adapter, bersama kod rawak yang mewakili peranti anda. Imbasan penuh turut memuatkan kod fault dan bacaan sensor. Kereta dan nama Telegram disertakan hanya jika anda menulisnya.
- Laporan **tidak** memuatkan lokasi, tempat yang dicari, tajuk lagu, bunyi, nombor telefon, nombor plat, nombor casis atau alamat Bluetooth. Lihat isinya sendiri di **Kandungan laporan**. Laporan disimpan pada pelayan Supabase di Singapura dan dibaca oleh pembangun app sahaja.
- **Lokasi** dibaca hanya semasa page Peta dibuka, selepas anda membenarkannya. App tidak menyimpan laluan anda. Gambar peta dimuat turun daripada OpenFreeMap, jadi pelayan itu mengetahui kawasan peta yang dibuka. Carian tempat dihantar kepada Photon (komoot) bersama kawasan anda secara kasar, kira-kira 11 km.
- **Arah jalan di dalam app** menggunakan pelayan laluan FOSSGIS. Titik mula dan destinasi dihantar kepada pelayan itu hanya selepas anda bersetuju. Jika anda memilih Waze atau Google Maps, destinasi diserahkan kepada app itu, yang mempunyai dasar privasi sendiri.
- **Bluetooth** digunakan untuk mencari, pair dan bersambung dengan adapter. Pada Android 11 dan ke bawah, Android meminta kebenaran lokasi bagi carian itu; kedudukan anda tidak dibaca untuk tujuan ini.
- **Mikrofon** diminta hanya jika anda memilih visualizer pada page Media. Ini nama yang digunakan oleh Android bagi kebenaran membaca bunyi yang sedang dimainkan. Bunyi itu tidak dirakam, disimpan atau dihantar.
- **Paparan di atas app lain** digunakan untuk kotak coolant di atas Waze atau Google Maps, dan untuk membuka app sendiri bersama player jika anda menghidupkannya.
- **Akses notifikasi** untuk page Media digunakan bagi mendapatkan maklumat lagu sahaja. Notifikasi anda tidak dibaca.
- Selain itu, internet digunakan untuk menyemak dan memuat turun update.
- Kuasa, tork, guna minyak dan kos ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jarak trip dikira semasa app bersambung dengan kereta sahaja. Semak odometer dalam app dari semasa ke semasa, dan utamakan buku servis kereta anda.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter** dan tekan **Hantar laporan** di bahagian atas. Pilih **Imbasan penuh** semasa enjin hidup dan kereta berhenti, atau **Ringkas** jika kereta tidak dapat disambungkan. App memaparkan nombor laporan; sebutkan nombor itu dalam kumpulan penguji supaya masalah anda mudah dicari.

Anda masih boleh menekan **Salin** dan menampal laporan itu sendiri.

## ⛽ Sokong projek

[![Isi tangki projek ini: sokong CFE Monitor di SociaBuzz](gambar/sokong.png)](https://sociabuzz.com/cfemonitor_/tribe)

CFE Monitor dibangunkan oleh pemilik Preve dan boleh digunakan secara percuma. Sokongan anda membantu projek ini terus dibangunkan.

**[Sokong di SociaBuzz](https://sociabuzz.com/cfemonitor_/tribe)**

Sokongan adalah sukarela. Semua fungsi app boleh digunakan tanpa bayaran.

---

Data peta: © penyumbang [OpenStreetMap](https://www.openstreetmap.org/copyright). Terdapat kesilapan pada peta? [Laporkan di OpenStreetMap](https://www.openstreetmap.org/fixthemap).

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi dan angka contoh. Kod sumber tidak disertakan di sini.
