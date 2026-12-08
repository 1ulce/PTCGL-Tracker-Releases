[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Rekam, putar ulang, dan analisis pertandingan Pokémon TCG Live (PTCGL) Anda. Tanpa langkah tambahan: pasang Tracker lalu masuk, dan log pertarungan setiap pertandingan disimpan serta diunggah otomatis, sehingga bisa Anda tinjau giliran demi giliran di PTCGL Replayer. Gratis untuk Windows dan macOS.

## Unduh

| OS | Unduh |
|---|---|
| Windows | **[Microsoft Store (disarankan)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Unduh .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 atau lebih baru)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (disarankan)**: Ditandatangani oleh Microsoft, sehingga jarang diperingatkan antivirus. Pembaruan datang otomatis.
>
> Tidak yakin Mac mana yang Anda pakai? Buka menu Apple → "Tentang Mac Ini". "Apple M1/M2/M3…" berarti Apple Silicon; "Intel" berarti Intel.

Versi lama dan catatan rilis ada di [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ Satu-satunya pengaturan PTCGL yang wajib diubah

Agar replay dianalisis dengan benar, ubah pengaturan ini menjadi **OFF** di PTCGL. Setelah dimatikan, Tracker dan Replayer bisa membaca log pertarungan Anda.

1. Buka pengaturan PTCGL (SETTINGS).
2. Cari bagian "BATTLE LOG SETTINGS".
3. **Hapus centang "HIDE CARD IDS FROM EXPORT"** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Jika log tidak berisi ID kartu, replay tidak bisa menampilkan gambar kartu dan unggahan gagal.

> Jika log tidak tersimpan, aktifkan **WINDOWED** di `VIDEO OPTIONS`. Anda bisa memainkan PTCGL dalam bahasa apa pun yang didukung.

## Instalasi

### Windows

1. **Microsoft Store**: buka [halaman Store](https://apps.microsoft.com/detail/9NJ267DKPGZ0) lalu klik "Dapatkan".
2. **.exe**: unduh `PTCGL Tracker.exe`, letakkan di folder mana saja, lalu jalankan. Tidak perlu instalasi.
3. Tracker sudah berjalan jika ikonnya muncul di system tray.

> Versi .exe dan versi Store tidak bisa berjalan bersamaan. Saat beralih ke versi Store, tutup versi .exe dan matikan "Jalankan saat startup" di menu tray-nya terlebih dahulu. Pengaturan, status login, dan log yang tersimpan tetap terbawa.

### macOS

1. Unduh zip yang sesuai dengan Mac Anda (Apple Silicon atau Intel).
2. Ekstrak lalu pindahkan `PTCGL Tracker.app` ke folder Applications.
3. Saat pertama kali, klik kanan aplikasi dan pilih "Buka".
4. Izinkan PTCGL Tracker di Pengaturan Sistem → Privasi & Keamanan → **Perekaman Layar** dan **Aksesibilitas**, lalu tutup dan jalankan ulang Tracker.

## Cara pakai

1. Jalankan PTCGL Tracker (tetap berjalan di system tray / bilah menu).
2. Mainkan pertandingan di PTCGL.
3. Di layar hasil, Tracker otomatis mengeklik "BATTLE LOG".
4. Log pertarungan disimpan ke `~/PTCGLLogs/`.

## Fitur

- **Replay dan catatan** — masuk dengan akun PTCG Tools dan log Anda diunggah ke [PTCGL Replayer](https://replay.ptcgtools.com), tempat Anda bisa memutar ulang pertandingan giliran demi giliran. Menang/kalah per dek dan per musim dihitung otomatis.
- **Dasbor** — buka dari menu tray untuk melihat pertandingan terbaru, statistik menang/kalah, grafik rating, peringkat rating antarpengguna Tracker, dan turnamen.
- **HUD dek** — ekspor dek dari PTCGL ke Tracker dengan sekali klik dan lihat daftar kartunya di jendela kecil di samping game.
- **Turnamen** — cari dan ikuti turnamen [PTCGL Tournament](https://tournament.ptcgtools.com). Pada hari pertandingan, Anda diberi tahu soal pembagian meja dan tenggat; log meja Anda dikirim otomatis.
- **Tampilkan dek di siaran** — dengan ekstensi Twitch "PTCGL Deck Viewer", penonton bisa melihat dek yang sedang Anda pakai.

## Pembaruan

- **Versi Microsoft Store**: pembaruan datang melalui Store. Jika versi baru keluar saat Tracker berjalan, "Perbarui" muncul di menu tray dan dasbor.
- **.exe / macOS**: pemberitahuan muncul saat versi baru dirilis. Perbarui dari menu tray.
- Jika ada pembaruan wajib, Tracker hanya menjeda unggahan sampai Anda memperbarui. Log pertarungan tetap disimpan dan dikirim setelah pembaruan. Unggahan tidak dijeda pada hari turnamen yang Anda ikuti.

## Panduan, ketentuan, dan privasi

- [Panduan](https://tracker.ptcgtools.com/guide)
- [Ketentuan Layanan](https://tracker.ptcgtools.com/terms)
- [Kebijakan Privasi](https://tracker.ptcgtools.com/privacy)

## Persyaratan

- Windows 10 / 11
- macOS 12 atau lebih baru

## Bahasa yang didukung

- Aplikasi: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Log pertarungan: semua bahasa yang didukung PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## Aplikasi saudara

- [PTCGL Replayer](https://replay.ptcgtools.com) — Putar ulang pertandingan giliran demi giliran dan lihat rasio menang Anda.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Cari dan ikuti turnamen PTCGL online.
- [PokeVPN](https://pokevpn.com) — VPN yang dibuat untuk Pokémon TCG Live.

## Masukan

Laporkan bug atau permintaan melalui [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), "Umpan Balik / Laporan Bug" di menu tray, atau email (ptcgtools@gmail.com).

## Lisensi

MIT License

---

<sub>PTCGL Tracker adalah alat buatan penggemar yang tidak resmi dan tidak berafiliasi dengan, didukung, atau disponsori oleh The Pokémon Company, Nintendo, Creatures Inc., atau GAME FREAK inc. Pokémon dan nama terkait adalah merek dagang dari pemiliknya masing-masing.</sub>
