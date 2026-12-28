![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 ELM327, sama ada Bluetooth atau kabel USB.

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

CFE Monitor boleh digunakan secara percuma. Jika bermanfaat, anda boleh [menyokong projek ini](#-sokong-projek).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi. Penguji telah menggunakannya pada **beberapa buah Proton Preve** (CFE turbo dan NA), **sebuah Proton Suprima S turbo** dan **sebuah Perodua Alza 1.5**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3.4

**[Muat turun CFE-Monitor-1.0-beta3.4.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.4.apk)** (1.7 MB, 28 Disember 2026)

![Beta 3.4: dashboard pada player melalui kabel USB, dan page Tetapan baharu pada telefon](gambar/beta3.4.png)

### 🔌 Adapter kabel USB

Adapter ELM327 jenis kabel USB kini boleh disambungkan terus pada player atau telefon Android. Bluetooth tidak diperlukan. Pasangkan kabel, buka **Sambung adapter**, kemudian pilih kabel tersebut.

### ⚡ Bacaan lebih laju

Pada kereta yang mempunyai beberapa komputer, gauge kini membaca komputer enjin sahaja. Pada dua kereta penguji, bacaan meningkat kira-kira 40%.

### ⚙️ Page Tetapan baharu

Tetapan kini disusun dalam **tujuh kumpulan** yang muat dalam satu skrin. Butang **Salin laporan** pula berada di bahagian atas page Adapter.

### 🔄 Pembetulan

- Kelajuan tidak lagi hilang selama beberapa minit selepas sambungan lemah seketika.
- Amaran enjin terlalu panas tidak lagi terhenti seketika pada adapter yang perlahan.
- Senarai data tidak lagi kosong pada sesetengah adapter.
- App memaklumkan apabila adapter tidak menjawab seperti ELM327.

### 🧪 Percubaan: K-line

Jika ECU tidak ditemui melalui carian biasa, app mencuba K-line secara terus. Fungsi ini belum terbukti pada mana-mana kereta.

> Kabel USB dan bacaan yang lebih laju telah dicuba oleh penguji pada kereta sebenar melalui versi percubaan. Pembetulan, K-line dan page Tetapan telah diuji dengan kereta simulasi dan emulator sahaja. Sila hantar **Salin laporan** daripada kereta anda.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`b40f062d8fc54b8f2917d88026500584db177ce91c97a64a56ea23fbb4a6bd9c`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan page, gauge dan unit pilihan anda sendiri.
- **Rekod trip:** direkod secara automatik, dengan graf dan main semula.
- **Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h.
- **Kos minyak dan peringatan servis:** dikira daripada setiap trip anda.
- **Pembantu turbo:** panduan semasa enjin masih sejuk dan selepas boost tinggi.
- **Bluetooth atau kabel USB:** pilih adapter yang sesuai dengan player atau telefon anda.
- **Amaran pilihan:** had kelajuan dan boost yang anda tetapkan sendiri.
- **Kod fault:** baca dan fahami kod daripada ECU.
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

**Pengguna 1.0-beta2.1 hingga Beta 3.3:** Beta 3.4 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Untuk versi seterusnya, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Update & info → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas.
- Adapter ELM327 jenis **Bluetooth biasa** atau **kabel USB** (cip FTDI, CH340, CP210x, PL2303 atau CDC). Adapter BLE dan WiFi belum disokong.
- Untuk Bluetooth, peranti anda perlu boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Untuk kabel USB, port USB pada peranti perlu menyokong peranti luar (USB host).
- Dibina untuk Proton Preve dan Suprima S, turbo (CFE) atau NA. Kereta OBD2 lain mungkin berfungsi dengan data standard; setakat ini sebuah Perodua Alza 1.5 telah dilaporkan berfungsi.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS.
- Akses internet digunakan untuk menyemak dan memuat turun update sahaja. Data kereta tidak dihantar.
- Kuasa, tork, guna minyak dan kos ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jarak trip dikira semasa app bersambung dengan kereta sahaja. Semak odometer dalam app dari semasa ke semasa, dan utamakan buku servis kereta anda.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter**, tunggu ujian selama beberapa saat, kemudian tekan **Salin laporan** di bahagian atas dan hantar dalam kumpulan penguji. Laporan itu memuatkan maklumat adapter, data yang disokong oleh ECU dan perbualan terakhir dengan adapter, tanpa nama, nombor plat atau alamat Bluetooth.

## ⛽ Sokong projek

[![Isi tangki projek ini: sokong CFE Monitor di SociaBuzz](gambar/sokong.png)](https://sociabuzz.com/cfemonitor_/tribe)

CFE Monitor dibangunkan oleh pemilik Preve dan boleh digunakan secara percuma. Sokongan anda membantu projek ini terus dibangunkan.

**[Sokong di SociaBuzz](https://sociabuzz.com/cfemonitor_/tribe)**

Sokongan adalah sukarela. Semua fungsi app boleh digunakan tanpa bayaran.

---

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi dan angka contoh. Kod sumber tidak disertakan di sini.
