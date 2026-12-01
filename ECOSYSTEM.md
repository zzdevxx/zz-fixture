# ECOSYSTEM.md | zz-fixture

Katalog profil lampu panggung. Sumbernya XML QLC+ `FixtureDefinition` (`.qxf`), targetnya JSON ZZLUXORA (`.zfx`).

Dokumen ini adalah kontrak lintas repo. Isi dan hash diambil dari berkas aktual pada 2 Desember 2026.

---

## 1. Posisi dalam ekosistem

| Repo | Peran | Lokal | Remote |
|:---|:---|:---|:---|
| **zz-fixture** | Katalog `.qxf` (sumber) | `D:\ANDREAS\PERSONAL\zz-fixture` | [github](https://github.com/zzdevxx/zz-fixture) |
| zzluxora | Konsol yang memuat `.zfx` hasil turunan | `D:\ANDREAS\PERSONAL\zzluxora\fixtures` | [github](https://github.com/zzdevxx/zzluxora) |

Arah ketergantungan: **keluar**. `.qxf` di sini adalah sumber. `.zfx` di `zzluxora/fixtures/` diturunkan dari sini dan wajib punya nama dasar serta urutan label kanal yang sama.

Peta ekosistem lengkap: [../zzluxora/ECOSYSTEM.md](../zzluxora/ECOSYSTEM.md)

---

## 2. Katalog

| Nama dasar | Produsen | Model | Jumlah kanal | Ringkas |
|:---|:---|:---|---:|:---|
| `zzdree-36X` | zzdree | 36X | 3 | RGB murni tanpa kanal dimmer |
| `Alien-AL36` | Alien | AL36 | 8 | Dimmer, RGB, Program, Speed |
| `Illumsolid-YSP01` | Illumsolid | YSP01 | 8 | Dimmer, RGBW, Program |
| `Kumastb-STL47` | Kumastb | STL47 | 8 | Dimmer, RGBW, Strobe, Program, Speed |
| `Wisdom-54X3` | Wisdom | 54X3 | 8 | Dimmer, Strobe, Effect, Speed, RGB |

Semua `.qxf` dibuat dengan QLC+ `4.14.4`, penulis `zzdree_`.

---

## 3. Kontrak konversi `.qxf` ke `.zfx`

| Aspek | `.qxf` (sumber) | `.zfx` (target) |
|:---|:---|:---|
| Format | XML `FixtureDefinition` QLC+ | JSON |
| Kanal | elemen `<Channel Name="...">` | array `channels[].label` |
| Urutan | urutan elemen di XML | urutan `index` 1..N |
| Warna | elemen `<Colour>` | field `type` (`red`, `green`, `blue`, `white`) |
| Nilai awal | tidak ada | `default_value` per kanal |

Aturan yang tidak boleh dilanggar: jumlah kanal dan urutan label harus identik. `verify_ecosystem.py` membandingkan `qxf_channels` dengan `zfx_channels` secara berurutan, dan kegagalan urutan dihitung sebagai pelanggaran.

Contoh bentuk `.qxf`:

```xml
<Channel Name="Red">
  <Group Byte="0">Intensity</Group>
  <Colour>Red</Colour>
  <Capability Min="0" Max="255"></Capability>
</Channel>
```

Bentuk padanannya di `.zfx`:

```json
{"index": 2, "label": "Red", "type": "red", "default_value": 0}
```

---

## 4. Aturan sinkronisasi

1. Profil baru dibuat sebagai `.qxf` di repo ini lebih dulu. `.zfx` di repo konsol adalah turunan.
2. Menambah profil berarti mengubah dua repo: `zz-fixture` dan `zzluxora/fixtures/`.
3. Jangan menambah `.zfx` tanpa pasangan `.qxf`. Pemeriksa akan gagal.
4. Jangan menambah `.qxf` tanpa pasangan `.zfx`. Pemeriksa juga akan gagal, karena arah pemeriksaannya dari `.qxf` menuju `.zfx`.
5. Cara memeriksa pasangan dan urutan nama dasar tanpa Python:

```powershell
$q = Get-ChildItem 'D:\ANDREAS\PERSONAL\zz-fixture\*.qxf' | ForEach-Object { $_.BaseName } | Sort-Object
$z = Get-ChildItem 'D:\ANDREAS\PERSONAL\zzluxora\fixtures\*.zfx' | ForEach-Object { $_.BaseName } | Sort-Object
"qxf: $($q -join ', ')"
"zfx: $($z -join ', ')"
"identik: $((($q -join '|') -eq ($z -join '|')))"
```

6. Perubahan profil yang mengubah jumlah kanal wajib disertai pembaruan di naskah skripsi dan portal bila nama atau jumlah profil disebut di sana.

---

## 5. Status verifikasi terakhir

| Pemeriksaan | Hasil |
|:---|:---|
| Nama dasar `.qxf` vs `.zfx` | 5 dari 5 identik |
| Urutan label kanal | diperiksa oleh `verify_ecosystem.py` |
| Branch | `main`, upstream `github/main` |
| Remote | `origin`, `codeberg`, `github` |
| Commit terakhir | `b7f9999` 30 Nov 2026 |

---

## 6. Bagian lain ekosistem

| Ekosistem | Repo | Dokumen |
|:---|:---|:---|
| Banklycs | banklycs, banklycs-download | [../banklycs/ECOSYSTEM.md](../banklycs/ECOSYSTEM.md) |
| Kinglight | kinglight, kinglight-download | [../kinglight/ECOSYSTEM.md](../kinglight/ECOSYSTEM.md) |
| ZZLUXORA (skripsi) | esp32-artnet-dmx, zz-fixture, zzluxora, zzluxora-download, zzluxora-thesis | [../zzluxora/ECOSYSTEM.md](../zzluxora/ECOSYSTEM.md) |
