---
# INSTALL & UPGRADE
---
![](https://github.com/rtaserver/luci-app-rakitiw/assets/142883865/1694190b-c025-4855-a77d-8212fab27564)

1. Upload File IPK Ke Folder Root (biar gampang)
2. Buka / Akses Terminal Openwrt
3. Stop Dan Hapus `luci-app-rakitiw` dahulu Jalankan di Terminal. Jika Fresh Install Bisa Skip Ini Lanjut No 4
```
$ /etc/init.d/rakitiw stop
$ opkg remove luci-app-rakitiw
```
4. Setelah Terhapus Jalankan Kembali Perintah ini di Terminal
```
$ opkg update
$ cd /root
$ opkg install luci-app-rakitiw*.ipk
```
5. Tunggu Hingga Proses Instalasi Selesai. *Pastika Ada Koneksi Internet*
6. Jika Gagal Install Atau Upgrade Coba Update Depends Secara Manual
```
$ opkg update
$ opkg install modemmanager
$ opkg install python3-pip
$ pip3 install requests
$ pip3 install huawei-lte-api
$ opkg install luci-app-rakitiw*.ipk --force-reinstall
```
7. Jika Proses Instalasi Berhasil Buka Modem Rakitan Di Tab Modem
8. Atau Bisa : http://192.168.1.1/rakitiw - Sesuaikan Dengan IP OpenWrt