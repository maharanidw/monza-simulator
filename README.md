# Monza 3D F1 Pit Stop Simulator (Monte Carlo)

Visualisasi 3D interaktif berbasis **Three.js** untuk Tugas Besar Pemodelan Matematika (Kelompok 5 — Departemen Matematika ITS):  
**Pemodelan Stokastik Strategi *Pit Stop* Formula 1 Berbasis Data Menggunakan Simulasi Monte Carlo (Studi Kasus: Autodromo Nazionale Monza 2022–2025).**

## Fitur Utama
- **Lintasan 3D Asli Monza (`X, Y, Z`)** diekstrak dari telemetri FastF1, lengkap dengan *pit lane*, 2 garasi & *pit box* 3D, serta label tikungan Monza.
- **Perbandingan 1-Stop (`MEDIUM → HARD`) vs 2-Stop (`MEDIUM → HARD → MEDIUM`)** berdasarkan parameter estimasi OLS data aktual 2022–2024.
- **Model 3D Safety Car** dengan lampu strobo berkedip (Skenario 2: Lap 32–34) + tombol lompat cepat ke momen *pit stop* dan SC.
- **Live Monte Carlo Lab (`N = 1.000` CRN)** langsung di browser untuk uji *what-if* degradasi ban, *pit loss*, dan peluang SC secara *real-time*.
- **Mode Terang & Mode Gelap** (optimal untuk layar proyektor kelas).

## Akses via GitHub Pages
Setelah di-push ke GitHub, aktifkan di **Settings → Pages → Build and deployment → Deploy from a branch (`main` / `/ (root)`)**, lalu buka:
```text
https://<username-github>.github.io/<nama-repo>/
```
