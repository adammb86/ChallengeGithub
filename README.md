# ChallengeGithub

Latihan kerja bersama dengan Git dan GitHub untuk mata kuliah RPL 1: tiap mahasiswa menambahkan data presensinya ke satu file yang sama.

## Isi proyek

Tiga file CSV dengan dua kolom, `NIM` dan `Nama`:

- `presensi.csv`: contoh awal
- `presensiifsatu.csv`: untuk kelas IF 1
- `presensiifdua.csv`: untuk kelas IF 2

## Cara mengerjakan

1. Tekan **Fork** di GitHub untuk membuat salinan repo ini di akun Anda.
2. Unduh salinan itu dan buat branch baru:

   ```bash
   git clone https://github.com/NAMA-AKUN-ANDA/ChallengeGithub.git
   cd ChallengeGithub
   git switch -c presensi-nama-anda
   ```

3. Tambahkan satu baris berisi NIM dan nama Anda di file kelas Anda.
4. Simpan dan kirim perubahannya:

   ```bash
   git add presensiifsatu.csv
   git commit -m "Menambah presensi"
   git push -u origin presensi-nama-anda
   ```

5. Buka pull request ke repo ini.

Kalau muncul *merge conflict*, artinya ada teman yang mengubah baris yang sama. Gabungkan kedua baris, hapus tanda `<<<<<<<`, `=======`, dan `>>>>>>>`, lalu commit lagi. Inilah inti dari latihan ini.

Latihan ini dipakai pada 2021. Sekarang repo ini disimpan sebagai contoh.
