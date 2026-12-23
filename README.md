![CFE Monitor: dashboard Android untuk Proton Preve CFE](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 Bluetooth (ELM327).

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi, tetapi **belum diuji pada kereta sebenar**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta2.1

**[Muat turun CFE-Monitor-1.0-beta2.1.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta2.1.apk)** (1.5 MB, 23 Disember 2026)

- Update dalam app: semak, muat turun dan pasang versi baharu terus dari app
- Setiap fail disemak dahulu: saiz, cap jari dan tandatangan mesti sepadan
- Notis update tidak dipaparkan semasa kereta bergerak atau trip sedang direkod
- Akses internet diperlukan untuk update sahaja. Data kereta tidak dihantar

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`fe595063982808348d29ca566ab55c660c55712c608044a11e720e4ae0fef7ef`

</details>
<!-- /versi -->

## 🏁 Fungsi utama

- **Dashboard masa nyata:** RPM, kelajuan, boost, suhu dan voltan bateri, dengan page serta gauge pilihan anda sendiri.
- **Rekod trip:** direkod secara automatik, dengan graf dan main semula.
- **Pemasa pecutan:** 0–60, 0–100 dan 80–120 km/h.
- **Pembantu turbo:** panduan semasa enjin masih sejuk dan selepas boost tinggi.
- **Kod fault:** baca dan fahami kod daripada ECU.
- **Bahasa Melayu dan English**, dengan susun atur melintang untuk player kereta.

## 📲 Cara memasang

1. Buka pautan muat turun di atas pada telefon atau player Android anda.
2. Buka fail APK dan benarkan pemasangan daripada sumber tersebut.
3. Cuba **mod demo** dahulu. Adapter tidak diperlukan.
4. Untuk kereta: cucuk adapter pada port OBD2, pusing kunci ke ON, kemudian pair dalam tetapan Bluetooth. Nama biasanya `OBDII`, dan PIN biasanya `1234` atau `0000`.
5. Tutup aplikasi OBD lain, buka CFE Monitor, tekan **Sambung** dan pilih adapter.

Versi baharu boleh dipasang terus di atas versi lama. Page, tetapan dan rekod trip anda kekal.

## 🔄 Update

**Pengguna 1.0-beta2 dan ke bawah:** pasang versi terkini secara manual **sekali sahaja** menggunakan pautan di atas. Jangan buang app lama, supaya data anda kekal.

Selepas itu, app memaklumkan apabila versi baharu tersedia. Tekan **Lihat**, **Muat turun**, kemudian **Pasang**. Anda juga boleh menyemak sendiri melalui **Tetapan → Semak update**.

Android meminta kebenaran memasang pada kali pertama dan mungkin menutup app. Buka semula app untuk menyambung.

## 🔧 Keperluan

- Android 8 ke atas, dengan Bluetooth yang boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Adapter ELM327 jenis **Bluetooth biasa**. Adapter BLE dan WiFi belum disokong.
- Dibina untuk Proton Preve CFE. Suprima S, enjin NA dan kereta OBD2 lain mungkin berfungsi dengan data standard, tetapi belum diuji.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS.
- Akses internet digunakan untuk menyemak dan memuat turun update sahaja. Data kereta tidak dihantar.
- Kuasa, tork dan guna minyak ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter**, tunggu ujian selesai, kemudian tekan **Salin laporan** dan hantar dalam kumpulan penguji. Laporan itu tidak mengandungi nama, nombor plat atau alamat Bluetooth.

---

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi. Kod sumber tidak disertakan di sini.
