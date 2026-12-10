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
> 🕒 **10 Dec 2026 15:44 WIB** · Total **80** · 🟢 **67** · 🔴 **13**

| Kamera | Grup | Status | Uptime | Kualitas |
|---|---|:--:|:--:|:--:|
| A1 SPBU Simpang 4 | Banjarbaru | 🟢 | 75% | 1280x720 |
| A2 Ulin Simpang 4 | Banjarbaru | 🟢 | 81% | 1280x720 |
| A3 PTZ Simpang 4 | Banjarbaru | 🟢 | 62% | 1920x1080 |
| Arah Dispenduk Pangeran Antasari | Banjarbaru | 🟢 | 94% | 2560x1440 |
| Arah Gerbang ULM | Banjarbaru | 🟢 | 100% | 1280x720 |
| Arah Museum | Banjarbaru | 🟢 | 81% | 1280x720 |
| Arah Purnama ULM | Banjarbaru | 🔴 | 81% | 1920x1080 |
| Brimob Arah Simpang 3 | Banjarbaru | 🔴 | 50% | 2688x1520 |
| Bundaran Amaco | Banjarbaru | 🟢 | 100% | 1920x1080 |
| Bundaran Kamaratih Gerai Pelayanan Arah Jalan Angkasa | Banjarbaru | 🟢 | 80% | 2688x1520 |
| Bundaran Palam Trikora Depan Indomaret | Banjarbaru | 🔴 | 56% | 2560x1440 |
| Bundaran Palam Trikora Taman PAMA | Banjarbaru | 🟢 | 62% | 2560x1440 |
| Bundaran Topi Toga | Banjarbaru | 🟢 | 81% | 1920x1080 |
| Bundaran Trikora Masjid Al-munawarah | Banjarbaru | 🟢 | 69% | 2560x1440 |
| C2 Banjarmasin Simpang 4 | Banjarbaru | 🟢 | 94% | 1920x1080 |
| C3 PTZ Simpang 4 | Banjarbaru | 🟢 | 81% | 1920x1080 |
| CCTV Pertigaan Kebun Karet | Banjarbaru | 🟢 | 100% | 2560x1440 |
| CCTV Pertigaan Trikora Arah RO Ulin | Banjarbaru | 🟢 | 69% | 2560x1440 |
| D1 Simpang 4 BJB | Banjarbaru | 🟢 | 88% | 3072x1728 |
| D2 Martapura Simpang 4 | Banjarbaru | 🟢 | 78% | 1920x1080 |
| Depan G.bhayangkara | Banjarbaru | 🟢 | 81% | 2560x1440 |
| Depan Pasar Ulin Raya | Banjarbaru | 🟢 | 89% | 1920x1080 |
| Depan STIMIK Arah Banjarmasin | Banjarbaru | 🔴 | 75% | 2560x1440 |
| Halte_minggu_raya | Banjarbaru | 🟢 | 67% | 1920x1080 |
| Halte_stimik | Banjarbaru | 🟢 | 67% | 1920x1080 |
| Halte_unlam_1 | Banjarbaru | 🔴 | 33% | — |
| Jembatan Al-mansyur | Banjarbaru | 🟢 | 87% | 1920x1080 |
| Jembatan Cempaka 1 | Banjarbaru | 🟢 | 69% | 640x480 |
| Jembatan Cempaka 2 | Banjarbaru | 🟢 | 60% | 2560x1440 |
| Jembatan Kembar Arah Banjarbaru | Banjarbaru | 🔴 | 67% | 2688x1520 |
| Jembatan Kembar Arah Banjarmasin | Banjarbaru | 🟢 | 77% | 2560x1440 |
| Jembatan Kemuning | Banjarbaru | 🟢 | 67% | 1920x1080 |
| JPO Dalam Selatan | Banjarbaru | 🟢 | 67% | 2688x1520 |
| JPO Dalam Utara | Banjarbaru | 🟢 | 56% | 2688x1520 |
| JPO Tangga Selatan | Banjarbaru | 🔴 | 62% | 2688x1520 |
| JPO Tangga Utara | Banjarbaru | 🔴 | 78% | 2688x1520 |
| KM33 Utara Arah Banjarbaru | Banjarbaru | 🟢 | 81% | 1920x1080 |
| Lapangan Murdjani PTZ | Banjarbaru | 🟢 | 73% | 1920x1080 |
| Perempatan Taruna Praja (barjad) | Banjarbaru | 🟢 | 100% | 2560x1440 |
| Pertigaan Ambulung | Banjarbaru | 🟢 | 71% | 2560x1440 |
| Pertigaan Sungai Ulin Arah Banjarbaru | Banjarbaru | 🔴 | 67% | 2560x1440 |
| Pertigaan Sungai Ulin Arah Mandiangin | Banjarbaru | 🟢 | 100% | 1920x1080 |
| Pertigaan Trikora RO Ulin Arah Masjid Agung | Banjarbaru | 🟢 | 93% | 2560x1440 |
| Polsek BJB Arah Banjarmasin | Banjarbaru | 🟢 | 75% | 2560x1440 |
| Polsek BJB Arah Simpang Empat | Banjarbaru | 🟢 | 78% | 2560x1440 |
| PTZ Brimob Arah Palam | Banjarbaru | 🟢 | 94% | 1920x1080 |
| PTZ RO Ulin 33 Arah Banjarmasin | Banjarbaru | 🟢 | 60% | 1920x1080 |
| PTZ Taman Mawar Arah SD | Banjarbaru | 🔴 | 56% | 1920x1080 |
| QMALL Arah Batas Kota | Banjarbaru | 🟢 | 81% | 3072x1728 |
| QMALL Arah Simpang Empat | Banjarbaru | 🟢 | 81% | 2560x1440 |
| Rebatig PTZ | Banjarbaru | 🟢 | 69% | 1920x1080 |
| STIMIK Arah Banjarbaru | Banjarbaru | 🟢 | 79% | 2560x1440 |
| Sultan Agung Arah Banjarbaru | Banjarbaru | 🟢 | 75% | 2560x1440 |
| Sultan Agung Arah Banjarmasin | Banjarbaru | 🟢 | 100% | 2560x1440 |
| Taman Minggu Raya | Banjarbaru | 🔴 | 69% | 2560x1440 |
| The Breeze Water Park | Banjarbaru | 🟢 | 87% | 2560x1440 |
| Trikora A.yani Ujung | Banjarbaru | 🟢 | 100% | 640x480 |
| Trikora Cempaka | Banjarbaru | 🟢 | 75% | 2560x1440 |
| Trikora Cempaka Arah Banjarbaru | Banjarbaru | 🔴 | 50% | 2560x1440 |
| Bundaran Pintu Masuk Sabilal | Banjarmasin | 🔴 | 93% | — |
| Halaman Jembatan Pulau Bromo | Banjarmasin | 🟢 | 67% | 1280x720 |
| Jembatan Patih Sisi Kanan | Banjarmasin | 🟢 | 100% | 1920x1080 |
| Jembatan Patih Turunan kanan | Banjarmasin | 🟢 | 100% | 1280x720 |
| Jembatan Pulau Bromo Turunan | Banjarmasin | 🟢 | 79% | 1280x720 |
| Jembatan SakaHarang | Banjarmasin | 🟢 | 100% | 1920x1080 |
| Pulau Insan | Banjarmasin | 🟢 | 100% | 1920x1080 |
| Samping Tugu 0km | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Siring 0km | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Siring 0km 2 | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Siring 0km Panggung | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Siring Dermaga | Banjarmasin | 🟢 | 100% | 2560x1440 |
| Siring Pos Dermaga | Banjarmasin | 🟢 | 100% | 1280x720 |
| Taman Jahri Saleh Pintu Masuk | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Taman Jahri Saleh View 1 | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Taman Jahri Saleh View 2 | Banjarmasin | 🟢 | 86% | 1920x1080 |
| Taman Kelayan Basket | Banjarmasin | 🟢 | 86% | 2560x1440 |
| Taman Kelayan Sungai | Banjarmasin | 🟢 | 86% | 1920x1080 |
| TPS Kuripan | Banjarmasin | 🟢 | 100% | 1280x720 |
| TPS Kuripan kanan | Banjarmasin | 🟢 | 100% | 1920x1080 |
| TPS Kuripan kiri | Banjarmasin | 🟢 | 100% | 1280x720 |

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
