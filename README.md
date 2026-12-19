# Universal Spectrum Studio Pro

Pembaruan pada branch `feature/18-spectrum-modes`.

## 18 mode visualizer
Mempertahankan 8 mode awal dan menambahkan 10 mode baru:
9. Live Waveform
10. Circular Equalizer
11. Spectrum Waterfall
12. Bass Pulse Rings
13. Neon Mountain
14. Oscilloscope
15. 3D Hologram Grid
16. Laser Spectrum
17. Plasma Waves
18. Nebula Particles

Semua mode memakai data frekuensi dari analyser Web Audio yang sudah ada dan dirender ke canvas utama. Audio upload, demo beat, timer, background, rekaman, dan ekspor tetap berada di aplikasi.

## Catatan mixer
Mixer yang ada pada repository saat ini adalah channel strip stereo untuk satu sumber audio (gain, pan, EQ, compressor, master). Ini **bukan** mixer multitrack 4 stem. Pemisahan AI juga tidak berjalan di browser; hasil stem dari layanan eksternal harus diimpor pada aplikasi yang mendukung channel stem.

## Menjalankan
Website statis: buka `index.html` melalui HTTPS/local web server. PWA memakai `manifest.webmanifest` dan `sw.js`.
