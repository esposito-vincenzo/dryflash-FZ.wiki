# dryflash

**An emulator for Flipper Zero firmware that runs entirely in your browser.**
Try any Flipper Zero firmware before flashing it to your real device: dryflash executes the real,
unmodified release binaries on an instruction-level model of the STM32WB55, with no backend and no
hardware.

> **Status: pre-alpha (milestone M1).** The official firmware starts executing (reset → `SystemInit`
> → `main` → early HAL init) but peripherals are not modelled yet, so it does not boot further. See [docs/ROADMAP.md](Roadmap).

## What it is — and what it is not

dryflash is a **smoke test**, not a hardware certification. It catches boot failures, crashes,
faults, hangs and broken UI flows. It does **not** reproduce real RF, NFC/RFID physics, BLE,
power behaviour or exact timing. Passing in the emulator does not guarantee the firmware works
on hardware.

## Where to start

- [[Getting Started|Getting-Started]] — build and run the emulator core and the web app
- [[Architecture]] — how the emulator is built
- [[Roadmap]] — milestones and current status
- [[Bring-up Log|Bring-up-Log]] — what boots, measurements, known gaps, per milestone
- [[Decisions]] — architecture decision records
- [[Firmware Compatibility|Firmware-Compatibility]] — pinned firmware versions

The repository's `docs/` folder is the source of truth; this wiki is generated from it.
