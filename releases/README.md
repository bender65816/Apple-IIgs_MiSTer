# Prebuilt MiSTer Binaries (`bender65816/Apple-IIgs_MiSTer`)

Ready-to-run Cyclone V FPGA core bitstream combining all upstream pull requests (`Apple-IIgs_MiSTer` #20–#30, #32–#34) plus our newest Apple/Passport MIDI + `mt32-pi`, Configurable Fast RAM (`256 KB`–`8 MB`), Uthernet II Slots `1–5` & TCP/UDP, Super Serial `$C800` `Ctrl-A` ROM, 24-bit Composite DHGR / SHR 640 dither / 910-px PAL 50 Hz, GEOS/Wolf3D ADB, and 40-track WOZ enhancements.

Timing-closed in Quartus Prime 17.0.2 (**`35,390 / 41,910` ALMs [84%]**, **`451 / 553` M10K RAM blocks [82%]**, `77 / 112` DSP blocks, `0` TimeQuest warnings, `+0.126 ns` `pll_hdmi` / `+0.694 ns` `clk_sys` setup slack, `+0.248 ns` hold slack). Works with stock `Main_MiSTer`, and pairs with [`bender65816/Main_MiSTer` `releases/MiSTer-bender-beta_20261216`](https://github.com/bender65816/Main_MiSTer/tree/builds/releases) for non-WOZ Drive 2 (`S5`/`S6`) floppy conversion and Uthernet II Slots `1–5` + W5100 TCP/UDP offload.

## Installation on MiSTer SD Card

1. **Core bitstream**: Copy `Apple-IIgs-bender-beta_20261216.rbf` to `/media/fat/_Computer/` (or `/media/fat/_Test/`). It shares `/media/fat/games/Apple-IIgs/` (ROMs, NVRAM, and saved settings).
2. **System ROMs**: Place your ROM 03 (`256 KB`) image at `/media/fat/games/Apple-IIgs/boot.rom` and optional ROM 01 (`128 KB`) image at `/media/fat/games/Apple-IIgs/boot1.rom` (selectable live under `System -> ROM Version`).
3. **PRAM / NVRAM** *(optional)*: Copy `Apple-IIgs.RAM` to `/media/fat/games/Apple-IIgs/Apple-IIgs.RAM` if starting fresh without an existing NVRAM file.

## Included Improvements

- **Apple MIDI, Passport 6840/6850 MIDI Card & `mt32-pi` Stereo Audio (`Sound & MIDI -> MIDI Interface`)**: Supports **Apple MIDI** (31,250 bps external 1 MHz `TRxC` on IIgs Modem Slot 2 or Printer Slot 1 with concurrent 1 kHz BRG timer and 64-byte SCC RX FIFOs) and the **Passport / Yamaha Apple II MIDI Card** (Motorola MC6840 3-ch PTM + MC6850 ACIA + 32-byte SysEx FIFO in Slot 2 or Slot 4), mixed directly with MiSTer **mt32-pi** over stereo I2S and/or routed to MiSTer `UART Mode: MIDI`.
- **Applied Engineering Phasor (12-Voice) / Mockingboard / Echo+ & SSI-263 Speech Card (`#34`)**: Cycle-accurate dual Rockwell R6522 VIAs, four GI AY-3-8913 PSGs (`1.023` / `2.045 MHz` clock doubling), and Silicon Systems SSI-263P/AP 5-formant speech synthesizer selectable under `Sound & MIDI -> Sound Card` (`Off`, `Phasor (12-Voice)`, `Mockingboard`, `Echo+`; `Slot 4` or `Slot 5`; `100%`–`25%` volume).
- **4-Drive WOZ Floppy Subsystem, 40-Track 5.25", Digital PLL, In-Core Formatting & IEEE `CRC-32` (`#22, #23, #33`)**: Supports **4 simultaneous floppy drives** (`2x 3.5"` on Slot 5 + `2x 5.25"` on Slot 6, 40-track geometry + 0-SD-read quarter-track `TMAP` cache), edge-synced `Kp=1/2` 5.25" digital PLL, WOZ 2.1 `0xFF` continuation + multi-`0xFF` weak-bit AGC, dynamic formatting of blank/unmapped (`TMAP=$FF`) WOZ1 & WOZ2 disks, streaming hardware IEEE `CRC-32`, and `OSD_STATUS` pre-swap dirty-track flushing.
- **4-Unit Extended SmartPort Hard Disk Controller (`#24`)**: **4 hard disk units** (`S0`, `S1`, and `System -> Hard Disk 3 / Hard Disk 4`) with Standard + Extended SmartPort (`$C70D`), **32-bit LBA** (`>32 MB`), and 24-bit cross-bank DMA.
- **Configurable Fast RAM (`256 KB`–`8 MB`), 65C816 Warm `/RES`, FPI 50-Tick Refresh & MMU (`#27`)**: Live `System -> Fast RAM` (`8 MB`, `4 MB`, `1.25 MB`, `1 MB (ROM3)`, `256 KB (ROM1)`), 1.5 s `Force Self Test` auto-release, `Ctrl+OA+Reset` warm-boot accuracy, 65C816 warm `/RES` register preservation & 3-cycle `WAI`, 50-tick FPI hidden DRAM refresh, NTSC `$41` / PAL unstretched `PH0`, and unified `CYAREG[4]` all-bank I/O & shadowing.
- **VGC, 24-Bit Composite DHGR, SHR 640 Dither Blending & 910-px PAL 50 Hz (`#30`)**: HBL SCB/palette prefetch (3200-color beam-racing & 40/80-col floating bus), `HIRES40` 70 ns half-pixel shift, 24-bit Composite NTSC DHGR & SHR 640 horizontal dither blending, true 910-px / 312-line PAL 50 Hz symmetric framing, 8-language `LANGSEL` charsets, and `Video -> Monitor` modes.
- **ES5503 DOC, Atomic 1-Deep Queued SoundGLU & Per-Round S&H TDM Mixer (`#25`)**: Hardware-accurate ES5503 modes/OIR/`$E3-$FF` guard, 1-deep queued atomic SoundGLU, per-round sample-and-hold accumulation, AC-coupled `$C030` speaker, and `System -> Audio Output`.
- **M50740/M50741 ADB / KeyGLU (GEOS & Wolf3D SRQ), 343-0042-B PRTC, Mega II `INTFLAG` & 2-Player Gameport (`#26, #32`)**: Full M5074x `$C026` command/RAM/ROM protocol, GEOS mouse SRQ & Wolf3D/FTA keyboard autopoll isolation, atomic `$C024` X/Y pair, L/R modifiers + Menu key, PRTC warm-reset persistence, authentic `$C046`/`$C047` `INTFLAG` + `VBL/16` QSEC, and 2-player gameport.
- **Z8530 SCC, USRobotics Courier HST Virtual Telnet Modem, Slot 2 Super Serial (`$C800` `Ctrl-A` ROM) & Uthernet II Slots 1–5 (`#21, #28, #29`)**: In-FPGA USRobotics Courier HST Telnet modem (`MidiLink`), Slot 2 Super Serial Card with full 2 KB `$C800-$CFFE` `Ctrl-A` expansion ROM & 57.6K Turbo, and Uthernet II selectable across **Slots 1–5**.

## Checksums

| File | Size | MD5 | SHA-256 |
| --- | --- | --- | --- |
| `Apple-IIgs-bender-beta_20261216.rbf` | 4,250,508 B | `8a241d203085c5bc41e986d225167cc1` | `70ce6418d17be2211d3eb0f31e4b2839a3795137655d7eb01ae288c8249675f5` |
| `Apple-IIgs.RAM` | 1,024 B | `0f343b0931126a20f133d67c2b018a3b` | `5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef` |
