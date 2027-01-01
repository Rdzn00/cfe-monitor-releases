![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 ELM327, sama ada Bluetooth atau kabel USB.

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

CFE Monitor boleh digunakan secara percuma. Jika bermanfaat, anda boleh [menyokong projek ini](#-sokong-projek).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menggunakannya pada **beberapa buah Proton Preve** (CFE turbo dan NA), **sebuah Proton Suprima S turbo**, **sebuah Proton X50** dan **Perodua Alza 1.5**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3.5.1

**[Muat turun CFE-Monitor-1.0-beta3.5.1.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.5.1.apk)** (9.5 MB, 1 Januari 2027)

### 🛡️ Pembaikan keselamatan

**Semua pengguna digalakkan mengemas kini sebelum memandu.**

Apabila adapter senyap beberapa saat, permintaan app yang seterusnya boleh terpotong dan sampai ke ECU sebagai arahan lain, contohnya reset ECU atau padam kod fault. Dalam laporan yang diterima setakat ini, kes ini dilihat pada sebuah kereta, dan ECU kereta itu menolak arahan tersebut.

Kini app memastikan adapter sudah bersedia sebelum bertanya semula kepada kereta. Rupa, page, tetapan dan rekod trip anda tidak berubah.

## ✨ Fungsi Beta 3.5

![Beta 3.5: empat rupa page Utama, page Peta dan page Media pada player kereta](gambar/beta3.5.png)

### 🗺️ Page Peta

Jalan di hadapan sentiasa ke atas, dengan jejak berwarna mengikut kelajuan kereta. Taip nama tempat dan tekan **Pergi**: Waze atau Google Maps memberi arah, manakala coolant dan boost kekal kelihatan di atasnya.

### 🎵 Page Media

Kawal lagu daripada Spotify, YouTube Music dan app lain dengan butang besar yang mudah disentuh semasa di dalam kereta.

### 🏁 Empat rupa page Utama

**Bilah**, **Dua dial**, **Lengkung** dan **Litar**, dengan susunan tersendiri untuk CFE Turbo dan NA. Pilih di **Tetapan → Paparan**. Menu disorok semasa memandu supaya gauge memenuhi skrin.

### 🕒 Jam dan tarikh

Besar dan jelas di bar atas, pada setiap page.

### 📡 Laporan online dan imbasan penuh

Hantar laporan terus dari app supaya masalah dapat dibaiki lebih cepat. Laporan dihantar **hanya dengan kebenaran anda** dan tidak mengandungi lokasi atau rekod trip.

### 🔔 Notis kod fault baharu

Notis senyap apabila kod aktif yang baharu ditemui.

> Fungsi baharu telah diuji dengan ujian automatik, emulator, kereta simulasi dan sebuah telefon sebenar. Kami menunggu laporan daripada kereta anda: buka **Adapter → Hantar laporan → Imbasan penuh**, dengan enjin hidup dan kereta berhenti.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`b4b77ad3a7b8a9a9afcd8f97db0895101e232ca2057a9c8a8e93baa84347e5d8`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan empat rupa page Utama serta page, gauge dan unit pilihan anda sendiri.
- **Peta:** jalan di hadapan dan jejak mengikut kelajuan. Arah jalan dibuka dalam Waze atau Google Maps, dengan kotak coolant dan boost di atasnya.
- **Media:** kawal lagu daripada app lain tanpa meninggalkan dashboard.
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
3. Pilih enjin anda, kemudian cuba **mod demo** dahulu. Adapter tidak diperlukan.
4. Untuk kereta: pasangkan adapter pada port OBD2 dan pusingkan kunci ke ON.
   - **Bluetooth:** pair dalam tetapan Bluetooth. Nama biasanya `OBDII`, dan PIN biasanya `1234` atau `0000`.
   - **Kabel USB:** pasangkan kabel pada player atau telefon, dan benarkan akses apabila Android memintanya.
5. Tutup aplikasi OBD lain, buka CFE Monitor, tekan **Sambung** dan pilih adapter.

Versi baharu boleh dipasang terus di atas versi lama. Page, tetapan dan rekod trip anda kekal.

## 🔄 Update

**Pengguna 1.0-beta2.1 hingga Beta 3.5:** Beta 3.5.1 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Untuk versi seterusnya, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Update & laporan → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas.
- Adapter ELM327 jenis **Bluetooth biasa** atau **kabel USB** (cip FTDI, CH340, CP210x, PL2303 atau CDC). Adapter BLE dan WiFi belum disokong.
- Untuk Bluetooth, peranti anda perlu boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Untuk kabel USB, port USB pada peranti perlu menyokong peranti luar (USB host).
- Dibina untuk Proton Preve dan Suprima S, turbo (CFE) atau NA. Kereta OBD2 lain mungkin berfungsi dengan data standard; setakat ini Perodua Alza 1.5 dan sebuah Proton X50 telah dilaporkan berfungsi.
- Untuk page Peta: GPS, kebenaran lokasi, internet, dan peranti yang menyokong OpenGL ES 3.0. Bahagian lain app berfungsi tanpa semua ini.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS. Ia tidak dihantar.
- **Laporan teknikal dihantar hanya selepas anda membenarkannya.** App bertanya sekali, dan jawapan anda boleh ditukar pada bila-bila masa di **Tetapan → Update & laporan**. Laporan memuatkan model peranti dan versi Android, jenis enjin, maklumat adapter, data yang disokong oleh ECU, kelajuan bacaan, suhu coolant biasa dan perbualan dengan adapter, bersama kod rawak yang mewakili peranti anda. Imbasan penuh turut memuatkan kod fault dan bacaan sensor. Kereta dan nama Telegram disertakan hanya jika anda menulisnya.
- Laporan **tidak** memuatkan lokasi, tempat yang dicari, tajuk lagu, nombor telefon, nombor plat, nombor casis atau alamat Bluetooth. Lihat isinya sendiri di **Kandungan laporan**. Laporan disimpan pada pelayan Supabase di Singapura dan dibaca oleh pembangun app sahaja.
- **Lokasi** dibaca hanya semasa page Peta dibuka, selepas anda membenarkannya. App tidak menyimpan laluan anda. Gambar peta dimuat turun daripada OpenFreeMap, jadi pelayan itu mengetahui kawasan peta yang dibuka. Carian tempat dihantar kepada Photon (komoot) bersama kawasan anda secara kasar, kira-kira 11 km.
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

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi dan angka contoh. Kod sumber tidak disertakan di sini.
