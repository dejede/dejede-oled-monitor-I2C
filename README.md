<div align="center">

# &#128223; Dejede OLEDMON

**Monitor router OpenWrt di layar OLED mungil 128x64, diatur langsung dari LuCI**

![OpenWrt](https://img.shields.io/badge/OpenWrt-23.05%20%7C%2024.10-00B5E2?logo=openwrt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776ab?logo=python&logoColor=white)
![OLED](https://img.shields.io/badge/OLED-SSD1306%20128x64-111111)
![Versi](https://img.shields.io/badge/versi-1.0.0--1-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

[Apa ini?](#apa-ini) &middot; [Tampilan](#tampilan) &middot; [Instalasi](#instalasi) &middot; [Pengaturan](#pengaturan) &middot; [Masalah umum](#masalah-umum)

</div>

---

## Apa ini?

**Dejede OLEDMON** (`luci-app-oled-monitor`) adalah aplikasi untuk router **OpenWrt** yang menampilkan informasi di layar **OLED SSD1306 0.96 inci I2C**: sinyal modem, kecepatan internet, cuaca, jadwal salat, jam, kondisi router, dan teks promosi berjalan.

Semua diatur dari browser lewat **Services &rarr; Dejede OLEDMON**. Perubahan dibaca otomatis dalam &plusmn;2 detik, tanpa restart.

| | Scene | Isi |
|---|---|---|
| &#128246; | **Utama** | Sinyal, operator, band, suhu modem, kecepatan UP/DOWN, running text. 6 tata letak |
| &#127780; | **Cuaca** | Suhu, kelembapan, angin, prakiraan, ikon animasi dan emoji. 6 tata letak |
| &#128292; | **Running Text** | Teks layar penuh, 5 gaya. Scene berganti setelah teks selesai lewat |
| &#128338; | **Jam** | Jam dan tanggal |
| &#128421; | **Info Router** | CPU, RAM, suhu, uptime, load, jumlah perangkat |
| &#128332; | **Jadwal Salat** | Waktu salat berikutnya dan jadwal harian |

Tambahan: efek transisi antar scene, tema terbalik, putar 180&deg;, dan redup otomatis di malam hari.

---

## Tampilan

Tiap gambar di bawah adalah satu pilihan tampilan yang bisa dipilih di LuCI. Scene Utama dan Cuaca juga punya opsi **cycle** yang berganti layout otomatis.

<div align="center">

### &#128246; Scene Utama

<table>
<tr>
<td align="center"><img src="preview/utama_classic.png" width="240"><br><b>Classic</b><br><sub>Teks kecepatan UP/DWN + panah animasi</sub></td>
<td align="center"><img src="preview/utama_big.png" width="240"><br><b>Big</b><br><sub>Angka sinyal besar, panah animasi</sub></td>
<td align="center"><img src="preview/utama_hud.png" width="240"><br><b>HUD</b><br><sub>Gauge busur sinyal dan bar UP/DN</sub></td>
</tr>
<tr>
<td align="center"><img src="preview/utama_graph.png" width="240"><br><b>Graph</b><br><sub>Grafik garis UP dan DOWN</sub></td>
<td align="center"><img src="preview/utama_meter.png" width="240"><br><b>Meter</b><br><sub>VU meter bersegmen + peak hold</sub></td>
<td align="center"><img src="preview/utama_radar.png" width="240"><br><b>Radar</b><br><sub>Radar berputar, target = kekuatan sinyal</sub></td>
</tr>
</table>

### &#127780; Scene Cuaca

<table>
<tr>
<td align="center"><img src="preview/cuaca_classic.png" width="240"><br><b>Classic</b><br><sub>Ikon cuaca, suhu besar, kelembapan dan angin</sub></td>
<td align="center"><img src="preview/cuaca_anim.png" width="240"><br><b>Anim</b><br><sub>Ikon cuaca bergerak</sub></td>
<td align="center"><img src="preview/cuaca_emoji.png" width="240"><br><b>Emoji</b><br><sub>Wajah ekspresif + tips cuaca bergantian</sub></td>
</tr>
<tr>
<td align="center"><img src="preview/cuaca_detail.png" width="240"><br><b>Detail</b><br><sub>Daftar suhu, lembab, angin, terasa</sub></td>
<td align="center"><img src="preview/cuaca_forecast.png" width="240"><br><b>Forecast</b><br><sub>Prakiraan 3 jam, hujan, UV, matahari</sub></td>
<td align="center"><img src="preview/cuaca_full.png" width="240"><br><b>Full</b><br><sub>Wajah emoji + rincian lengkap</sub></td>
</tr>
</table>

### &#128292; Scene Running Text

<table>
<tr>
<td align="center"><img src="preview/teks_plain.png" width="240"><br><b>Plain</b><br><sub>Teks besar polos + bar progress</sub></td>
<td align="center"><img src="preview/teks_cyber.png" width="240"><br><b>Cyber</b><br><sub>Equalizer, bingkai, efek glitch</sub></td>
<td align="center"><img src="preview/teks_matrix.png" width="240"><br><b>Matrix</b><br><sub>Hujan karakter digital</sub></td>
</tr>
<tr>
<td align="center"><img src="preview/teks_scanner.png" width="240"><br><b>Scanner</b><br><sub>Sinar pemindai membalik warna teks</sub></td>
<td align="center"><img src="preview/teks_wave.png" width="240"><br><b>Wave</b><br><sub>Teks bergelombang + gelombang sinus</sub></td>
<td></td>
</tr>
</table>

### &#128338; Jam, &#128421; Info Router &amp; &#128332; Jadwal Salat

<table>
<tr>
<td align="center"><img src="preview/jam.png" width="240"><br><b>Jam</b><br><sub>Jam besar, detik, tanggal, bar progres detik</sub></td>
<td align="center"><img src="preview/info_router.png" width="240"><br><b>Info Router</b><br><sub>CPU, RAM, suhu, uptime, load, jumlah perangkat</sub></td>
</tr>
<tr>
<td align="center"><img src="preview/salat_berikutnya.png" width="240"><br><b>Salat Berikutnya</b><br><sub>Nama salat, jam, dan hitung mundur</sub></td>
<td align="center"><img src="preview/salat_jadwal.png" width="240"><br><b>Jadwal Salat</b><br><sub>6 waktu harian, yang berikutnya ditandai</sub></td>
</tr>
</table>

<sub>Gambar dibuat dengan data contoh. Bentuk huruf di router bisa sedikit berbeda.</sub>

</div>

---

## Kebutuhan

| Perangkat keras | Perangkat lunak |
|---|---|
| Router OpenWrt dengan bus I2C | OpenWrt 23.05 / 24.10 dengan LuCI |
| OLED SSD1306 128x64 I2C (`0x3C`) | `python3`, `python3-pillow`, `luma.oled` |
| Modem seluler (diuji: Dell DW5821e) | Driver I2C dan `modeminfo` |

> [!IMPORTANT]
> Bawaan program memakai **bus I2C nomor 2**, alamat **0x3C**, dan interface **wwan0**. Jika router Anda berbeda, ubah `I2C_PORT`, `I2C_ADDRESS`, atau `NET_IFACE` di bagian atas `/usr/bin/oled_monitor.py`.

---

## Instalasi

### Langkah 1: pasang dependensi di router

```sh
ssh root@192.168.1.1

opkg update
opkg install python3 python3-pip python3-pillow i2c-tools kmod-i2c-core kmod-i2c-algo-bit
pip3 install luma.oled
```

### Langkah 2: cek OLED terdeteksi

```sh
i2cdetect -y 2     # alamat 3c harus muncul
```

### Langkah 3: kirim paket ke router

Jalankan di **PC**, dari folder proyek:

```sh
scp -O dist/luci-app-oled-monitor_1.0.0-1_all.ipk root@192.168.1.1:/tmp/
```

### Langkah 4: pasang paket

Jalankan di **router**:

```sh
opkg install --force-reinstall /tmp/luci-app-oled-monitor_1.0.0-1_all.ipk
```

Layanan otomatis diaktifkan dan dijalankan.

### Langkah 5: buka LuCI

Masuk ke **Services &rarr; Dejede OLEDMON**, lalu tekan `Ctrl+F5`. Jika menu belum muncul, logout dan login lagi.

<details>
<summary><b>Cara lain: tanpa paket .ipk (install.sh)</b></summary>

Salin folder proyek ke router, lalu jalankan skripnya:

```sh
scp -O -r . root@192.168.1.1:/tmp/oledmon
ssh root@192.168.1.1 "sh /tmp/oledmon/install.sh"
```

Catatan: `install.sh` tidak menimpa init script yang sudah ada.
</details>

> [!NOTE]
> OpenWrt 25.x memakai `apk`, sehingga file `.ipk` tidak bisa dipasang di sana.

---

## Pengaturan

| Bagian | Yang bisa diatur |
|---|---|
| **Status layanan** | Start, Stop, Restart, pindah scene, log |
| **Tema & Transisi** | Tema, kecerahan, putar 180&deg;, efek transisi, redup malam |
| **Scene Utama** | Durasi, tata letak, isi dan kecepatan running text |
| **Scene Cuaca** | Durasi, tata letak, kota atau lat/lon, satuan, interval update |
| **Scene Running Text** | Durasi minimal, gaya, 3 bagian teks, kecepatan, glitch |
| **Jam & Info Router** | Aktif/nonaktif dan durasi |
| **Jadwal Salat** | Aktif/nonaktif, durasi, metode (default Kemenag RI) |

Durasi bawaan: Utama **60 dtk**, Cuaca **20 dtk**, Running Text **15 dtk**, lainnya **10 dtk**.

Contoh lewat terminal:

```sh
uci set oled_monitor.weather.city='Bogor'
uci set oled_monitor.ticker.text1='DEJEDE'
uci commit oled_monitor
```

---

## Masalah umum

<details>
<summary><b>OLED tidak menyala</b></summary>

- Pastikan `i2cdetect -y <bus>` menampilkan `3c`.
- Periksa kabel SDA, SCL, VCC, GND.
- Sesuaikan `I2C_PORT` di `/usr/bin/oled_monitor.py`.
</details>

<details>
<summary><b>Tampil NO DATA atau NO MODEMINFO</b></summary>

Jalankan `modeminfo` di terminal dan pastikan keluarannya JSON.
</details>

<details>
<summary><b>Cuaca atau jadwal salat tidak muncul</b></summary>

Keduanya butuh internet dan dilewati sampai data pertama berhasil diambil.
</details>

<details>
<summary><b>Melihat log</b></summary>

```sh
tail -f /var/log/oled_monitor.log
/etc/init.d/oled_monitor restart
```
</details>

---

## Untuk pengembang

```sh
python tools/preview_scenes.py   # buat ulang gambar preview (butuh Pillow)
python tools/build_ipk.py        # build paket .ipk ke folder dist/
```

Versi paket diambil dari `PKG_VERSION` dan `PKG_RELEASE` di `Makefile`.

| Folder | Isi |
|---|---|
| `htdocs/` | Halaman LuCI |
| `root/` | Program, init script, konfigurasi |
| `tools/` | Skrip preview dan build |
| `preview/` | Gambar semua scene |
| `dist/` | Hasil build `.ipk` |

## Uninstall

```sh
opkg remove luci-app-oled-monitor
```

---

<div align="center">

**DEJEDE** &middot; Photo & Video Services

[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B6285236578999-25D366?logo=whatsapp&logoColor=white)](https://wa.me/6285236578999)

<sub>Lisensi MIT &middot; Data cuaca oleh <a href="https://open-meteo.com/">Open-Meteo</a> &middot; Jadwal salat oleh <a href="https://aladhan.com/">Aladhan</a></sub>

</div>
