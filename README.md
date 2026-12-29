# Mixdeck DJ

Aplikasi DJ berbasis web dengan dua deck bergaya CDJ dan mixer bergaya DJM. Semuanya ada dalam satu file `index.html`: tidak perlu instalasi, tidak perlu server, dan lagu tidak pernah dikirim ke mana pun. Semua pemrosesan terjadi di browser.

> Buka lewat GitHub Pages, muat lagu dari perangkatmu, lalu mulai mixing.

---

## Fitur utama

### Deck (gaya CDJ)
- Jog wheel dengan scratch, mode vinyl/CDJ, dan pitch bend di pinggir jog untuk mengejar beat.
- Pitch fader (±8/16/50%) dengan **Master Tempo** (phase vocoder, tetap halus di tempo ekstrem) dan **key shift**.
- CUE, hot cue (8 pad), memory cue, loop dan auto loop, beat jump, slip, reverse, brake, dan spin.
- SYNC dengan beat grid, termasuk sync half/double time.
- Waveform gabungan dua deck dengan zoom, overview, serta penanda phrase (INTRO, CHORUS, OUTRO, dll).
- Analisis otomatis saat lagu ditambahkan ke library: BPM, beat grid, kunci nada (Camelot), dan auto cue.

### Mixer (gaya DJM)
- EQ 3 band (mode isolator atau EQ), trim, Color FX, fader kanal, dan crossfader dengan kurva yang bisa diatur.
- **Beat FX** yang mengikuti BPM: Echo, Ping Pong, Spiral, Tape Echo, Reverb, Trans, Flanger, Phaser, Filter, Pitch, Roll, Crush.
- Headphone cue (split cue), mikrofon, output booth (Chrome/Edge), dan limiter master.
- Rekam mix langsung dari aplikasi.

### STEM
- Pisahkan **vokal, drum, bass, dan instrumen** secara real-time lewat pad STEM.
- **STEM DSP**: ringan, jalan di semua perangkat.
- **STEM AI** (opsional, untuk laptop/PC): memakai model HT-Demucs v4 di GPU lewat WebGPU, dengan hasil yang jauh lebih bersih. Lihat [STEM AI](#stem-ai).

### Library
- Tambah lagu dari perangkat. Lagu tersimpan di browser (IndexedDB), jadi tetap ada saat aplikasi dibuka lagi.
- Playlist, pencarian, filter BPM/kunci yang cocok dengan deck yang sedang diputar, dan riwayat lagu (bisa diekspor).
- Streaming dari Audius, Jamendo, atau URL langsung.
- **USB / flashdisk** seperti slot USB di CDJ: pilih flashdisk sekali, lalu di Chrome/Edge lagunya terbaca otomatis setiap kali flashdisk dicolok. Lagu bisa langsung dimuat ke deck 1/2.
- **Playlist dari aplikasi DJ lain** di flashdisk/folder: rekordbox (ekspor USB `PIONEER/rekordbox/export.pdb` atau file XML), Serato (`_Serato_/Subcrates/*.crate`), Traktor (`.nml`) dan M3U/M3U8/PLS. Lagunya bisa dimuat ke deck atau playlist-nya diimpor ke Pustaka. Engine DJ dan database rekordbox 6/7 (`exportLibrary.db`) belum didukung.

### Controller dan perangkat
- **Controller DJ MIDI plug-and-play**: sekitar 97 model dikenali otomatis (Pioneer DDJ, CDJ mode MIDI, Numark, Hercules, Denon, Reloop, Roland, dll). Untuk merek lain tersedia MIDI learn.
- **HP sebagai remote jog**: pindai kode QR, lalu HP menjadi jog wheel dan mini mixer untuk laptop.
- **[MixGrid](https://github.com/cloudiswhite/mixgrid) sebagai pad controller**: tombol **MixGrid** membuka pad 4×4 atau 8×8 untuk hot cue, loop, stem, EQ kill, sampler, beat jump, dan Beat FX. Di laptop yang sama langsung tersambung lewat tab lain; dari HP atau tablet (termasuk iPhone dan iPad) cukup scan QR. Lampu pad mengikuti status deck.
- **Sync ke MixMotion (VJ)**: tombol VJ mengirim beat, BPM, crossfader dan judul lagu ke [MixMotion](https://github.com/cloudiswhite/mixmotion) lewat MixDeck Link, jadi visual ikut musik. Di satu laptop langsung tersambung (tab lain, domain sama); dari HP cukup scan QR di MixMotion → LINK. Ada juga tombol AUTO, strobo, blackout dan scene 1–8 untuk mengendalikan VJ dari Mixdeck.
- Shortcut keyboard untuk kedua deck. Daftar lengkapnya ada di menu bantuan.
- Tampilan khusus HP (landscape) dan tablet, plus kualitas grafis yang menyesuaikan otomatis dengan kemampuan perangkat.

---

## Cara pakai

1. Buka aplikasi di browser (lihat [Browser yang didukung](#browser-yang-didukung)).
2. Tekan **LOAD** atau buka **Library**, lalu tambahkan lagu dari perangkatmu.
3. Tunggu sampai analisis lagu selesai, lalu muat lagu ke deck 1 atau deck 2.
4. Mainkan, atur tempo, dan mix. Pengaturan ada di menu **Audio**.

Di iPhone, matikan mode senyap (silent) agar suara keluar.

---

## Browser yang didukung

| Perangkat | Browser | Catatan |
|---|---|---|
| Laptop/PC (Windows, Mac, Linux) | Chrome, Edge | Semua fitur, termasuk MIDI dan STEM AI |
| Laptop/PC | Firefox | Tanpa controller MIDI dan STEM AI |
| Mac | Safari | Tanpa controller MIDI |
| Android | Chrome | Controller MIDI lewat kabel OTG |
| iPhone / iPad | Safari | Tanpa controller MIDI (keterbatasan iOS) |

---

## STEM AI

STEM AI memakai model **HT-Demucs v4** untuk memisahkan stem dengan kualitas jauh di atas STEM DSP.

- Aktifkan di **Audio › Analisis › STEM AI: Nyala**.
- Butuh Chrome/Edge di laptop/PC dengan WebGPU. Disarankan RAM 8 GB ke atas dan GPU terpisah atau Apple Silicon.
- Model (±173 MB) diunduh sekali saja di pemakaian pertama, lalu disimpan di browser.
- Setiap lagu diproses di latar sekali saja saat dimuat ke deck. Selama prosesnya belum selesai, pad STEM memakai STEM DSP, lalu otomatis pindah ke AI.

File model ada di folder `ai/` (20 file `htdemucs-v1.part1` sampai `part20`, masing-masing ±9 MB). Folder ini harus berada di samping `index.html`.

---

## Controller DJ (MIDI)

Colokkan controller lewat USB, buka aplikasi di Chrome/Edge, klik di mana saja, lalu izinkan akses MIDI. Controller yang dikenali akan langsung terpetakan: play, cue, sync, pitch, jog, EQ, fader, crossfader, browse/load, hot cue, dan lampu LED.

Preset bisa dipilih manual di **Audio › Controller DJ (MIDI)**. Untuk controller yang tidak dikenali, tekan tombol **MIDI**, ketuk kontrol di layar, lalu gerakkan kontrol di controller.

**Disclaimer MIDI:** dukungan controller hanya bisa di browser yang mendukung Web MIDI: Chrome, Edge, Opera, atau Brave di Windows, Mac, Linux, dan Android. Safari (Mac, iPad, iPhone) dan semua browser di iPad/iPhone belum mendukung. Mapping otomatis diambil dari data alamat MIDI koleksi mapping open source Mixxx. Mapping ini tidak dibuat atau diuji oleh produsen, dan belum semua controller diuji dengan perangkat asli, jadi sebagian tombol, lampu, atau jog bisa berbeda atau tidak berfungsi. CDJ/XDJ hanya didukung dalam mode MIDI (bukan HID/Pro DJ Link). Pakai MIDI learn atau pilih preset lain bila ada yang tidak cocok. Pioneer DJ, Numark, Hercules, Denon DJ, dan merek lain adalah merek dagang pemiliknya; Mixdeck tidak berafiliasi dengan mereka.

---

## Struktur repo

```
index.html      aplikasi lengkap (HTML, CSS, JavaScript dalam satu file)
ai/             model STEM AI (htdemucs-v1.part1 … part20 + README.txt)
README.md       dokumen ini
```

## Menjalankan sendiri

Cukup host semua file di atas sebagai situs statis, misalnya di GitHub Pages: **Settings › Pages › Deploy from a branch**. Aplikasi butuh HTTPS (atau `localhost`) agar fitur seperti AudioWorklet, MIDI, dan WebGPU aktif. Untuk uji lokal:

```bash
python -m http.server 8000
# buka http://localhost:8000
```

---

## Kredit dan lisensi pihak ketiga

- **HT-Demucs** (Hybrid Transformer Demucs), Alexandre Défossez dkk., Meta AI. Lisensi MIT. Diekspor ke ONNX dengan demucs-onnx (MIT). Lihat [facebookresearch/demucs](https://github.com/facebookresearch/demucs).
- **ONNX Runtime Web**, Microsoft. Lisensi MIT. Dimuat dari jsDelivr.
- **Mixxx**: alamat MIDI controller diambil dari koleksi mapping open source Mixxx. Lihat [mixxxdj/mixxx](https://github.com/mixxxdj/mixxx).
- **PeerJS** (MIT) untuk remote HP, dan **qrcode-generator** (MIT) untuk kode QR.
- Audius dan Jamendo untuk streaming; lagu tetap mengikuti lisensi masing-masing.
