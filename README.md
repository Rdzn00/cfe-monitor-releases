![CFE Monitor: dashboard Android untuk Proton Preve dan Suprima S, turbo atau NA](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 Bluetooth (ELM327).

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi, tetapi **belum diuji pada kereta sebenar**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta3.1

**[Muat turun CFE-Monitor-1.0-beta3.1.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta3.1.apk)** (1.6 MB, 24 Disember 2026)

![Beta 3.1: km/L atau L/100km, bar atau psi](gambar/beta3.1.png)

### ⛽ Unit pilihan anda

![Page Minyak pada player kereta dalam L/100km di sebelah page yang sama dalam km/L](gambar/beta3.1-unit.png)

Dibina berdasarkan cadangan penguji:

- **Guna minyak:** km/L atau L/100km.
- **Boost turbo:** bar atau psi.

Tekan gauge tersebut sekali untuk menukar unit, atau pilih dalam **Tetapan → Unit**. Pilihan anda digunakan pada semua page, purata trip, rekod trip dan pemasa pecutan.

> 👆 **Perubahan cara guna:** pada page pilihan anda, **tahan** gauge minyak atau boost untuk mengubah gaya atau saiz, atau membuangnya. Gauge lain masih dibuka dengan sekali tekan.

### 🔄 Muat turun update yang lebih stabil

Muat turun yang dibatalkan semasa internet perlahan tidak lagi mengganggu muat turun seterusnya.

### 🚗 Turut tersedia sejak Beta 3

![Beta 3: Mod NA, kos minyak dalam RM dan peringatan servis](gambar/beta3.png)

Mod NA, kos minyak dalam RM dan peringatan servis. Butiran penuh ada dalam sejarah perubahan.

📋 **[Senarai penuh perubahan](CHANGELOG.md)**

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`ddec86444a22f4a05972f1558bfce0fd33dbb85e0ffa2db450f67fd3ddd0bca0`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost atau beban enjin, suhu dan voltan bateri, dengan page, gauge dan unit pilihan anda sendiri.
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

**Pengguna 1.0-beta2.1 dan Beta 3:** Beta 3.1 ditawarkan dalam app. Jika notis belum muncul, tekan **Tetapan → Semak update**.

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
