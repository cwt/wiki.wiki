```
    |\__/,|   (`\
  _.|o o  |_   ) )
-(((---(((--------
```

# Milk-V Jupiter

## U-Boot with 512 Chars Boot Parameters & Substituting Strings
* Clone https://gitee.com/bianbu-linux/uboot-2022.10.git
* Use this config: https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/u-boot-512-chars-substrings-config
* Recheck with `make menuconfig`

## U-Boot Env with Extlinux Boot Menu (NVMe SSD)
**Note: You need the new U-Boot version mentioned above**
* Place this [env file](https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/env_k1-x.txt) as `/boot/env_k1-x.txt`
  * Generate new MAC addresses via https://dnschecker.org/mac-address-generator.php
* Place this [extlinux.conf](https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/extlinux.conf) as `/boot/extlinux/extlinux.conf`

## Firmware
**Note: You need to copy _at least_ these files from Bianbu Linux to other distros to boot on Jupiter**
```
/usr/lib/firmware/esos.elf
/usr/lib/firmware/rgx.fw.36.29.52.182
/usr/lib/firmware/rgx.sh.36.29.52.182
```
And these files for video codecs
```
/usr/lib/firmware/linlon-v52_v76-80-2/*
```

## WiFi
* Create a new file as `/etc/modules-load.d/jupiter-wifi.conf` with the following line:
  ```
  8852bs
  ```
* If you want to [disable all `RTW: ...` log that appeared in `dmesg`](https://community.milkv.io/t/how-to-mute-this-wifi-log-in-dmesg/2729?u=cwt), create a new file as `/etc/modprobe.d/rtl_8852bs.conf` with the following lines:
  ```
  options 8852bs rtw_drv_log_level=0
  options 8852bs rtw_phl_log_level=0
  ```
## ArchLinux
* Disable pacman's sandbox
  ```
  $ sudo sed -i -e "s/^#DisableSandbox/DisableSandbox/" /etc/pacman.conf
  ```
