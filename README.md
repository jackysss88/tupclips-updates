# TupClips Updates

Repo publik untuk **feed update TupClips**. Installer TupClips **tidak** disimpan di repo publik ini.

| Bagian | Lokasi | Akses |
|---|---|---|
| Source code | `https://github.com/jackysss88/tupclips` | Privat |
| Manifest update | repo ini (`update.json`) | Publik |
| Installer | `https://github.com/tupclips-download/tupclips-downloads` | Privat, tim `tupclips-downloaders` |

## Feed aplikasi

```text
https://raw.githubusercontent.com/jackysss88/tupclips-updates/main/update.json
```

Manifest hanya memberi tahu versi baru dan halaman rilis. Installer diunduh dari repo privat oleh pengguna yang sudah diberi akses.

## Akses download

1. Owner organization `tupclips-download` mengundang user menjadi member organization.
2. Owner menambahkan user ke tim [`tupclips-downloaders`](https://github.com/orgs/tupclips-download/teams/tupclips-downloaders).
3. User menerima invitation GitHub.
4. User login ke GitHub, lalu membuka halaman release privat:
   `https://github.com/tupclips-download/tupclips-downloads/releases`
5. Unduh installer dan verifikasi dengan `SHA256SUMS`.

Tanpa akun GitHub dan keanggotaan tim `tupclips-downloaders`, halaman release privat akan tampil 404.

## Merilis versi baru

1. Build installer dari repo source privat.
2. Buat GitHub Release baru di repo privat organization `tupclips-download/tupclips-downloads`.
3. Upload installer dan `SHA256SUMS` ke release tersebut.
4. Perbarui `update.json` di repo publik ini: `version`, `notes`, `url` ke halaman release privat.
5. Commit dan push `update.json`.

Jangan upload source code atau installer ke repo publik ini.

Catatan: installer belum ditandatangani (unsigned). Windows SmartScreen dapat menampilkan peringatan.
