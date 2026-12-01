# Panasonic Lumix DMC-FH22 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (8,450 functions / 350,239 lines of C)** for the **Panasonic Lumix DMC-FH22** (v1.20, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `c305bdd4a776a257dcb8fb979c8188d7`.
  - SHA-256: `562227d0dc4cd308dcbf1fbe8578639ba4b0e3a795124959a63dc1143d6ec1ee`.
- **Full C Decompilation Included (`decompiled/fh22_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x57b80000`** (`mn10300:LE:32:default`).
  - **8,450 functions** decompiled (**99.96% clean**, **350,239 lines of C**, ~8.44 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fh22_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x57b80000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FH22_V12.bin` | Official v1.20 firmware image |
| `FH22_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fh22_program.elf auto
```
