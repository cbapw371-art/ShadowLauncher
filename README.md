# Shadow Launcher

Launcher Minecraft Java untuk Android 8+ (target awal: 1.20.1 + Fabric, RAM 2GB).
Dibuat oleh Maou. UI native (Android View), tanpa WebView, tanpa library UI tambahan.

Tahap:
1. Aplikasi dasar + unduhan hemat (versi, library, assets, Fabric, mod)  <- ada
2. Parser + editor layout kontrol (tambah / hapus / geser / perkecil)    <- ada
2.5. Menu utama baru, ikon, latar kustom, sistem renderer plugin         <- ada
2.6. Akun (offline + Microsoft), skin/cape offline, menu Performa,
     LWJGL 3.3.x, rencana peluncuran (argumen JVM + game)                <- ada di sini
3a. Runtime Java 17 buatan sendiri (runtime/build-runtime.sh)            <- skrip siap, belum pernah dijalankan
3b. Native LWJGL untuk Android (liblwjgl, openal, stb, ...)              <- belum
3c. GLFW + EGL (jendela, input, konteks OpenGL)                          <- belum
3d. Loader JNI: nyalakan JVM di proses terpisah, tombol Main             <- belum
4. Tuning RAM 2GB di HP nyata (ukur, lalu atur ulang)                    <- belum

## Fitur menu utama
- Sidebar: Beranda, Akun, Renderer, Performa, Tampilan, Kontrol, Info (landscape, bisa digulir).
- Latar kustom: foto (diperkecil maks 1920 px, dimuat RGB_565 sebesar layar) atau video
  (MediaPlayer tanpa suara, berhenti saat launcher tidak terlihat). Ada slider gelapkan latar.
- Info: kredit "Dibuat oleh Maou".

## Renderer plugin
Renderer = folder `renderers/<id>/` di penyimpanan internal app berisi `renderer.json` + file `.so`.
Impor dari menu Renderer: pilih file `.zip` atau satu file `.so` (misalnya libmobileglues.so).
Satu `.so` tanpa json akan dibuatkan `renderer.json` otomatis.

Contoh `renderer.json`:

    {
      "id": "mobileglues",
      "name": "MobileGlues",
      "description": "Renderer OpenGL ke GLES",
      "lib": "libmobileglues.so",
      "env": { "NAMA_VARIABEL": "nilai" }
    }

Keamanan impor: hanya nama file datar yang diambil dari zip (aman dari zip-slip), file `.so`
harus berformat ELF, ukuran paket maks 120 MB.
Catatan: sistem ini baru mengelola daftar dan pilihan renderer. Pemuatan `lib` dan penerapan `env`
ke game dikerjakan di tahap 3.


## Akun
- Offline: nama 3-16 karakter (huruf, angka, _). UUID offline standar Minecraft.
- Microsoft: login "device code" (kode di browser, tanpa WebView). Butuh Client ID aplikasi Azure milik sendiri
  (portal.azure.com, aktifkan "Allow public client flows") yang sudah disetujui Mojang lewat
  aka.ms/AppRegistrationForMinecraft. Tanpa persetujuan, Mojang menjawab 403.
- Token Microsoft disimpan di penyimpanan privat aplikasi dan diperbarui otomatis lewat refresh token.

## Skin dan cape
- Akun Microsoft: diambil dari server Mojang, tidak perlu apa-apa.
- Akun offline: pilih PNG skin (64x64 / 64x32) dan cape (64x32). File disimpan sebagai
  `game/CustomSkinLoader/LocalSkin/{skins,capes}/<nama>.png` dan dibaca mod CustomSkinLoader
  (ikut terpasang bila opsi "Skin dan cape akun offline" dicentang).

## Performa (HP RAM kecil)
- Slider RAM game (batas atas = setengah RAM HP), skala resolusi render, skala GUI, batas FPS.
- Tombol "Terapkan setelan hemat" dan peringatan sebelum main kalau RAM kosong kurang.
- options.txt diisi nilai awal ringan (jarak render 4, partikel minimal, grafis cepat) hanya bila
  pemain belum pernah mengaturnya.

## LWJGL
Jar Java diunduh dari Maven Central: LWJGL 3.3.x tertinggi (default 3.3.6). Seri 3.4.x lebih baru tetapi
Minecraft 1.20.1 dibuat untuk 3.3.x. Library native Android dibangun sendiri di tahap 3b
(build resmi LWJGL untuk arm64 memakai glibc dan tidak bisa dimuat di Android).

## Runtime Java (tahap 3a)
`runtime/build-runtime.sh` membangun OpenJDK 17 untuk Android arm64 dari source resmi OpenJDK 17u
dengan patch bionic dari proyek Termux (dikunci ke satu commit, dicek sha256). Konfigurasi: headless,
tanpa kompiler C2, tanpa ZGC/Shenandoah/JVMCI, lalu di-jlink hanya berisi modul yang dibutuhkan.
Jalankan lewat workflow "Build Shadow Runtime". Uji lokal tahap patch: `ONLY=prep bash runtime/build-runtime.sh`.

## Build
Taruh ShadowLauncher.zip di root repo + .github/workflows/build.yml (APK) dan build-runtime.yml (runtime),
lalu jalankan workflow-nya di tab Actions. Hasil ada di Artifacts.
