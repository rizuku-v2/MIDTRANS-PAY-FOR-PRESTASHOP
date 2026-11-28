# Midtrans Pay for PrestaShop — Community Builds

| Informasi | Detail |
| :--- | :--- |
| **Maintainer** | Community Fork ([rizuku-v2](https://github.com/rizuku-v2)) |
| **Repository** | https://github.com/rizuku-v2/PrestaShop |
| **Base Modul** | Midtrans Pay `v2.8.1` (Official Midtrans) |
| **Lisensi** | MIT License *(Hak cipta asli tetap milik Midtrans)* |
| **Status** | `Unofficial / Community Maintained` |

> [!NOTE]
> Seluruh paket build di bawah ini merupakan hasil penyesuaian komunitas dari modul resmi **Midtrans Pay v2.8.1** agar dapat berjalan lancar di berbagai versi PrestaShop (`1.7.8.8` hingga `8.2.8`), PHP `7.1` hingga `8.3`, serta Smarty `3` dan `4`.

> [!WARNING]
> Disarankan selalu melakukan pengujian terlebih dahulu di lingkungan lokal (**Laragon** / **XAMPP**) atau mode **Sandbox** sebelum digunakan di toko *live*.

---

## Matriks Kompatibilitas Semua Build

| Versi PrestaShop | Rentang PHP | Smarty | File Build (Direkomendasikan) |
| :--- | :--- | :--- | :--- |
| **PS 8.2.8** | `8.1 – 8.3` | `4.x` | `midtranspay-v2.8.3-ps8.2.8.zip` |
| **PS 8.1.1** | `7.2.5 – 8.1` | `4.3.1` | `midtranspay-v2.8.2-ps8.1.1.zip` |
| **PS 8.0.4** | `7.2.5 – 8.1` | `4.3.1` | `midtranspay-v2.8.2-ps8.0.4.zip` |
| **PS 1.7.8.8** | `7.1.3 – 7.4` | `3.1.47` | `midtranspay-v2.8.2-ps1.7.8.8.zip` |

---

## Panduan Singkat Instalasi & Upgrade Aman (Tanpa Reset API Key)

1. **Backup** folder `modules/midtranspay` sebelum memulai proses upgrade.
2. Matikan **Mode Debug** sementara di:
   **Parameter Lanjutan → Performa → Mode Debug = `Tidak`**  
   *(Mode Maintenance boleh tetap menyala selama proses upgrade).*
3. Masuk ke **Modul → Module Manager → Unggah modul**, lalu pilih file `.zip` build yang sesuai dengan versi PrestaShop kamu.
4. Jika muncul tombol **Tingkatkan** (*Upgrade*) di baris **Midtrans Pay**, klik sekali agar skrip migrasi hook dan cache otomatis dijalankan.
5. Bersihkan cache di **Parameter Lanjutan → Performa → Bersihkan cache** (atau hapus isi folder `var/cache/`).
6. Cek halaman **Konfigurasi** Midtrans Pay untuk memastikan **Client Key**, **Server Key**, dan **Merchant ID** tetap utuh, lalu lakukan uji transaksi di mode **Sandbox** hingga halaman **Order Confirmation**.
