![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 Bluetooth (ELM327).

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi, tetapi **belum diuji pada kereta sebenar**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3

**[Muat turun CFE-Monitor-1.0-beta3.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.apk)** (1.6 MB, 24 Disember 2026)

![Beta 3: Mod NA, kos minyak dalam RM dan peringatan servis](gambar/beta3.png)

### 🚗 Mod NA

![Page Utama untuk enjin CFE Turbo di sebelah page Utama untuk enjin NA](gambar/beta3-enjin.png)

Pilih **CFE Turbo** atau **NA** pada kali pertama app dibuka. Pilihan ini boleh ditukar pada bila-bila masa dalam Tetapan. Untuk enjin NA:

- Bar boost digantikan dengan beban enjin dan guna minyak semasa.
- Page Turbo digantikan dengan page Minyak.
- Pembantu turbo digantikan dengan panduan memanaskan enjin.

### ⛽ Kos minyak dalam RM

![Kos satu trip pada player kereta, dan jumlah kos bulanan pada telefon](gambar/beta3-kos.png)

Masukkan harga minyak seliter dalam **Rekod → Kos & servis**. App memaparkan kos setiap trip, sen setiap km dan jumlah bulanan. Angka ini ialah anggaran daripada data ECU, dan boleh dibetulkan menggunakan resit antara dua isian tangki penuh.

### 🔧 Peringatan servis

![Senarai servis pada telefon, dan peringatan minyak enjin pada player kereta](gambar/beta3-servis.png)

Masukkan odometer sekali, dan app menambah jarak setiap trip. Peringatan dipaparkan apabila minyak enjin, minyak CVT atau plug hampir perlu ditukar, mengikut jarak atau tempoh. Ia tidak muncul semasa kereta bergerak.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`569e00d1f4fc06a0ddf87f02fdd24d8d75b287b8cd56a69d9b9d427fe5d355b9`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan page serta gauge pilihan anda sendiri.
- **Rekod trip:** direkod secara automatik, dengan graf dan main semula.
- **Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h.
- **Kos minyak dan peringatan servis:** dikira daripada setiap trip anda.
- **Pembantu turbo:** panduan semasa enjin masih sejuk dan selepas boost tinggi.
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

**Pengguna 1.0-beta2.1:** Beta 3 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Untuk versi seterusnya, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas, dengan Bluetooth yang boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Adapter ELM327 jenis **Bluetooth biasa**. Adapter BLE dan WiFi belum disokong.
- Dibina untuk Proton Preve dan Suprima S, turbo (CFE) atau NA. Kereta OBD2 lain mungkin berfungsi dengan data standard, tetapi belum diuji.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS.
- Akses internet digunakan untuk menyemak dan memuat turun update sahaja. Data kereta tidak dihantar.
- Kuasa, tork, guna minyak dan kos ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jarak trip dikira semasa app bersambung dengan kereta sahaja. Semak odometer dalam app dari semasa ke semasa, dan utamakan buku servis kereta anda.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter**, tunggu ujian selesai, kemudian tekan **Salin laporan** dan hantar dalam kumpulan penguji. Laporan itu tidak mengandungi nama, nombor plat atau alamat Bluetooth.

---

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi dan angka contoh. Kod sumber tidak disertakan di sini.
