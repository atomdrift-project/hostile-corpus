# cleave samples

Malware read by cleave's tests, grouped by file format. Every file is
XOR-encoded with the key `0x42` and carries a `_xor_0x42_encoded` suffix, so no
file here is a working sample until decoded; the tests decode them in memory.
Never run a decoded sample. To encode or decode one by hand (XOR is its own
inverse):

```sh
python3 -c 'import sys; d=open(sys.argv[1],"rb").read(); open(sys.argv[2],"wb").write(bytes(b^0x42 for b in d))' IN OUT
```

A test names a sample by its path here without the suffix
(`macho/gapi-update.macho`); see cleave's `testdata/README.md`. cleave's
`sample_encoding_test` fails if a file here is neither encoded nor a `.md` note.

SHA-256 is of the decoded sample.

| Sample | SHA-256 | What it is | Tests |
|---|---|---|---|
| `cab/corrupt-inner-mszip.cab` | `86fb86b96de68b5a9d34004f8f402d3e7b943d6b7b133ad78881f67dc00997ab` | Phishing CAB whose `PO_UB7635_Specifications_Details.cmd` member fails its MSZIP checksum | `cab_partial_member_tests.rs` |
| `chm/payment instruction.987976.pdf.chm` | `cf1ffcc75797d37517450cbd5ecb9550ebff74a12a48ba2d0e15983a789215fb` | SoftpeakLive Compiled HTML Help dropper | `chm_integration_test.rs` |
| `dos-boot/shimmer.d` | `f07c78bef2de3da5e3113a6c1e8ed97a1bb6430c7d7dfd53185597496f503d99` | FAT boot-sector virus | `dos_boot_sector_test.rs` |
| `dos-com/anton-97` | `d5cb77880c6cc5d9c05df276ee35d4b273ad85a6f5702126544316066998ebb1` | DOS COM overwriter virus | `dos_com_overwriter_test.rs` |
| `macho/gapi-update.macho` | `d29ae5317de4d11481e1fde1961dd85b56c364cb8467f9771ec97bfdb792e486` | Universal Mach-O; see [gapi-update.md](macho/gapi-update.md) | `pipeline/binary.rs`, `analyzers/macho/tests.rs`, `yara_engine/tests.rs` |
| `macho/xor_fat_dropper.macho` | `30c99015f9c432604d8a8206ce8dcb4fba7866b062e5bd1a8f0adb88fba8807c` | Mach-O dropper carrying a XOR-encrypted Mach-O; see [xor_fat_dropper.md](macho/xor_fat_dropper.md) | `encoded_payload_xor_test.rs`, `xor_macho_payload.rs` |
| `script/utf16le_wsh_dropper.js` | `0cc28b365684e98f32130ee0cdae1ba6b8f3b8dea974b810758668aebb07c945` | UTF-16LE Windows Script Host dropper | `utf16_support_test.rs`, `utf16_trait_regression_test.rs` |
