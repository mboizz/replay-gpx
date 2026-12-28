# Replay GPX

Mengubah rekaman GPX lari, jalan kaki, pendakian, atau sepeda menjadi video replay di peta, format tegak 9:16.

## Cara pakai

1. Buka aplikasinya di Google Chrome.
2. Tekan **Buka file GPX**, lalu pilih file dari Garmin, Strava, atau aplikasi jam Anda.
3. Atur judul, kamera, peta, durasi, dan tema.
4. Tekan **Buat video**, tunggu selesai, lalu unduh atau bagikan.

Belum punya file GPX? Pakai `contoh/lari-pagi-malang.gpx`. Rutenya mengikuti jalan di Malang, tetapi waktu, detak jantung, dan elevasinya data buatan.

## Mengaktifkan GitHub Pages

Settings > Pages > Source: **Deploy from a branch** > Branch: **main**, folder **/ (root)** > Save. Alamatnya menjadi `https://NAMA-AKUN.github.io/NAMA-REPO/`.

Membuka `index.html` langsung dari perangkat tetap bisa, tetapi petanya mungkin tidak tampil karena server OpenStreetMap memerlukan alamat web asal.

## Privasi

- File GPX dibaca di perangkat dan tidak diunggah.
- Server peta menerima permintaan petak peta untuk area rute.
- Rute dalam radius 200 m dari titik awal dan akhir tidak digambar. Pengaturan ini aktif sejak awal dan bisa dimatikan.
- Jangan menyimpan file GPX pribadi di repo publik karena berisi lokasi, tanggal, dan jam aktivitas.

## Cara angka dihitung

- **Waktu bergerak** tidak menghitung saat berhenti (di bawah 0,15 m/detik) dan jeda antar rekaman.
- **Pace** dirata-ratakan pada jendela sekitar 30 detik.
- **Elevasi** dihaluskan pada jendela 60 m. Kenaikan di bawah 2 m tidak dihitung.

Karena itu angkanya bisa sedikit berbeda dari Garmin atau Strava.

## Lisensi pihak ketiga

- Peta: © kontributor OpenStreetMap (ODbL). Peta kontur: © OpenTopoMap (CC-BY-SA), SRTM.
- Rute contoh dihitung dari data OpenStreetMap (ODbL).
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT) © 2023 Vanilagy.
- IBM Plex (SIL Open Font License 1.1) © IBM Corp.
