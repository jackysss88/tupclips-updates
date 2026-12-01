# TupClips Updates

Repo publik untuk **feed update TupClips**. Installer TupClips **tidak** disimpan di repo publik ini.

| Bagian | Lokasi | Akses |
|---|---|---|
| Source code | `https://github.com/jackysss88/tupclips` | Privat |
| Manifest update | repo ini (`update.json`) | Publik |
| Installer | `https://github.com/jackysss88/tupclips-downloads` | Privat, collaborator Read |

## Feed aplikasi

```text
https://raw.githubusercontent.com/jackysss88/tupclips-updates/main/update.json
```

Manifest hanya memberi tahu versi baru dan halaman rilis. Installer diunduh dari repo privat oleh pengguna yang sudah diberi akses.

## Akses download

1. Pemilik repo mengundang user sebagai collaborator di `tupclips-downloads` dengan role **Read**.
2. User menerima invitation GitHub.
3. User login ke GitHub, lalu membuka halaman release privat:
   `https://github.com/jackysss88/tupclips-downloads/releases`
4. Unduh installer dan verifikasi dengan `SHA256SUMS`.

Tanpa akun GitHub dan akses Read, halaman release privat akan tampil 404.

## Merilis versi baru

1. Build installer dari repo source privat.
2. Buat GitHub Release baru di repo privat `tupclips-downloads`.
3. Upload installer dan `SHA256SUMS` ke release tersebut.
4. Perbarui `update.json` di repo publik ini: `version`, `notes`, `url` ke halaman release privat.
5. Commit dan push `update.json`.

Jangan upload source code atau installer ke repo publik ini.

Catatan: installer belum ditandatangani (unsigned). Windows SmartScreen dapat menampilkan peringatan.
