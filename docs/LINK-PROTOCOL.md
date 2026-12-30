# MixDeck Link

Protokol sederhana supaya aplikasi MixDeck (DJ, VJ, controller, dan lainnya) bisa saling terhubung di browser yang sama.

## Transport

- `BroadcastChannel("mixdeck")`: antar-tab atau antar-jendela di origin (domain) yang sama.
- `window.postMessage(msg, "*")`: dari atau ke iframe induk dan jendela `opener`.
- Di dalam halaman: `window.MixMotion.send({type, ...})` dan `window.MixMotion.state()`.
- Beda perangkat (PeerJS / WebRTC): MixMotion → LINK → SIAPKAN KODE menampilkan kode 10 karakter dan QR. Aplikasi lain membuka `peer.connect("mixmotion-" + kode, {metadata: {link: 1}})` lalu mengirim pesan yang sama sebagai JSON. MixMotion membalas lewat koneksi itu juga. QR berisi alamat Mixdeck + `#vj-<kode>`, jadi Mixdeck langsung tersambung.

Setiap pesan berupa objek JSON dengan `app` (string yang diawali `mix`, misalnya `mixdeck-dj`) dan `type`. Pesan dari aplikasinya sendiri diabaikan.

## Pesan yang diterima MixMotion

| type | Field | Efek |
|---|---|---|
| `hello` | – | VJ membalas dengan `state` |
| `bpm` | `bpm` (40–240) | Set BPM (jika IKUT BPM aktif) |
| `beat` | `n` (0 = downbeat), `bpm` opsional | Picu ketukan dan samakan fase (jika IKUT BEAT aktif) |
| `crossfader` | `value` 0–1 | Gerakkan crossfader (jika IKUT FADER aktif) |
| `track` | `title`, `artist` | Tampilkan judul lagu di panel Audio |
| `ping` | – | Hanya menandai koneksi masih hidup (dikirim tiap 2 detik bila tidak ada pesan lain) |
| `vj` | `action`: `clip` (`deck` 0/1, `index`), `scene` (`index` 0–7), `auto`, `cut` (`value`), `strobe` (`on`), `blackout` (`on`) | Kendalikan VJ dari jarak jauh |

## Pesan yang dikirim MixMotion (`app: "mixmotion"`)

| type | Field |
|---|---|
| `hello` | `bpm` |
| `state` | `bpm`, `crossfader`, `clips` (nama klip aktif per deck); dikirim tiap 2 detik dan saat berubah |
| `beat` | `n` (0–3), `bpm` |
| `scene` | `index` |

Semua pesan juga membawa `v: 1` dan `t` (timestamp dalam ms).

## MixGrid (pad controller)

MixGrid mengendalikan Mixdeck lewat pesan yang sama bentuknya, dengan `app: "mixgrid"` dan `cid` (id acak per halaman).

- Browser yang sama: `BroadcastChannel("mixdeck")`, langsung tersambung.
- Beda perangkat: `peer.connect("mixdeck-" + kode, {metadata: {app: "mixgrid"}, serialization: "json"})`. Kode dan QR ada di Mixdeck → MixGrid. Host PeerJS-nya sama dengan HP Jog. QR berisi alamat MixGrid + `#deck-<kode>`.

| type | Arah | Field |
|---|---|---|
| `hello`, `bye` | MixGrid → Mixdeck | – |
| `act` | MixGrid → Mixdeck | `id`, `on` (true = tekan, false = lepas) |
| `ping` | MixGrid → Mixdeck | `at`; tiap 1 detik. Setelah 7 detik tanpa pesan, semua pad yang ditahan dilepas |
| `here` | Mixdeck → MixGrid | Mixdeck baru dibuka |
| `pads` | Mixdeck → MixGrid | `lit` (daftar id yang menyala), `smp` (nama sampel), `decks` (`title`, `bpm`, `playing`); saat berubah dan tiap 2 detik |
| `pong` | Mixdeck → MixGrid | `to`, `at` |
| `clock` | Mixdeck → MixGrid | `bpm` (sudah termasuk pitch), `beat` (ketukan sejak beat grid, kelipatan 4 = awal bar) dari deck yang paling keras; tiap 200 ms selama ada deck yang diputar |

`id` diakhiri huruf deck `A` atau `B`:

- Pad 1-8 per mode: `hot`, `hotx` (hapus cue), `loop`, `jump`, `smp`, `key`, `stem`, `mem`. Contoh: `hot3A`, `stem1B`. Mode pad di layar Mixdeck tidak berubah.
- Tombol: `play`, `cue`, `sync`, `pfl`, `masterTempo`, `quant`, `slip`, `reverse`, `brake`, `spin`, `loop`, `loopIn`, `loopOut`, `loopHalf`, `loopDouble`, `jumpBack`, `jumpFwd`, `bendUp`, `bendDown`, `tempoReset`, `searchFwd`, `searchBack`.
- EQ kill selama ditahan: `killLo`, `killMid`, `killHi`.
- Beat FX tanpa huruf deck: `bfxOn`, `bfxBeatUp`, `bfxBeatDown`, `bfx_echo` dan seterusnya.

## Contoh (dari aplikasi MixDeck DJ)

```js
const link = new BroadcastChannel("mixdeck");
link.postMessage({ app: "mixdeck-dj", type: "bpm", bpm: 124 });
link.postMessage({ app: "mixdeck-dj", type: "beat", n: 0 });
link.postMessage({ app: "mixdeck-dj", type: "track", title: "Judul", artist: "Artis" });
link.onmessage = e => { if (e.data.app === "mixmotion") console.log(e.data); };
```
