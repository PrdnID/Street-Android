<div align="center">

# FIFA Street untuk Android

**Port tidak resmi FIFA Street (Xbox) ke Android lewat rekompilasi statis.**
Dibangun dengan XboxXBE-Recomp, Vulkan, dan SDL3.

![Dilihat](https://komarev.com/ghpvc/?username=PrdnID-Street-Android&label=Dilihat&color=blue&style=for-the-badge)
![Unduh](https://img.shields.io/github/downloads/PrdnID/Street-Android/total?label=Unduh&style=for-the-badge&color=brightgreen&v=3)
![Rilis](https://img.shields.io/github/v/release/PrdnID/Street-Android?label=Rilis&style=for-the-badge&color=orange&v=3)

[![Unduh APK](https://img.shields.io/badge/UNDUH-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white)](https://github.com/PrdnID/Street-Android/releases) [![Lapor Bug](https://img.shields.io/badge/LAPOR-BUG-d73a4a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PrdnID/Street-Android/issues)

</div>

---

## ❤️ Support Pengembang

<div align="center">

Proyek ini dikerjakan secara mandiri dan gratis. Kalau kamu terhibur dan ingin mendukung pengembangan selanjutnya, traktir pengembang lewat tautan di bawah ini. Dukungan sekecil apa pun sangat berarti.

[![Support Sociabuzz](https://img.shields.io/badge/Support-Sociabuzz-ff6b35?style=for-the-badge)](https://sociabuzz.com/prdnid)

Dukungan lain yang tidak kalah membantu: beri ⭐ pada repo ini, laporkan bug, dan bagikan hasil tes HP kamu.
</div>

---

## 📖 Tentang Proyek

Proyek ini membawa **FIFA Street** versi Xbox ke Android dengan teknik **rekompilasi statis**: kode game diterjemahkan ke kode native, bukan dijalankan lewat emulator penuh. Grafis memakai **Vulkan**, sedangkan input, audio, dan windowing memakai **SDL3**. Basisnya adalah port [NBA Street V3](https://github.com/PrdnID/NSV3-Android).

> 🚧 **Masih tahap awal.** Bug dan penurunan performa masih mungkin terjadi.

> ⚠️ Ini proyek **tidak resmi** dan tidak berafiliasi dengan EA, FIFA, Microsoft, atau pihak lain mana pun.

---

## ✨ Fitur

- Kontrol layar sentuh yang tata letaknya bisa diubah, plus dukungan gamepad
- Tombol tendang menyala saat meter Game Breaker penuh
- Pilihan tampilan layar penuh, kualitas grafis, dan pembesaran video
- Getar HP dengan beberapa tingkat kekuatan
- Cek pembaruan dari halaman rilis

---

## 📋 Minimum Requirement

> Selain versi Android dan arsitektur, angka di bawah adalah perkiraan (mengacu pada port NBA Street V3) dan belum diuji khusus untuk FIFA Street.

| Komponen | Minimum | Disarankan |
| :--- | :---: | :---: |
| Android | 10&nbsp;(API&nbsp;29) | 12&nbsp;atau&nbsp;baru |
| Arsitektur | ARM64 | ARM64 |
| Grafis | Vulkan&nbsp;1.1 | Vulkan&nbsp;1.3 |
| RAM | 4&nbsp;GB | 6&nbsp;GB+ |
| Chipset&nbsp;MediaTek | Helio&nbsp;G99 | Dimensity&nbsp;8200 |
| Chipset&nbsp;Snapdragon | Snapdragon&nbsp;695 | Snapdragon&nbsp;888 |
| Chipset&nbsp;Google | - | Tensor&nbsp;G2 |
| Penyimpanan&nbsp;kosong | 2&nbsp;GB | 4&nbsp;GB |
| Kontrol | Layar&nbsp;sentuh | Gamepad&nbsp;BT&nbsp;/&nbsp;USB |

> Chipset di satu baris dinilai setara secara tenaga berdasarkan skor benchmark umum (Helio G99 ≈ Snapdragon 695; Tensor G2 ≈ Dimensity 8200 ≈ Snapdragon 888). Chipset yang lebih baru dari itu juga aman.

**Yang kamu butuhkan sendiri:**

- Disc **FIFA Street untuk Xbox (original)** resmi milik pribadi
- File `default.xbe` yang cocok:

| Data | Nilai |
| :--- | :--- |
| Title ID | `0x45410072` |
| SHA-1 | `739a2fdb2bacee23b92726cc3b3b18b9f83cf664` |

> Versi atau region dengan SHA-1 berbeda belum didukung.

---

## 📱 Hasil Test HP

Hasil di bawah dikirim oleh pengguna dan sudah ditinjau pengembang.

[![Kirim Tes Performa](https://img.shields.io/badge/Kirim%20Tes-Performa-2ea44f?style=for-the-badge)](https://github.com/PrdnID/Street-Android/issues/new?template=hasil-test-hp.yml)

Klik tombol di atas, isi formulirnya, lalu kirim. Setelah disetujui pengembang, perangkat kamu otomatis masuk ke tabel ini. Butuh akun GitHub gratis.

**Keterangan warna FPS:**

| Badge | Arti |
| :---: | :--- |
| ![55-60 FPS](https://img.shields.io/badge/55--60%20FPS-brightgreen?style=flat-square) | Lancar |
| ![45-54 FPS](https://img.shields.io/badge/45--54%20FPS-yellowgreen?style=flat-square) | Cukup&nbsp;lancar |
| ![30-44 FPS](https://img.shields.io/badge/30--44%20FPS-yellow?style=flat-square) | Bisa&nbsp;dimainkan |
| ![20-29 FPS](https://img.shields.io/badge/20--29%20FPS-orange?style=flat-square) | Berat |
| ![Di bawah 20 FPS](https://img.shields.io/badge/%3C20%20FPS-red?style=flat-square) | Tidak&nbsp;layak&nbsp;main |
| ![Tidak jalan](https://img.shields.io/badge/TIDAK%20JALAN-lightgrey?style=flat-square) | Tidak&nbsp;berjalan |

<!-- TEST-HP:START -->

| Perangkat | Chipset | RAM | Android | Versi | Setelan | FPS | Status | Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: | :--- | :--- |
| *Belum ada data* | - | - | - | - | - | - | - | Jadilah yang pertama! |

<!-- TEST-HP:END -->

---

## 🐞 Melapor Bug

Saat membuka issue, sertakan:

- Model perangkat, chipset, RAM, dan versi Android
- Versi aplikasi
- Langkah untuk mengulang masalah
- Log atau rekaman layar bila ada

---

## ⚖️ Legal

- Proyek ini dirilis di bawah lisensi **GPL-3.0**.
- Repo ini **tidak berisi** file game, BIOS, atau aset berhak cipta apa pun.
- Kamu wajib memiliki **disc resmi** dan membuat dump sendiri secara sah.
- Tidak ada dukungan untuk pembajakan, dan permintaan berkas game tidak akan dilayani.
- FIFA Street adalah merek dagang pemiliknya masing-masing.

---

<div align="center">

Dibuat dengan ❤️ oleh [PrdnID](https://github.com/PrdnID)

[![Facebook](https://img.shields.io/badge/Facebook-N%20Yoga%20P-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/nandayogapradana.pradana)
[![Telegram](https://img.shields.io/badge/Telegram-PRDN%20ID-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/PrdnID)
[![Gmail](https://img.shields.io/badge/Gmail-Prdn%20Studios-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Prdn.Studios@gmail.com)
</div>
