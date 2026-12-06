# Sentra Digital Batam - Layanan Contoh DevOps

Artefak praktikum mata kuliah DevOps, Politeknik Negeri Batam.

## Prasyarat

- Linux atau WSL2, Python 3.10 ke atas, Bash 5, curl

## Menjalankan

    ./setup.sh

Skrip menyiapkan virtual environment, memasang dependensi, menjalankan aplikasi pada port 5000 (ubah lewat variabel PORT), lalu melakukan smoke test. Tekan Ctrl+C untuk menghentikan aplikasi. Log tersimpan di /tmp/sentra-deploy.log.

## Berkas yang tersedia

| Berkas | Fungsi |
|---|---|
| setup.sh | Menyiapkan venv, memasang dependensi, menjalankan aplikasi, smoke test |
| lib/common.sh | Fungsi logging dan validasi bersama |
| src/app.py | Aplikasi Flask contoh |
| requirements.txt | Daftar dependensi Python |
| sysreport.sh | Laporan kesehatan sistem ringkas (ambang disk bawaan 80%) |
| buat-log.sh | Pembuat log sintetis untuk latihan analisis |
| HANDOVER.md | Dokumen serah terima |
| POSTMORTEM.md | Catatan blameless postmortem |

## Catatan keamanan

Berkas .env, log, dan folder .venv tidak disimpan di repository (lihat .gitignore).
Pipeline dikelola dengan GitHub Actions.
