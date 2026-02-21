# Cara Instal Visual Studio Code di Windows

Dokumen ini memandu Anda melakukan instalasi Visual Studio Code (VS Code) dari tahap pengunduhan hingga aplikasi siap digunakan.

## Prasyarat
Sebelum memulai, pastikan perangkat Anda memenuhi spesifikasi minimum berikut:

| Komponen | Spesifikasi Minimum |
| :--- | :--- |
| **Prosesor** | 1.6 GHz atau lebih cepat |
| **RAM** | 1 GB |
| **Penyimpanan** | 200 - 500 MB ruang kosong |
| **OS** | Windows 10/11, macOS, atau Linux |

- [ ] Memiliki koneksi internet stabil.
- [ ] Memiliki hak akses Administrator pada PC.

## Langkah-langkah Instalasi

### 1. Unduh Installer
Jika Anda belum memiliki file instalasi:
1. Buka browser dan kunjungi [code.visualstudio.com](https://code.visualstudio.com/).
2. Klik tombol **Download for Windows**.
3. Simpan file `VSCodeUserSetup-x64.exe` ke folder unduhan Anda.

### 2. Jalankan Wizard Instalasi
1. Klik dua kali pada file installer yang telah diunduh.
2. Jika muncul peringatan keamanan, pilih **Yes** atau **Run**.
3. Pilih opsi **I accept the agreement**, lalu klik **Next**.

### 3. Konfigurasi Lokasi & Shortcut
1. Pilih lokasi folder instalasi (disarankan biarkan *default*), klik **Next**.
2. Pada bagian *Select Additional Tasks*, centang semua opsi (termasuk **Add to PATH**) untuk memudahkan integrasi sistem. Klik **Next**.

### 4. Finalisasi
1. Tinjau ringkasan instalasi pada halaman **Ready to Install**, lalu klik **Install**.
2. Setelah proses selesai, klik **Finish**. VS Code akan terbuka secara otomatis.

## Verifikasi Instalasi
Untuk memastikan VS Code terpasang dengan benar di sistem (PATH), buka **Terminal** atau **Command Prompt**, lalu ketik perintah berikut:

`code --version`

Jika muncul angka versi (misal: `1.85.1`), maka instalasi berhasil.

## Troubleshooting
* **Ruang Disk Penuh:** Pastikan drive C: memiliki ruang kosong minimal 500MB.
* **Installer Corrupt:** Jika muncul error saat ekstrak file, unduh ulang installer dengan koneksi internet yang lebih stabil.