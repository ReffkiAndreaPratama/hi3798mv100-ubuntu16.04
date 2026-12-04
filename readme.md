# Hi3798MV100 Ubuntu 16.04 Rootfs - Huawei EC6108V9

Ubuntu 16.04 rootfs yang sudah di-build untuk STB Huawei EC6108V9 (chip Hi3798MV100).

---

## File yang Tersedia

| File | Keterangan |
|------|------------|
| `fastboot-burn.bin` | Bootloader u-boot |
| `bootargs.bin` | Konfigurasi parameter boot |
| `hi_kernel.bin` | Kernel Linux untuk Hi3798MV100 |
| `emmc_partitions-rootfs.xml` | Konfigurasi partisi eMMC |

---

## Informasi Login

| Item | Value |
|------|-------|
| Username | `root` |
| Password | `1234` |

---

## Langkah Setelah Flash

### 1. Expand Partisi Rootfs

Setelah login, jalankan perintah berikut untuk memperbesar partisi rootfs menjadi 4GB:

```bash
resize2fs /dev/mmcblk0p3
```

### 2. Konfigurasi Jaringan

Edit file interfaces:

```bash
vi /etc/network/interfaces
```

Contoh konfigurasi DHCP:

```
auto eth0
iface eth0 inet dhcp
```

Contoh konfigurasi IP Static:

```
auto eth0
iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
```

Restart jaringan:

```bash
/etc/init.d/networking restart
```

### 3. Set Timezone (Asia/Jakarta)

```bash
cp /usr/share/zoneinfo/Asia/Jakarta /etc/localtime
ln -sf /usr/share/zoneinfo/Asia/Jakarta /etc/localtime
```

Verifikasi:

```bash
date
```

---

## Cara Flash ke eMMC

### Kebutuhan:

1. **Kabel USB-TTL** - Untuk koneksi serial
2. **HiTool** - Software flash (Windows)
3. **STB EC6108V9** - Dengan chip Hi3798MV100

### Langkah Flash:

1. Buka HiTool di Windows
2. Setting koneksi serial (TTL)
3. Load file:
   - `fastboot-burn.bin` → partisi fastboot
   - `bootargs.bin` → partisi bootargs
   - `hi_kernel.bin` → partisi kernel
   - Rootfs → partisi rootfs
4. Gunakan `emmc_partitions-rootfs.xml` untuk konfigurasi partisi
5. Start burn dan tunggu hingga selesai

---

## Partisi eMMC

| Partisi | Ukuran | File |
|---------|--------|------|
| fastboot | 1MB | `fastboot-burn.bin` |
| bootargs | 1MB | `bootargs.bin` |
| kernel | 8MB | `hi_kernel.bin` |
| rootfs | 4GB+ | (rootfs image) |

---

## Yang Bisa Dilakukan Setelah Install

- **Server Ringan** - Web server, file server, dll
- **Home Automation** - Home Assistant, MQTT broker
- **Network Tool** - Pi-hole, DNS server
- **IoT Gateway** - Node-RED, ThingsBoard
- **Development** - Python, Node.js, Go

---

## Troubleshooting

### Tidak Bisa Login via SSH

Pastikan SSH service berjalan:

```bash
service ssh start
```

Atau install jika belum ada:

```bash
apt-get install openssh-server
```

### Partisi Tidak Terdeteksi Penuh

Jalankan resize:

```bash
resize2fs /dev/mmcblk0p3
```

### Jaringan Tidak Terdeteksi

Cek interface:

```bash
ifconfig -a
ip link show
```

---

## Spesifikasi yang Didukung

| Item | Keterangan |
|------|------------|
| Device | Huawei EC6108V9 |
| Chip | HiSilicon Hi3798MV100 |
| RAM | 2GB |
| Storage | 8GB eMMC |
| OS | Ubuntu 16.04 (ARM) |

---

## Peringatan

- Proses flash akan menghapus semua data di eMMC
- Pastikan backup firmware asli jika diperlukan
- Resiko brick ada jika proses gagal
- Gunakan kabel TTL dengan benar

---

## Referensi

- [GitHub - hi3798mv100](https://github.com/ReffkiAndreaPratama/hi3798mv100) - Source kernel & SDK
- [HiTool Tutorial](https://github.com/witallwang/hi3798mv100) - Panduan flash

---

## Lisensi

Silakan gunakan dengan resiko sendiri.
