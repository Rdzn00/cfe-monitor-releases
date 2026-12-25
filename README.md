![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 Bluetooth (ELM327).

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

CFE Monitor boleh digunakan secara percuma. Jika bermanfaat, anda boleh [menyokong projek ini](#-sokong-projek).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menunjukkan Beta 3.1 berfungsi pada **sebuah Perodua Alza 1.5** dan **sebuah Proton Suprima S turbo**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3.3

**[Muat turun CFE-Monitor-1.0-beta3.3.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.3.apk)** (1.6 MB, 26 Disember 2026)

![Pembukaan baharu CFE Monitor pada player kereta dan telefon](gambar/beta3.3.gif)

### 🌡️ Pembetulan bacaan coolant dan amarannya

Sesetengah kereta hanya menjawab dua bacaan serentak. Pada kereta tersebut, coolant, kelajuan dan throttle boleh bertukar menjadi "––", dan amaran enjin terlalu panas tidak berbunyi selama coolant kosong.

- App kini **menguji berapa bacaan serentak** yang dijawab oleh kereta anda semasa menyambung.
- Bacaan yang tidak dijawab terus **diminta semula secara berasingan**.

Masalah ini ditemui melalui laporan seorang penguji CFE Turbo. Pembaikannya telah diuji dengan kereta simulasi yang meniru laporan tersebut, dan belum diuji pada kereta sebenar. Jika coolant masih menunjukkan "––" semasa enjin hidup, sila hantar **Salin laporan**.

### ✨ Pembukaan baharu

Bilah dial menyala satu demi satu, kemudian terus menjadi dashboard anda. Animasi ini mengambil masa kira-kira 2 saat, dan sambungan ke adapter berjalan pada masa yang sama. Sentuh skrin untuk melangkaunya.

### 🔄 Pembetulan dan laporan

- Angka FPS tidak lagi berganda pada sesetengah telefon.
- **Salin laporan** kini menyatakan bacaan yang perlu diminta secara berasingan.

### 🚗 Turut tersedia sejak versi terdahulu

![Beta 3.2: amaran kelajuan dan boost pada player kereta, dan tetapannya pada telefon](gambar/beta3.2.png)

Amaran kelajuan dan boost, Mod NA, kos minyak dalam RM, peringatan servis, dan unit pilihan km/L, L/100km, bar atau psi. Butiran penuh ada dalam sejarah perubahan.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`57892fc2ed76f0c2716ab8ea080f04e0541595eb79329268661d6b18568b517c`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan page, gauge dan unit pilihan anda sendiri.
- **Rekod trip:** direkod secara automatik, dengan graf dan main semula.
- **Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h.
- **Kos minyak dan peringatan servis:** dikira daripada setiap trip anda.
- **Pembantu turbo:** panduan semasa enjin masih sejuk dan selepas boost tinggi.
- **Amaran pilihan:** had kelajuan dan boost yang anda tetapkan sendiri.
- **Kod fault:** baca dan fahami kod daripada ECU.
- **Bahasa Melayu dan English**, dengan susun atur melintang untuk player kereta.

## 📲 Cara memasang

1. Buka pautan muat turun di atas pada telefon atau player Android anda.
2. Buka fail APK dan benarkan pemasangan daripada sumber tersebut.
3. Pilih enjin anda, kemudian cuba **mod demo** dahulu. Adapter tidak diperlukan.
4. Untuk kereta: cucuk adapter pada port OBD2, pusing kunci ke ON, kemudian pair dalam tetapan Bluetooth. Nama biasanya `OBDII`, dan PIN biasanya `1234` atau `0000`.
5. Tutup aplikasi OBD lain, buka CFE Monitor, tekan **Sambung** dan pilih adapter.

Versi baharu boleh dipasang terus di atas versi lama. Page, tetapan dan rekod trip anda kekal.

## 🔄 Update

**Pengguna 1.0-beta2.1 hingga Beta 3.2:** Beta 3.3 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Untuk versi seterusnya, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas, dengan Bluetooth yang boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Adapter ELM327 jenis **Bluetooth biasa**. Adapter BLE dan WiFi belum disokong.
- Dibina untuk Proton Preve dan Suprima S, turbo (CFE) atau NA. Kereta OBD2 lain mungkin berfungsi dengan data standard; setakat ini sebuah Perodua Alza 1.5 telah dilaporkan berfungsi.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS.
- Akses internet digunakan untuk menyemak dan memuat turun update sahaja. Data kereta tidak dihantar.
- Kuasa, tork, guna minyak dan kos ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jarak trip dikira semasa app bersambung dengan kereta sahaja. Semak odometer dalam app dari semasa ke semasa, dan utamakan buku servis kereta anda.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter**, tunggu ujian selesai, kemudian tekan **Salin laporan** dan hantar dalam kumpulan penguji. Laporan itu memuatkan maklumat adapter, data yang disokong oleh ECU dan perbualan terakhir dengan adapter, tanpa nama, nombor plat atau alamat Bluetooth.

## ⛽ Sokong projek

[![Isi tangki projek ini: sokong CFE Monitor di SociaBuzz](gambar/sokong.png)](https://sociabuzz.com/cfemonitor_/tribe)

CFE Monitor dibangunkan oleh pemilik Preve dan boleh digunakan secara percuma. Sokongan anda membantu projek ini terus dibangunkan.

**[Sokong di SociaBuzz](https://sociabuzz.com/cfemonitor_/tribe)**

Sokongan adalah sukarela. Semua fungsi app boleh digunakan tanpa bayaran.

---

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi dan angka contoh. Kod sumber tidak disertakan di sini.
