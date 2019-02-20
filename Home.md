Here are misc patches to Karo version of U-Boot for TK71 boards.

Important: NO WARRANTY! See https://raw.githubusercontent.com/hpaluch-pil/karo-tx-uboot/master/Licenses/gpl-2.0.txt

Here is list of custom branches patches:

| Branch | Compare | Description |
| ------ | ------- | ----------- |
| [boot-rom-registers](https://github.com/hpaluch-pil/karo-tx-uboot/tree/boot-rom-registers) | [ cmp to `karo-tk71-2012.04` ](https://github.com/hpaluch-pil/karo-tx-uboot/compare/karo-tk71-2012.04...hpaluch-pil:boot-rom-registers) | Dump Boot ROM Routine and Error Code Register 0x100D0 on startup |
| [pil-tk71-2012.04-ecc-soft](https://github.com/hpaluch-pil/karo-tx-uboot/tree/pil-tk71-2012.04-ecc-soft) | [ cmp to `karo-tk71-2012.04` ](https://github.com/hpaluch-pil/karo-tx-uboot/compare/karo-tk71-2012.04...hpaluch-pil:pil-tk71-2012.04-ecc-soft) | U-Boot 2012.04 branch which uses legacy ECC_SOFT (as it used to be) |
| [pil-tk71-2012.04-ecc-soft-bch](https://github.com/hpaluch-pil/karo-tx-uboot/tree/pil-tk71-2012.04-ecc-soft-bch) | [ cmp to `karo-tk71-2012.04` ](https://github.com/hpaluch-pil/karo-tx-uboot/compare/karo-tk71-2012.04...hpaluch-pil:pil-tk71-2012.04-ecc-soft-bch) | latest Karo U-Boot 2012.04 which now ECC_SOFT_BCH (requires reformatting all FLASH data!!!!) |
| [pil-tk71-2012.04-ecc-soft-rs-wronly](https://github.com/hpaluch-pil/karo-tx-uboot/tree/pil-tk71-2012.04-ecc-soft-rs-wronly) | [ cmp to `karo-tk71-2012.04` ](https://github.com/hpaluch-pil/karo-tx-uboot/compare/karo-tk71-2012.04...hpaluch-pil:pil-tk71-2012.04-ecc-soft-rs-wronly) | limited ECC-RS write-only version to flash just another U-Boot into NAND - as required by bootROM |

# Noteworthy commits:

* [Inject U_BOOT_VERSION to environment](https://github.com/karo-electronics/karo-tx-uboot/compare/d96061e4ef99c32cffc2ea15a40ae932bc53ea35...324225384bd06c904d67256ddc5f4b369b0fa8ca)
