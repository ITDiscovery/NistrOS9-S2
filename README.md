# NistrOS9-S2

This project implements a Motorola 6809 emulator running NitrOS-9 Level 2 on the ESP32-S2. It utilizes the S2's native USB-CDC for Serial TTY console output and emulates a CoCo 3 MMU (GIME) hardware with 1MB of banked RAM. Initially it will be TTY out, but I hope to incorporate 80 column composite and a USB keyboard. A side project will be to create at VT-ESP32 that can be used to as an inexpensive terminal.

## 1. Hardware Specifications (ESP32-S2FNR2)
The project is optimized for the Lolin S2 Mini and similar variants featuring embedded PSRAM.

| Component | Status | Detail |
| :--- | :--- | :--- |
| **CPU** | **6809 Core** | Fully operational; supports standard instruction set and IRQ heartbeat. |
| **SRAM** | **320KB Internal** | Used for ESP32 system tasks, stack, and 4KB Boot ROM buffer. |
| **PSRAM** | **2MB Embedded** | 1024KB allocated for 6809 system memory; remaining used for RAM-disks. |
| **USB** | **Native CDC** | USB-OTG handles Serial Console at $FF68-$FF69. |
| **Flash** | **4MB Internal** | Stores partitions, LittleFS, and NitrOS-9 disk images. |

## 2. Physical PSRAM Memory Map (2MB Total)
Following the "RAM-backed disk" strategy, the 2MB PSRAM is partitioned as follows:

| PSRAM Offset | Size | Purpose |
| :--- | :--- | :--- |
| **0x000000 – 0x0FFFFF** | **1024KB** | **6809 System RAM**: Banked via GIME MMU. |
| **0x100000 – 0x159FFF** | **360KB** | **Virtual Drive 0**: System/Boot Disk Image. |
| **0x15A000 – 0x1B3FFF** | **360KB** | **Virtual Drive 1**: User/Storage Disk Image. |
| **0x1B4000 – 0x1FFFFF** | **~300KB** | **System Overhead**: ESP32 USB CDC, stack, and heap. |



## 3. 6809 Logical Address Space (64KB Window)
The CPU sees a 64KB window. The lower 56KB is dynamically banked via the MMU registers at `$FFA0-$FFA6`.

| 6809 Address | Slot | MMU Register | Default Bank (Boot) |
| :--- | :--- | :--- | :--- |
| **$0000–$1FFF** | Slot 0 | `$FFA0` | Bank 0 (Kernel Entry) |
| **$2000–$3FFF** | Slot 1 | `$FFA1` | Bank 1 |
| **$4000–$5FFF** | Slot 2 | `$FFA2` | Bank 2 |
| **$6000–$7FFF** | Slot 3 | `$FFA3` | Bank 3 |
| **$8000–$9FFF** | Slot 4 | `$FFA4` | Bank 4 |
| **$A000–$BFFF** | Slot 5 | `$FFA5` | Bank 5 |
| **$C000–$DFFF** | Slot 6 | `$FFA6` | Bank 6 |
| **$E000–$EFFF** | Slot 7a | `$FFA7` | Bank 7 (Lower 4KB of Bank) |
| **$F000–$FEFF** | **ROM** | **Internal** | **NitrOSBoot.h** (4KB Bootloader) |
| **$FF00–$FFFF** | **I/O** | **Internal** | Hardware Registers (ACIA, FDC, MMU) |



## 4. Emulated Hardware Registers (I/O)
The following hardware registers are intercepted by `NitrOSHal`:

* **$FF40 – $FF4B**: WD1773 Floppy Disk Controller (Supports 360KB RAM-disks).
* **$FF68 – $FF69**: ACIA 6850 (Console Serial TTY).
* **$FFA0 – $FFA7**: GIME MMU Bank Registers (1MB Banking Support).
* **$FFFE – $FFFF**: Reset Vector (Points to Stage 1 Loader at `$F000`).

## 5. Toolchain
- **Assembler**: `asm6809` for compiling `boot.asm`.
- **Conversion**: `bin2c.py` generates `NitrOSBoot.h` from binary.
- **IDE**: Arduino IDE with ESP32 Core 3.x, PSRAM enabled, and USB CDC on Boot.
