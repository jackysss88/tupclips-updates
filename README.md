# TupClips Updates

Repo publik untuk **feed update dan installer TupClips**.

Source code TupClips tetap privat di:

- https://github.com/jackysss88/tupclips (private)

Repo ini hanya berisi:

- `update.json` — manifest yang dibaca aplikasi TupClips.
- GitHub Releases — installer Windows/Linux dan `SHA256SUMS`.

## Feed aplikasi

```text
https://raw.githubusercontent.com/jackysss88/tupclips-updates/main/update.json
```

Aplikasi memeriksa manifest ini saat dibuka. Notifikasi hanya menampilkan info dan tombol unduh; tidak ada instalasi otomatis.

## Rilis terbaru

- [TupClips 1.1.1](https://github.com/jackysss88/tupclips-updates/releases/tag/v1.1.1)
- [SHA256SUMS](https://github.com/jackysss88/tupclips-updates/releases/download/v1.1.1/SHA256SUMS)

Catatan: installer belum ditandatangani (unsigned). Windows SmartScreen dapat menampilkan peringatan.

## Merilis versi baru

1. Build installer dari repo source privat.
2. Buat GitHub Release baru di repo ini, misalnya tag `v1.2.0`.
3. Upload installer dan `SHA256SUMS`.
4. Perbarui `update.json` agar `version`, `url`, dan `downloads` menunjuk ke rilis baru.
5. Commit dan push `update.json`.

Jangan upload source code ke repo ini.
