# Urutan unggah ke GitHub
1. Buat file `.github/workflows/build-apk.yml` di repo (Add file > Create new file, ketik path lengkapnya). Workflow di dalam ZIP tidak dibaca GitHub.
2. Unggah `tetris-bot.zip` ke root repo (jangan diganti nama), ATAU ekstrak dulu lalu unggah isinya sehingga `www/` ada di root (bukan `tetris-bot/www/`).
3. Actions > Build APK > Run workflow > unduh artifact `app-debug`.
Bila mengganti index.html padahal ZIP masih dipakai, perbarui ZIP-nya juga.

# Checklist sebelum release
- [ ] Portrait dan landscape: papan utuh, tombol tidak terpotong notch.
- [ ] Back Android: tekan 1x = jeda, 2x = keluar.
- [ ] HP DPI tinggi: kotak tajam, ukuran benar setelah diputar.
- [ ] Pindah aplikasi lalu kembali: game jeda, tidak lompat/freeze.
- [ ] Turbo/Demo 10 menit: tetap berjalan.
- [ ] Rekor dan status suara tersimpan setelah aplikasi ditutup.
- [ ] appId sudah diganti. Untuk Play Store perlu AAB release bertanda tangan, bukan APK debug.
