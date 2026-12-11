# Memasang API Key XINGCHIAPI di OpenCode

Panduan untuk menggunakan **XINGCHIAPI di OpenCode V2** melalui terminal, browser, atau aplikasi Desktop pada komputer sendiri. Pilih antarmuka yang Anda sukai; konfigurasi API-nya sama.

Setiap pengguna memakai **API key miliknya sendiri** dan kuota akun XINGCHIAPI masing-masing. Repository ini berisi tutorial serta contoh konfigurasi yang bisa disalin.

## 1. Pasang OpenCode

### Aplikasi Desktop

Unduh OpenCode untuk Windows, macOS, atau Linux dari [halaman resmi OpenCode](https://opencode.ai/docs/#desktop). Pasang dan buka aplikasinya. Untuk memasukkan konfigurasi, ikuti langkah 2 sampai 4 di bawah menggunakan editor teks biasa.

### Terminal

Unduh binary CLI sesuai sistem operasi dari [halaman resmi OpenCode](https://opencode.ai/docs/#cli), lalu ikuti petunjuk pemasangannya. Pastikan perintah ini bisa dijalankan:

```sh
opencode --version
```

Pada macOS/Linux, alternatif pemasangan CLI adalah:

```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

Pada Windows, gunakan binary CLI Windows dari halaman resmi, ekstrak, lalu tambahkan folder yang berisi `opencode.exe` ke PATH. Buka terminal baru setelah mengubah PATH.

### Browser / Web

Pasang CLI terlebih dahulu di komputer Anda. Setelah konfigurasi API selesai pada langkah 2 sampai 4, jalankan `opencode pair` untuk membuka OpenCode melalui browser. Petunjuk lengkapnya ada pada langkah 5.

## 2. Ambil API key XINGCHIAPI

1. Masuk atau daftar di [XINGCHIAPI](https://api.xingchiapi.com/keys).
2. Buka halaman **API Keys**, lalu buat atau salin API key Anda.
3. Pastikan akun memiliki saldo/kuota dan izin memakai model yang dipilih.
4. Jika tersedia, buka **Use API Key → OpenCode** untuk melihat endpoint dan ID model akun Anda.

Endpoint contoh pada panduan ini: `https://api.xingchiapi.com/v1`. Contoh ID model: `gpt-6`. Gunakan endpoint dan ID model yang benar-benar tercantum pada akun Anda.

## 3. Buat file API key di komputer Anda

Konfigurasi global berlaku untuk proyek-proyek Anda. Lokasi folder bawaan:

| Sistem operasi | Folder konfigurasi |
| --- | --- |
| Windows | `%USERPROFILE%\.config\opencode` |
| macOS / Linux | `~/.config/opencode` |

**Windows:** buka File Explorer, masukkan `%USERPROFILE%\.config` pada kolom alamat, lalu buat folder `opencode` jika belum ada. Jika folder `.config` belum ada, buat di folder pengguna Anda.

**macOS:** di Finder, pilih **Go → Go to Folder**, masukkan `~/.config`, lalu buat folder `opencode` jika belum ada.

**Linux:** buka folder home, tampilkan file tersembunyi, lalu buka atau buat `.config/opencode`.

Jika memakai CLI, Anda juga bisa membuat folder dengan perintah berikut.

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode"
```

macOS / Linux:

```sh
mkdir -p ~/.config/opencode
```

Jika Anda pernah mengubah lokasi konfigurasi, jalankan `opencode debug paths config` dan gunakan folder yang ditampilkan.

Di folder tersebut, buat file teks bernama **`xingchiapi.key`**. Isi file dengan API key Anda saja:

```text
GANTI_DENGAN_API_KEY_ANDA
```

Ganti seluruh teks contoh di atas dengan kunci asli, tanpa tanda kutip dan tanpa awalan `Bearer`. Simpan file tersebut hanya di komputer Anda.

Pada Notepad Windows, gunakan **Save as type: All files** agar nama file tidak berubah menjadi `xingchiapi.key.txt`. Pada macOS, gunakan editor teks dengan mode plain text.

## 4. Buat konfigurasi OpenCode

Di folder yang sama, buat file **`opencode.json`**, lalu salin konfigurasi berikut. Anda juga dapat mengunduh [opencode.example.json](./opencode.example.json), menyalinnya ke folder konfigurasi, dan mengganti namanya menjadi `opencode.json`.

**Sudah memiliki `opencode.json` atau `opencode.jsonc`?** Cadangkan dan edit file yang sudah ada. Tambahkan entri `xingchiapi` ke dalam `providers`; pertahankan pengaturan lain. Jangan menempelkan dua dokumen JSON utuh dalam satu file.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "xingchiapi/gpt-6",
  "providers": {
    "xingchiapi": {
      "name": "XINGCHIAPI",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://api.xingchiapi.com/v1",
        "apiKey": "{file:./xingchiapi.key}"
      },
      "models": {
        "gpt-6": {
          "name": "GPT-6 via XINGCHIAPI"
        }
      }
    }
  }
}
```

Anda **tidak perlu mengganti** `{file:./xingchiapi.key}` dengan kunci asli. OpenCode membaca kunci dari file yang dibuat pada langkah 3.

Hasil akhirnya adalah dua file di folder konfigurasi:

```text
opencode/
├── opencode.json
└── xingchiapi.key
```

Contoh ini menggunakan model `gpt-6`. Jika akun Anda menyediakan ID lain, ubah `gpt-6` pada entri `models` dan pada nilai `model: "xingchiapi/gpt-6"`. Nama tampilan `GPT-6 via XINGCHIAPI` boleh Anda sesuaikan.

> Panduan ini menggunakan format OpenCode V2: `providers` dan `settings`. Beberapa contoh dari penyedia masih memakai bentuk lama `provider` dan `options`.

## 5. Gunakan melalui antarmuka pilihan Anda

### A. Terminal

Buka terminal di folder proyek yang ingin dikerjakan, lalu jalankan:

```sh
opencode
```

Di dalam OpenCode, ketik:

```text
/models
```

Pilih **GPT-6 via XINGCHIAPI**, atau nama model yang Anda tambahkan. Perintah `/models` diketik di kolom chat OpenCode, bukan langsung di PowerShell atau terminal sistem.

### B. Aplikasi Desktop

1. Buka aplikasi OpenCode dan buka/pilih folder proyek.
2. Buka sesi chat, lalu klik pemilih model di area percakapan.
3. Cari **XINGCHIAPI** atau **GPT-6 via XINGCHIAPI**, lalu pilih model tersebut.
4. Kirim pesan percobaan.

Konfigurasi dibaca dari folder global pada langkah 3. Anda tidak perlu memasukkan API key kembali pada setiap chat.

### C. Browser / Web

Di terminal komputer yang sudah dikonfigurasi pada langkah 2 sampai 4, jalankan:

```sh
opencode pair
```

1. Buka tautan yang ditampilkan di terminal melalui browser pada komputer yang sama. Tautan hanya berlaku satu kali dan kedaluwarsa setelah 5 menit; jalankan perintah kembali jika perlu.
2. Buka/pilih proyek dan masuk ke percakapan.
3. Pilih **GPT-6 via XINGCHIAPI** melalui pemilih model.
4. Kirim pesan percobaan.

Browser memakai konfigurasi OpenCode di komputer Anda. Membuka situs dokumentasi OpenCode saja tidak menghubungkan API key. Komputer yang menjalankan OpenCode perlu tetap menyala selama digunakan.

### Uji koneksi

Kirim pesan berikut dari terminal, aplikasi, atau web:

```text
Balas dengan: koneksi berhasil
```

Jika model membalas, permintaan chat berhasil. Permintaan menggunakan kuota XINGCHIAPI. Untuk tugas coding, pilih model dan endpoint yang mendukung tool calling.

OpenCode memuat perubahan konfigurasi secara otomatis. Jika model belum muncul di terminal OpenCode, gunakan `/reload`, lalu buka `/models` lagi. Pada web atau Desktop, buka kembali pemilih model setelah konfigurasi tersimpan.

## Mengganti model atau protokol API

ID model harus cocok dengan daftar model di akun XINGCHIAPI Anda. Model yang terlihat pada akun orang lain belum tentu tersedia pada akun Anda.

Konfigurasi contoh menggunakan protokol **OpenAI Chat Completions**. Jika petunjuk XINGCHIAPI untuk model tertentu mewajibkan **Responses API**, ganti nilai `package` menjadi:

```text
@opencode/ai/providers/openai-compatible/responses
```

Ikuti protokol yang didukung penyedia. Batas konteks, output, dan level reasoning dapat ditambahkan sesuai spesifikasi model; jangan menyalin angka model lain.

## Mengatasi masalah

| Masalah | Solusi |
| --- | --- |
| `opencode` tidak dikenali | Periksa pemasangan CLI dan PATH, lalu buka terminal baru. Desktop dapat digunakan melalui aplikasinya. |
| `401 Unauthorized` | Periksa kunci pada `xingchiapi.key`: kunci masih aktif, tanpa tanda kutip atau awalan `Bearer`. |
| `403 Forbidden` | Periksa izin API key dan akses model pada akun XINGCHIAPI. |
| `404` atau model tidak ditemukan | Cocokkan endpoint, ID model, dan protokol Chat/Responses dengan petunjuk penyedia. |
| `429 Too Many Requests` | Periksa batas permintaan dan kuota pada dashboard XINGCHIAPI. |
| Model XINGCHIAPI tidak muncul | Pastikan kedua file ada di folder konfigurasi aktif, JSON valid, dan pengaturan proyek tidak menimpa pengaturan global. |
| File kunci tidak terbaca | Pastikan namanya `xingchiapi.key`, bukan `xingchiapi.key.txt`, dan letaknya sama dengan `opencode.json`. |
| Konfigurasi tidak terbaca | Pastikan namanya `opencode.json`, bukan `opencode.json.txt`, dan gunakan format V2. |
| Chat berhasil, tetapi tugas coding gagal | Periksa dukungan tool calling pada model dan endpoint. |
| Model lama tetap digunakan | Pilih XINGCHIAPI secara langsung pada sesi aktif; perubahan default tidak selalu mengganti pilihan sesi lama. |

## Menjaga API key

Jangan unggah `xingchiapi.key` atau screenshot yang menampilkan kunci asli. Bagikan URL tutorial ini agar teman Anda dapat mengisi kunci miliknya sendiri. Jika kunci terlanjur dipublikasikan, cabut melalui dashboard XINGCHIAPI lalu buat kunci baru.

Repository menyertakan `.gitignore` untuk mengabaikan file kunci dan konfigurasi lokal saat menggunakan Git. File tersebut tidak mencegah unggahan manual melalui browser.

## Referensi

- [Unduh dan pasang OpenCode](https://opencode.ai/docs/)
- [Konfigurasi OpenCode](https://opencode.ai/docs/config)
- [Custom provider](https://opencode.ai/docs/providers#custom)
- [Pemilihan model](https://opencode.ai/docs/models)
- [OpenCode Web](https://opencode.ai/docs/cli/web)
- [API Keys XINGCHIAPI](https://api.xingchiapi.com/keys)

Panduan mengikuti dokumentasi OpenCode V2. Endpoint dan ID model contoh perlu dicocokkan dengan akun XINGCHIAPI masing-masing. Contoh konfigurasi diperiksa sebagai JSON; koneksi API berbayar tidak diuji dalam penyusunan panduan ini.
