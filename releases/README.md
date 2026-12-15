# Prebuilt MiSTer Binaries (`bender65816/Apple-IIgs_MiSTer`)

Ready-to-run Cyclone V FPGA core bitstream combining all open upstream pull requests (`Apple-IIgs_MiSTer` #20–#30), timing-closed in Quartus Prime 17.0.2 (`34,980 / 41,910` ALMs, `432 / 553` M10K RAM blocks, `+0.274 ns` worst-case setup slack, `+0.247 ns` worst-case hold slack). Works with stock `Main_MiSTer` — no custom ARM binary required.

## Installation on MiSTer SD Card

1. **Core bitstream**: Copy `Apple-IIgs-bender-beta_20261214.rbf` to `/media/fat/_Computer/` (or `/media/fat/_Test/`). It appears in the MiSTer menu as **`Apple-IIgs-bender-beta`** alongside any existing `Apple-IIgs` core and shares `/media/fat/games/Apple-IIgs/` (ROMs, NVRAM, and saved settings).
2. **System ROMs**: Place your ROM 03 (`256 KB`) image at `/media/fat/games/Apple-IIgs/boot.rom` and optional ROM 01 (`128 KB`) image at `/media/fat/games/Apple-IIgs/boot1.rom` (selectable live under `System -> ROM Version`).
3. **PRAM / NVRAM** *(optional)*: Copy `Apple-IIgs.RAM` to `/media/fat/games/Apple-IIgs/Apple-IIgs.RAM` if starting fresh without an existing NVRAM file.

## Included Improvements

- **4-Drive WOZ Floppy Subsystem & 169-M10K BRAM Reclamation (`Apple-IIgs_MiSTer` #22, #23)**: Reclaims 169 M10K blocks via a 0-BRAM TransWarp GS `$BE`/`$BF` diagnostic window model and 16 KB WOZ buffers with `2x8 KB` tagged `FLUX` ping-pong streaming; expands floppy support to **4 simultaneous WOZ drives** (`2x 3.5"` on Slot 5 + `2x 5.25"` on Slot 6); and fixes WOZ1 256-byte unaligned track writeback, `img_readonly` latching, `FLUX` write protection, and 3.5" software-eject dirty flushes.
- **4-Unit Extended SmartPort Hard Disk Controller (`Apple-IIgs_MiSTer` #24)**: Upgrades Slot 7 to support **4 hard disk units** (`S0`, `S1`, and `System -> Hard Disk 3 / Hard Disk 4`) with Standard + Extended SmartPort (`$C70D`), **32-bit LBA** (`>32 MB` volumes), and 24-bit cross-bank DMA.
- **ES5503 DOC, Atomic SoundGLU & Per-Round S&H TDM Mixer (`Apple-IIgs_MiSTer` #25)**: Fixes One-Shot/Swap/asymmetric-Swap/Sync/AM oscillator modes, post-reset `scan_off`, DRAM refresh-slot output blanking, OIR (`$E0`) queue ordering & same-slot read protection, and the IIgs analog volume DAC soft-knee curve; makes SoundGLU auto-increment atomic across 16-bit `STA $C03D` writes; eliminates the up to 21 dB `$E1` oscillator-count loudness swing via per-round sample-and-hold accumulation; adds an AC high-pass filter on `$C030` speaker toggles; and adds `System -> Audio Output` (`Auto (Stereo/Mono)`, `Stereo Card`, `Mono (Stock IIgs)`).
- **ADB Keypad, Mouse Accumulation, ROM 01 Checksum & 2-Player Gameport (`Apple-IIgs_MiSTer` #26)**: Adds all 18 numeric keypad keys and `$C025[4]`, ROM 01 (`$AAEA`) / ROM 03 (`$6330`) ADB checksums, signed PS/2 mouse delta accumulation, `adb.irq` wiring, warm-reset modifier preservation, non-retriggerable NE558 `$C070` timers, and full two-player joystick/paddle + active-low `SW3` (`$C060`) support.
- **65C816 Bus/Cycle Fixes, FPI 50-Tick Hidden Refresh & MMU/ZipGS/TWGS (`Apple-IIgs_MiSTer` #27)**: Fixes Emulation-mode `(dp)`/`(dp),Y` page-zero wrapping, Reset `WE`, `RTI`/8-bit RMW/branch bus cycles, and hardware `ABORT_N`; implements the free-running 50-tick FPI DRAM refresh scheduler (hiding refresh on ROM/internal/slow cycles) and 65th-`PH0`-only scanline stretch; completes `SLOTC3ROM`/`CYAREG[4]`/`!shadow[6]`/`valid`/`phi2` bus qualification; and refines ZipGS holdoff/unlock behavior and `Ctrl-OA-Esc` TransWarp GS CDA installation.
- **Z8530 SCC, USRobotics Courier HST Virtual Telnet Modem & Slot 2 Super Serial Card (`Apple-IIgs_MiSTer` #21, #28, #29)**: Fixes SCC live CTS/DCD interrupts, 26LS30 `HSKo` polarity, `RTxC` 57.6K/115.2K baud generation, `RR2` modified vectors, and 5–8 bit parity; adds an in-FPGA USRobotics Courier HST Dual Standard virtual Telnet modem (`Serial & Modem` OSD, pairing automatically with stock MiSTer `MidiLink` on `/dev/ttyS1`); and adds an optional Slot 2 Apple Super Serial Card (6551 ACIA + Pascal 1.1 ROM with 57.6K Turbo mode and independent `RTS` + `DTR`).
- **VGC & Mega II Video Accuracy (`Apple-IIgs_MiSTer` #30)**: Implements HBL SCB + 32-byte palette prefetch (supporting 3200-color beam-racing, `SCB[4:0]` fill-mode seeding, `$9DC8` overrun guard, and 40/80-column Mega II floating-bus presentation), `HIRES40` 70 ns bit-7 half-pixel shift + VGC RGB palette, `LORES80` Aux nibble rotation, live mid-scanline `$C034` border updates, all 8 `$C02B` (`LANGSEL`) international character sets (0 extra BRAMs), `Video -> Monitor` (`Color RGB`, `Composite ($C021)`, `Mono White`, `Mono Green`, `Mono Amber`), `NEWVIDEO[6]` Mega II Aux DRAM linearization, and `video_geom` split-screen SHR auto-promotion.

## Checksums

| File | Size | MD5 | SHA-256 |
| --- | --- | --- | --- |
| `Apple-IIgs-bender-beta_20261214.rbf` | 4,187,388 B | `4f6f855ba994a948c83beccd63a89d7f` | `0543f6b6d5e65fd44f98e213084224be805fb0b7210a621b866c7b754c2f97b1` |
| `Apple-IIgs.RAM` | 1,024 B | `0f343b0931126a20f133d67c2b018a3b` | `5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef` |
