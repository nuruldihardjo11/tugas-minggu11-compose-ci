# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/nuruldihardjo11/tugas-minggu11-compose-ci/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Nurul Rahma A. Diharjo
**NIM:** 202557201030
**Mata kuliah:** Teknologi Open Source

## Deskripsi
Workflow ini memvalidasi sintaks file docker-compose.yml secara otomatis setiap ada push ke branch main dan setiap ada Pull Request.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB (tugas minggu 10)
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env

## Cara kerja workflow
Workflow dipicu oleh push ke main dan pull_request. Ia punya satu job bernama validate yang berjalan di ubuntu-latest dengan tiga step: checkout kode repo, menyalin .env.example menjadi .env, lalu menjalankan docker compose config -q untuk memeriksa sintaks file Compose tanpa menjalankan container.

## Bukti
1. Run hijau di tab Actions
   ![Run hijau](bukti/1-run-hijau.png)
2. Pull Request dengan check gagal (merah)
   ![PR merah](bukti/2-pr-merah.png)
3. Badge status di README
   ![Badge](bukti/3-badge.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/nuruldihardjo11/tugas-minggu11-compose-ci/pull/1

## Kendala dan cara mengatasinya
Saat sengaja merusak indentasi docker-compose.yml di branch uji-gagal, check pada Pull Request berubah merah. Pada step "Validasi file compose" muncul pesan error:

yaml: while parsing a block mapping at <unknown position>: line 9, column 5: did not find expected key

Pesan ini berarti ada indentasi yang salah pada baris 9 sehingga YAML tidak bisa dibaca. Saya mengatasinya dengan mengembalikan indentasi file ke bentuk semula, lalu push ke branch yang sama sehingga check berubah hijau dan PR bisa di-merge.

## Refleksi singkat
CI membuat kesalahan pada file Compose ketahuan beberapa detik setelah push, bukan saat dijalankan di tempat lain. Dengan begitu perubahan yang merusak konfigurasi bisa diperbaiki sebelum digabung ke main.
