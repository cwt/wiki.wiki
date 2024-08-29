```
    |\__/,|   (`\
  _.|o o  |_   ) )
-(((---(((--------
```

# Milk-V Jupiter

## U-Boot with 512 chars boot parameters & substituting strings
* Clone https://gitee.com/bianbu-linux/uboot-2022.10.git
* Use this config https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/u-boot-512-chars-substrings-config
* recheck with `make menuconfig`

## U-Boot Env with Extlinux Boot Menu (NVMe SSD)
**Note: You need the new u-boot above**
* Place this [env file](https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/env_k1-x.txt) as `/boot/env_k1-x.txt`
* Place this [extlinux.conf](https://raw.githubusercontent.com/cwt/wiki/main/Jupiter/extlinux.conf) as `/boot/extlinux/extlinux.conf`