![CFE Monitor: dashboard Android untuk Proton Preve CFE](gambar/hero.png)

# CFE Monitor

Aplikasi Android yang menukar telefon atau player kereta anda kepada dashboard masa nyata. Data dibaca terus daripada ECU melalui adapter OBD2 Bluetooth (ELM327).

Repositori ini ialah tempat rasmi untuk memuat turun fail pemasangan (APK).

> ⚠️ **Peringkat beta.** Aplikasi telah diuji dengan ujian automatik, emulator dan kereta simulasi, tetapi **belum diuji pada kereta sebenar**. Lakukan ujian pertama semasa kereta berhenti.

<!-- versi -->
## ⬇️ Versi terkini: 1.0-beta2

**[Muat turun CFE-Monitor-1.0-beta2.apk](https://github.com/Rdzn00/cfe-monitor-releases/raw/main/apk/CFE-Monitor-1.0-beta2.apk)** (1.5 MB, 23 Disember 2026)

- Rekod trip automatik dengan graf dan main semula
- Pemasa pecutan 0–60, 0–100 dan 80–120 km/h
- Pembantu turbo semasa enjin masih sejuk dan selepas boost tinggi
- Pilihan Bahasa Melayu dan English
- Susun atur melintang untuk player Android kereta

<details><summary>Semak ketulenan fail (SHA-256)</summary>

`7692d99c14592505136164c086fdc9952ca9f015ec67218b4db2e366347dbf51`

</details>
<!-- /versi -->

## 📲 Cara memasang

1. Buka pautan muat turun di atas pada telefon atau player Android anda.
2. Buka fail APK dan benarkan pemasangan daripada sumber tersebut.
3. Cuba **mod demo** dahulu. Adapter tidak diperlukan.
4. Untuk kereta: cucuk adapter pada port OBD2, pusing kunci ke ON, kemudian pair dalam tetapan Bluetooth. Nama biasanya `OBDII`, dan PIN biasanya `1234` atau `0000`.
5. Tutup aplikasi OBD lain, buka CFE Monitor, tekan **Sambung** dan pilih adapter.

Versi baru boleh dipasang terus di atas versi lama. Page, tetapan dan rekod trip anda kekal.

## 🔧 Keperluan

- Android 8 ke atas, dengan Bluetooth yang boleh pair dengan adapter. Sesetengah player kereta hanya membenarkan pair dengan telefon.
- Adapter ELM327 jenis **Bluetooth biasa**. Adapter BLE dan WiFi belum disokong.
- Dibina untuk Proton Preve CFE. Suprima S, enjin NA dan kereta OBD2 lain mungkin berfungsi dengan data standard, tetapi belum diuji.

## 🛡️ Keselamatan dan privasi

- Aplikasi hanya **membaca** data ECU. Satu-satunya arahan yang mengubah sesuatu ialah memadam kod fault, dan pengesahan diminta dahulu.
- Rekod trip disimpan dalam peranti anda sahaja, tanpa lokasi GPS.
- Kuasa, tork dan guna minyak ialah anggaran. Jangan jadikan aplikasi ini pengganti meter kereta.
- Jangan kendalikan aplikasi semasa memandu. Pemasa pecutan hanya untuk litar atau jalan tertutup.

## 💬 Maklum balas

Buka page **Adapter**, tunggu ujian selesai, kemudian tekan **Salin laporan** dan hantar dalam kumpulan penguji. Laporan itu tidak mengandungi nama, nombor plat atau alamat Bluetooth.

---

Projek peribadi, tiada kaitan dengan Proton. Semua gambar menggunakan kereta simulasi. Kod sumber tidak disertakan di sini.
