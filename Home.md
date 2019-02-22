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

* [Inject U-Boot version into environment](https://github.com/hpaluch-pil/karo-tx-uboot/compare/d96061e4ef99c32cffc2ea15a40ae932bc53ea35...262e563f2fabd3a0ed2a8222c848b2ab43f6c4ec) - this is handy when `u-boot`
  NAND partition uses different ECC type (only ECC-RS supported by Marvell bootROM/2KB pages) than other partitions
* [New 'nand read.noecc' command and basic ECC stats](https://github.com/hpaluch-pil/karo-tx-uboot/compare/77a6ad4130faa62f411988c966dda78427187472...d96061e4ef99c32cffc2ea15a40ae932bc53ea35) - good to know
  how many ECC errors there are and also easy extraction of uncorrected
  data (`raw` command is useless for byte-by-byte comparison with original file because it combines
  data + oob together in single file)