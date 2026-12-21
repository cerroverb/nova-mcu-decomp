# nova-mcu-decomp

Matching decompilation of the controller MCU application firmware of the Retroid Pocket Nova (GigaDevice GD32E230, Cortex-M0), version V02.11.001.01 of 2026-01-05.

The firmware image is not included. See `VENDOR-FILES.md` for where to get it and its SHA-256.

- `src/` the decompiled C, the GD32E23x library and startup file, and per-group ledgers (`ledger.tsv`: address, size, function, file, compiler and flags) with `symbols.txt` for the names.
- `build/` full-image build with Arm Compiler 6.18 and microlib, and the comparison against the stock image. The port tools used to carry the Odin 3 decompile over to the Nova (`align.py`, `remap.py`, `remap_src.py`, `realdiff.py`, `fdiff.py`) are here too.
- `tools/` the per-function checker and disassembly helpers.
- `docs/` how to build and check (`BUILD.md`), and what the Nova firmware does differently from the AYN Odin 3 one (`firmware-overview.md`).

`build/link.sh` gives an image identical to the stock one, 18704 of 18704 bytes. All 166 functions match one by one.

The Nova runs the same vendor firmware as the AYN Odin 3, so the decompile started from the Odin 3 one.

GPL-3.0-or-later for my own code in `build/` and `tools/`. The GD32E23x library and startup file keep their BSD-3-Clause headers. The decompiled firmware code reproduces the vendor's program and is not licensed by me.

To build and check with your own files, set TOOLCHAIN to your Arm Compiler 6.18 folder (holding ac6/6.18/bin) and STOCK_FIRMWARE to your stock file. Without them the tools look under /opt.
