# Panasonic Lumix DMC-FH22 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FH22_V12.bin` (v1.20, 7652864 bytes)
- **MD5**: `c305bdd4a776a257dcb8fb979c8188d7` (verified)
- **SHA-256**: `562227d0dc4cd308dcbf1fbe8578639ba4b0e3a795124959a63dc1143d6ec1ee`
- **SDRAM VMA**: `0x57b80000`
- **Ghidra 12.2 C**: **8,450 functions** (99.96% clean, 350,239 lines, 8.44 MB)

## Partitions (13)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2f0000` (3008 KB) | `0x00010000` |
| `02` | `storage` | `0x2f4600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x2f4600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x2f6600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x2f8600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x2fb600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x300600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x310600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x338600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x578600` | `0x168000` (1440 KB) | `0x00888000` |
| `11` | `ninsho_fc2` | `0x6e0600` | `0x1c000` (112 KB) | `0x01120000` |
| `12` | `frame_pack` | `0x6fc600` | `0x50000` (320 KB) | `0x0113c000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FH22 v1.20 ===
Partitions: 13
Program VMA (detected): 0x57b80000
Free Code Cave (0xFF) : 0x2dded8..0x2effff (72.3 KB)
  DMC-          -> 0xff10:"DMC-FH22", 0x24f5ac:"DMC-GF1"
  .upd          -> 0x289f09:"A:\\FH22e.upd", 0x289f15:"A:\\FH22.upd"
  .AHX          -> 0x289f1f:"\\FH22.AHX", 0x289f2a:"\\FH22E.AHX"
  FIRMWARE.BIN  -> 0x25f9f1:"B:\\FIRMWARE.BIN", 0x25fa01:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x25f9d3:"WB:\\ROMDATA.BIN", 0x25f9e2:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x233eef:"WB:\\SETUP.ADJ", 0x233efd:"A:\\SETUP.ADJ"
  .RW2          -> 0x261f16:".RW2", 0x28a02c:".RW2"
  .RAW          -> 0x261f1c:".RAW", 0x28a026:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf1d9a
```
