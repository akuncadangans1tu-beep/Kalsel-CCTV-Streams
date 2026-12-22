# 📹 Kalsel CCTV Streams (Unofficial)

<!-- LINKS:START -->
[![Update](https://github.com/akuncadangans1tu-beep/Kalsel-CCTV-Streams/actions/workflows/update-streams.yml/badge.svg)](https://github.com/akuncadangans1tu-beep/Kalsel-CCTV-Streams/actions/workflows/update-streams.yml)
[![Kamera](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fakuncadangans1tu-beep%2FKalsel-CCTV-Streams%2Fmain%2Fstatus.json&query=%24.summary.total&label=kamera&color=blue)](https://github.com/akuncadangans1tu-beep/Kalsel-CCTV-Streams/blob/main/status.json)
[![Live](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fakuncadangans1tu-beep%2FKalsel-CCTV-Streams%2Fmain%2Fstatus.json&query=%24.summary.live&label=live&color=brightgreen)](https://github.com/akuncadangans1tu-beep/Kalsel-CCTV-Streams/blob/main/status.json)

```text
https://raw.githubusercontent.com/akuncadangans1tu-beep/Kalsel-CCTV-Streams/main/streams.m3u8
```

![QR](https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=https%3A%2F%2Fraw.githubusercontent.com%2Fakuncadangans1tu-beep%2FKalsel-CCTV-Streams%2Fmain%2Fstreams.m3u8)
<!-- LINKS:END -->

Playlist CCTV publik **Kalimantan Selatan** — Kota Banjarbaru & Kota Banjarmasin (HLS `.m3u8` stabil), **dirawat otomatis tiap hari**. Ala IPTV-Org, fokus Kalsel.

## 🚧 Status Proyek
Dirawat otomatis tiap hari. Sebagian kamera bisa offline sesaat (wajar, biasanya pulih sendiri); cakupan terus bertambah.

## ⚠️ Disclaimer Penting (Sanggahan)
Pengembangan independen, **tidak berhubungan resmi** dengan instansi pemerintah mana pun.
* **Bukan produk Pemkot Banjarbaru / Banjarmasin / DisHub** — tidak bekerja sama, tidak didukung, tidak memakai server internal mereka.
* **Sumber Data** — seluruh tautan dari sumber publik yang terbuka di internet.

## 📡 Sumber
| Sumber | Cakupan |
|---|---|
| `cctv.banjarbarukota.go.id` (pemkot) | Kamera kota Banjarbaru |
| `cctv.banjarmasinkota.go.id` (pemkot) | Kamera kota Banjarmasin |

Hanya HLS langsung yang **stabil** (tanpa token/sementara). Sumber bertoken (mis. Kab Banjar) atau di balik Cloudflare (mis. Tabalong) sengaja tidak dipakai.

## 🚀 Fitur
* Satu playlist utama: `streams.m3u8` (HLS).
* **Thumbnail otomatis** (`tvg-logo`) per kamera, refresh mingguan.
* Grouping per **kategori / kota**.
* **Dataset uptime harian** (`data/uptime.csv`) + **CHANGELOG** + laporan kualitas (resolusi/bitrate).
* Cek & hapus link mati otomatis (grace 3 hari); kamera yang dihapus otomatis dibuatkan **Issue**.

## 🛠️ Cara Penggunaan
Salin tautan playlist pada blok di atas ke VLC / PotPlayer / app IPTV, atau scan QR-nya.

## 📊 Status Kamera
<!-- STATUS:START -->
> 🕒 **22 Dec 2026 08:58 WIB** · Total **63** · 🟢 **38** · 🔴 **25**

| Kamera | Grup | Status | Uptime | Kualitas |
|---|---|:--:|:--:|:--:|
| A1 SPBU Simpang 4 | Banjarbaru | 🔴 | 50% | 1280x720 |
| A2 Ulin Simpang 4 | Banjarbaru | 🔴 | 50% | 1280x720 |
| A3 PTZ Simpang 4 | Banjarbaru | 🟢 | 100% | 1920x1080 |
| Arah Dispenduk Pangeran Antasari | Banjarbaru | 🟢 | 82% | 2560x1440 |
| Arah Gerbang ULM | Banjarbaru | 🟢 | 75% | 1280x720 |
| Arah Museum | Banjarbaru | 🔴 | 71% | 1280x720 |
| Arah Purnama ULM | Banjarbaru | 🟢 | 71% | 1920x1080 |
| B1 Simpang 4 BJB | Banjarbaru | 🟢 | 100% | 2560x1440 |
| B2 Cempaka Simpang 4 | Banjarbaru | 🔴 | 64% | — |
| Bundaran Kamaratih Arah Jalan Angkasa | Banjarbaru | 🔴 | 60% | 2688x1520 |
| Bundaran Kamaratih Arah Jalan Hercules | Banjarbaru | 🟢 | 100% | 2560x1440 |
| Bundaran Kamaratih Gerai Pelayanan Arah Banjarbaru | Banjarbaru | 🟢 | 100% | 2688x1520 |
| Bundaran Palam Trikora Taman PAMA | Banjarbaru | 🔴 | 68% | 2560x1440 |
| Bundaran Topi Toga | Banjarbaru | 🟢 | 75% | 1920x1080 |
| Bundaran Trikora Masjid Al-munawarah | Banjarbaru | 🟢 | 71% | 2560x1440 |
| C2 Banjarmasin Simpang 4 | Banjarbaru | 🟢 | 82% | 1920x1080 |
| C3 PTZ Simpang 4 | Banjarbaru | 🟢 | 89% | 1920x1080 |
| CCTV Pertigaan Kebun Karet | Banjarbaru | 🟢 | 64% | 2560x1440 |
| CCTV Pertigaan Trikora Arah RO Ulin | Banjarbaru | 🟢 | 75% | 2560x1440 |
| D1 Simpang 4 BJB | Banjarbaru | 🔴 | 67% | — |
| D2 Martapura Simpang 4 | Banjarbaru | 🟢 | 81% | 1920x1080 |
| Depan G.bhayangkara | Banjarbaru | 🟢 | 79% | 2560x1440 |
| Depan STIMIK Arah Banjarmasin | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Halte_minggu_raya | Banjarbaru | 🟢 | 76% | 1920x1080 |
| Jembatan Al-mansyur | Banjarbaru | 🟢 | 81% | 1920x1080 |
| Jembatan Cempaka 1 | Banjarbaru | 🔴 | 72% | 640x480 |
| Jembatan Cempaka 2 | Banjarbaru | 🟢 | 63% | 2560x1440 |
| Jembatan Kembar Arah Banjarbaru | Banjarbaru | 🟢 | 70% | 2688x1520 |
| Jembatan Kembar Arah Banjarmasin | Banjarbaru | 🟢 | 76% | 2560x1440 |
| Jembatan Kemuning | Banjarbaru | 🟢 | 67% | 1920x1080 |
| Jembatan Tonhar Landasan Ulin | Banjarbaru | 🟢 | 75% | 2688x1520 |
| JPO Dalam Selatan | Banjarbaru | 🔴 | 47% | — |
| Lapangan Murdjani PTZ | Banjarbaru | 🔴 | 50% | — |
| Perempatan Taruna Praja (barjad) | Banjarbaru | 🟢 | 73% | 2560x1440 |
| Pertigaan Ambulung | Banjarbaru | 🔴 | 68% | 2560x1440 |
| Pertigaan Sungai Ulin Arah Banjarbaru | Banjarbaru | 🟢 | 75% | 2560x1440 |
| Pertigaan Sungai Ulin Arah Mandiangin | Banjarbaru | 🟢 | 81% | 1920x1080 |
| Pertigaan Trikora RO Ulin Arah Masjid Agung | Banjarbaru | 🟢 | 81% | 2560x1440 |
| Polsek BJB Arah Banjarmasin | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Polsek BJB Arah Simpang Empat | Banjarbaru | 🟢 | 71% | 2560x1440 |
| PTZ Taman Mawar Arah SD | Banjarbaru | 🔴 | 80% | 1920x1080 |
| QMALL Arah Batas Kota | Banjarbaru | 🟢 | 100% | 3072x1728 |
| QMALL Arah Simpang Empat | Banjarbaru | 🔴 | 75% | 2560x1440 |
| Rebatig PTZ | Banjarbaru | 🟢 | 68% | 1920x1080 |
| STIMIK Arah Banjarbaru | Banjarbaru | 🟢 | 65% | 2560x1440 |
| Sultan Agung Arah Banjarbaru | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Taman Mawar | Banjarbaru | 🟢 | 50% | 2560x1440 |
| The Breeze Water Park | Banjarbaru | 🟢 | 100% | 2560x1440 |
| Trikora A.yani Ujung | Banjarbaru | 🟢 | 100% | 2560x1440 |
| Trikora Cempaka | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Trikora Cempaka Arah Banjarbaru | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Jembatan Patih Sisi Kanan | Banjarmasin | 🔴 | 92% | — |
| Jembatan Patih Turunan kanan | Banjarmasin | 🔴 | 92% | — |
| Jembatan SakaHarang | Banjarmasin | 🔴 | 92% | — |
| Pulau Insan | Banjarmasin | 🔴 | 87% | — |
| Taman Jahri Saleh Pintu Masuk | Banjarmasin | 🔴 | 81% | — |
| Taman Jahri Saleh View 1 | Banjarmasin | 🔴 | 81% | — |
| Taman Jahri Saleh View 2 | Banjarmasin | 🔴 | 81% | — |
| Taman Kelayan Basket | Banjarmasin | 🔴 | 85% | — |
| Taman Kelayan Sungai | Banjarmasin | 🔴 | 85% | — |
| TPS Kuripan | Banjarmasin | 🔴 | 92% | — |
| TPS Kuripan kanan | Banjarmasin | 🔴 | 92% | — |
| TPS Kuripan kiri | Banjarmasin | 🔴 | 92% | — |

_🔴 = gagal cek terakhir; dipertahankan maks 3 hari beruntun sebelum dihapus._
<!-- STATUS:END -->

## 📦 Data & Laporan
* [`data/uptime.csv`](data/uptime.csv) — dataset time-series online/offline + kualitas (open data).
* [`CHANGELOG.md`](CHANGELOG.md) — riwayat kamera masuk/keluar.
* [`REPORT.md`](REPORT.md) — laporan run terakhir.
* [`status.json`](status.json) — API mini (JSON) untuk developer.

## 🤖 Cara Kerja Otomatis
Tiap 03:00 WIB GitHub Actions: scrape sumber → kenali/migrasi entri lama → cek HLS (master→media→segmen) → hapus duplikat & yang mati 3 hari beruntun → tulis playlist, dataset, changelog, tabel README. Mingguan: refresh thumbnail via ffmpeg.

## 🤝 Kontribusi
Baca [CONTRIBUTING.md](CONTRIBUTING.md). Pakai template Issue untuk usul kamera baru / lapor kamera mati.
⚠️ **Harus kamera publik di Kalimantan Selatan! Kamera pribadi (kantor, rumah, dll.) dilarang kecuali memang untuk publik.**
