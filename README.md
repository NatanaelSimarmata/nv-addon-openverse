# nv-addon-openverse — Openverse (Creative Commons / domain publik)

Addon NovarioN untuk audio berlisensi terbuka dari **Openverse** (di baliknya: Freesound,
Jamendo, Wikimedia Commons, ccMixter). Tanpa akun; token anonim hanya bila kena rate limit.

## Yang dilakukan addon

- Memanggil `api.openverse.org/v1/audio/` dengan filter lisensi (`cc0,by,by-sa,pdm` default).
- **Hanya menerima URL berkas yang benar-benar bisa diunduh.** Tautan endpoint API
  Freesound (`/apiv2/sounds/.../download/`) yang menjawab 401 dibuang, dan `alt_files`
  ikut dipertimbangkan bila URL utamanya tidak layak.
- **Menormalkan bitrate** (Openverse memberi `bit_rate` dalam bit/s) ke kbps sebelum
  menetapkan kelas, supaya tidak ada lagi `128000 >= 192` yang salah label.
- Memverifikasi header beberapa kandidat teratas lewat `Range`; kelas final mengikuti header.

## Cara pakai

1. `cp config.example.json config.json`.
2. `./run.sh` atau `run.bat` (port default **8789**).
3. Periksa: `python3 selftest.py piano` atau `curl http://127.0.0.1:8789/ov-selftest`.
4. Tempel `http://<ip-lan>:8789/manifest.json` di **NovarioN → Pengaturan → Sumber**.

## Konfigurasi penting

| Kunci | Arti |
|---|---|
| `ov_license` | Filter lisensi, mis. `cc0,by,by-sa,pdm` |
| `ov_page_size` | Hasil per halaman (default 20) |
| `ov_verify` | Jumlah kandidat yang header-nya diverifikasi (default 4) |
| `ov_token` | Token anonim Openverse (opsional, untuk rate limit yang lebih tinggi) |
| `ov_timeout` | Timeout HTTP (default 8 s) |

## Rute tambahan

- `GET /ov-selftest` (atau `/selftest`) — contoh respons nyata API Openverse untuk verifikasi cepat.
- `GET /stream/{id}` — mengambil detail satu audio dari Openverse lalu memilih URL terbaik dan memprobingnya.

## Batasan yang jujur

- Mayoritas katalog Openverse adalah **MP3/OGG**, jadi kelasnya biasanya `high` atau `low`
  (dan berkas `low` sengaja tidak dipakai NovarioN untuk tier tinggi). Addon ini paling berguna
  sebagai pencari sumber berlisensi dan kadang penyedia WAV/FLAC.
- Rate limit anonim ada; isi `ov_token` bila perlu.
- Atribusi tetap kewajibanmu: medan `license`, `license_url`, dan `landing` disertakan
  di setiap hasil.

## Keamanan (v1.1.0)

- **Bind default `127.0.0.1`.** Addon hanya menerima koneksi dari komputer yang
  menjalankannya. Untuk memakai dari HP di jaringan rumah, ubah jadi
  `"host": "0.0.0.0"` di `config.json` (sadar risiko: perangkat lain di jaringan
  yang sama juga bisa memakai addon, aktifkan `token` bila jaringan tidak
  dipercaya).
- **Rute sensitif menuntut `token`** bila `token` diisi: `/search`, `/stream/{id}`,
  `/file/`, `/dav/`, `/raw/`, `/debug/`, `/stats`, `/rescan`, `/reindex`,
  `/health`, `/selftest`. Token dibandingkan dengan `hmac.compare_digest`.
  Cara utama: header `X-Addon-Token` atau `Authorization: Bearer <token>`.
  Parameter `?token=` tetap diterima demi kompatibilitas NovarioN (protokol
  addon hanya bisa menambah parameter query); matikan dengan
  `"allow_query_token": false`.
- **URL berkas tidak memuat token tetap.** `streamURL` yang dikirim ke NovarioN
  memakai tiket sementara (`?k=<exp>.<hmac>`, masa berlaku `ticket_minutes`),
  jadi token aktif tidak pernah muncul di URL yang tercatat di log/perantara.
- **Host header tidak dipercaya mentah.** `public_base` kosong + `Host` tidak
  berbentuk host/port yang sah -> addon memakai `127.0.0.1:<port>`.
  `X-Forwarded-Host` hanya dipakai bila `"trust_forwarded_host": true`.
- **Pesan galat tidak bocor.** HTTP 500 mengirim pesan generik; rincian hanya ke log.
- **`Content-Disposition` di-escape** (tanpa CR/LF/kutip liar).
- **Cache dibatasi**: `cache_max` entri + TTL (`cache_ttl_minutes`), entri terlama dibuang.
