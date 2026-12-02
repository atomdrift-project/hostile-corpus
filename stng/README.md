# stng samples

Malware read by stng's tests. Each file is gzip-compressed (`NAME.gz`); the
tests inflate it in memory. Decompressed, these samples run: never run one.

stng's tests name a sample by its path in this directory (`elf/poolrat`) and
read it from `$HOSTILE_CORPUS/stng/`; see stng's `testdata/README.md`. Samples
are grouped by file format. SHA-256 is of the uncompressed sample; *not
recorded* marks a sample whose origin still has to be written down.

## elf/

Linux ELF malware: RATs, stealers, an ARM botnet installer, a crypter stub delivering a Mirai-family bot, and a `kworker` process-spoofing sample.

| File | SHA-256 | Origin |
|---|---|---|
| `elf/brickstorm_linux_amd64` | `320a0b5d4900697e125cebb5ff03dee7368f8f087db1c1570b0b62f5a986d759` | *not recorded* |
| `elf/kimwolf_installer` | `79569c91433c6e263cf48c8129023e5b5678fee5bdbdcb9a8075a412affabbe2` | *not recorded* |
| `elf/kworker_obfuscated_1` | `caa69b10b0bfca561dec90cbd1132b6dcb2c8a44d76a272a0b70b5c64776ff6c` | [kworker_obfuscated_1.md](elf/kworker_obfuscated_1.md) |
| `elf/overlay_crypter_loader_xor` | `a3c64998a58595b7a6c2d16db68a767a87c9f3c3eb89784870ce51667a09d15b` | [overlay_crypter_loader_xor.md](elf/overlay_crypter_loader_xor.md) |
| `elf/poolrat` | `85045d9898d28c9cdc4ed0ca5d76eceb457d741c5ca84bb753dde1bea980b516` | *not recorded* |
| `elf/sample-stealer` | `bc345e168282f5c63eacd284bf1419f9c9897bce2445672a75232d092692856d` | *not recorded* |
| `elf/themeforestrat` | `ff32bc1c756d560d8a9815db458f438d63b1dcb7e9930ef5b8639a55fa7762c9` | *not recorded* |
| `elf/vget_sample` | `0da5a7d302ca5bc15341f9350a130ce46e18b7f06ca0ecf4a1c37b4029667dbb` | *not recorded* |

## fragments/

Pieces cut out of a sample rather than whole files: the XOR-encrypted data region of `macho/brew_agent`.

| File | SHA-256 | Origin |
|---|---|---|
| `fragments/brew_agent_xor_region.bin` | `a0f509a4d46040107a8a2355d3f7734d3f71efdea50d8e9384f996d09333aa69` | [brew_agent_xor_region.md](fragments/brew_agent_xor_region.md) |

## macho/

macOS Mach-O malware, thin and universal.

| File | SHA-256 | Origin |
|---|---|---|
| `macho/DynamicHub` | `bf7b6aba8f04f7b84949a343e2d333f5e9ee80552133ada688ce6eb06a514117` | *not recorded* |
| `macho/arm64_lcg_xor_universal.macho` | `a4c3c55d1ca3e406fa8db67d6b8ec395ebb2d8ba76f835bae987733d71ee8fb1` | [arm64_lcg_xor_universal.md](macho/arm64_lcg_xor_universal.md) |
| `macho/brew_agent` | `545dd5cba264bf242bc837330ca34247e202f7ac25f03eec63bf5842357519f1` | *not recorded* |
| `macho/charge0x_installer_universal.macho` | `8202c3887b75b107f76385fe36e7949860b7931cebd2c65899649556c37e30bc` | *not recorded* |
| `macho/fmix_xor_stealer_universal.macho` | `bfc96a7fa7aaf817b083b72d71f58c3b962d3192ae6f79b6abda9911d73b1ea9` | [fmix_xor_stealer_universal.md](macho/fmix_xor_stealer_universal.md) |
| `macho/go_reflection_tags_minirat.macho` | `0b028b781950641818800fee2b4bf68e4ef2bcee53fe71a21755275ba108783d` | [go_reflection_tags_minirat.md](macho/go_reflection_tags_minirat.md) |
| `macho/go_reflection_tags_minirat_arm64.macho` | `0a8ab3d16b12d3a453ee5a3208fe04744ad54514ef8ea27bb8fe32679efad270` | [go_reflection_tags_minirat_arm64.md](macho/go_reflection_tags_minirat_arm64.md) |
| `macho/libffmpeg_3cx_x64_xor` | `87c5d0c93b80acf61d24e7aaf0faae231ab507ca45483ad3d441b5d1acebc43c` | *not recorded* |
| `macho/rust_heap_xor_installer_universal.macho` | `78371a85a51dee581823243272525e119ce88255e2ad75bc5980870681999970` | [rust_heap_xor_installer_universal.md](macho/rust_heap_xor_installer_universal.md) |
| `macho/swift_keystream_hijacker_universal.macho` | `34ffc008c48aefd1180a04b54596998a846edb9263965b4d95fb60bcf63948e2` | [swift_keystream_hijacker_universal.md](macho/swift_keystream_hijacker_universal.md) |
| `macho/wallet_report_objc` | `19a2398bb4ff5cd4d7ab1a822fedf2ac379d09b0abce5606b80e5c736a9887ff` | *not recorded* |
| `macho/xor_fat_dropper.macho` | `30c99015f9c432604d8a8206ce8dcb4fba7866b062e5bd1a8f0adb88fba8807c` | [xor_fat_dropper.md](macho/xor_fat_dropper.md) |

## nsis/

Payloads extracted from malicious NSIS installers.

| File | SHA-256 | Origin |
|---|---|---|
| `nsis/4d49_Constraining.Opm` | `ffd358064cf00d483d606dc81088c59bb06b6a86a0de5b6076272977903711ec` | *not recorded* |
| `nsis/57527_Hokerer118.hex` | `4cdc88e916fd12037f14c7d4a0d8d35cbd3cb86eb1d3e5a92f15b1ea04f5a1a1` | *not recorded* |

## pe/

Windows PE malware: loaders, a downloader DLL, ransomware, a proxy tool and a RAT.

| File | SHA-256 | Origin |
|---|---|---|
| `pe/goodboy-stage-01.exe` | `c2b32f6d7e706e143055a38ce5caee0bddc9524b28e560100dc0ed4369aa27f4` | *not recorded* |
| `pe/protopterus_2024.exe` | `863281e75bea6b4651193a796f49d959cea1ab3ac9fe9316afc2045aa74572a6` | [protopterus.md](pe/protopterus.md) |
| `pe/protopterus_2026.exe` | `3e99878c5b0db1c031a5bafe97986c274e34f207701da934d1a6889d6de6c3ca` | [protopterus.md](pe/protopterus.md) |
| `pe/sorry_ransomware.exe` | `42a1aded85892a80c83f741a7ac00e7e75015166c3be0bae29d93d3a4714711d` | *not recorded* |
| `pe/threadracer.exe` | `1533ea9aeeb2790b2fcf0629d9e9f9ad531000f2072c8e4e2077d461de15a3eb` | *not recorded* |
| `pe/wizardnet_downloader.dll` | `7f947fc58357179a575e4f2521422dbd7b9eed6e1def1ff640c5002a413cc151` | *not recorded* |
| `pe/zyravpn_tun2socks.exe` | `90547fe071fe471b02da83dd150b5db7ce02454797e7f288d489b1ff0c4dd67c` | *not recorded* |

## script/

Obfuscated malicious scripts: batch droppers, a UTF-16 PowerShell launcher, npm stealers and a VBScript-encoded ASP webshell.

| File | SHA-256 | Origin |
|---|---|---|
| `script/batch-cp708-powershell-dropper-db9.bat` | `db9c0fd3a144ea0a24d8d65841ae94f7336ed420428dd455ed4b27ac081949c5` | *not recorded* |
| `script/batch-cp708-powershell-dropper-e289.bat` | `e289984a016e8c115d118ec46bb7b29fcc68242a73ff034e17374b0f6f8adbcb` | *not recorded* |
| `script/batch-remap-sample.unknown` | `7aa213b2d52af66af4deb6787385da1ff023d6ba2e39bfe0824eaf3436806797` | *not recorded* |
| `script/jso-permutation.js` | `c6a9028513792f288fec1d7c217c55d9541d96d436cb119ef0553c3fd49d6c41` | *not recorded* |
| `script/npm-charcode-rot-packer.js` | `14a481492dbdcc653d4bdc714ddfcc4858427f094fe559a9ca73b241c8c25d1a` | [npm-charcode-rot-packer.md](script/npm-charcode-rot-packer.md) |
| `script/vbscript-encoded-malformed-asp.asp` | `b8245c841a661992e8e68462b66c3f27115c892fbe929de0b73ccc2c83e63456` | *not recorded* |
