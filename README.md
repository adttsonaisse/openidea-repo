# openidea-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`openidea-bin`** (repack dari `.deb` Linux `amd64` resmi [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) — IDE natif Rust + Tauri yang terinspirasi IntelliJ IDEA).

Paket ini dibuat dengan membongkar langsung `.deb` resmi `OpenIDEA_<ver>_amd64.deb` menjadi `.pkg.tar.zst` tanpa kompilasi ulang dan tanpa `debtap`, lengkap dengan binary `/usr/bin/openidea`, `OpenIDEA.desktop`, ikon hicolor, plugin `libgsttauriasset.so`, serta lisensi Apache-2.0 upstream.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish openidea-repo -> Run workflow**):

1. cek rilis stable desktop terbaru upstream lewat GitHub API (mengabaikan draft, prerelease, mobile, dan nightly);
2. kalau versinya berubah (atau asset/DB belum terbit), perbarui `pkgver`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[openidea-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/openidea-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu openidea-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
openidea
```

Atau lewat menu aplikasi (`OpenIDEA`).

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis stable baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
