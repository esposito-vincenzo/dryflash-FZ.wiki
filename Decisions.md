> Generated from [`docs/adr/`](https://github.com/vincenzo-esposit0/dryflash-FZ/blob/main/docs/adr/) — edit that file, not this page.

# Architecture decision records

Non-obvious decisions are recorded as ADRs (working rule 5).

| Decision | ADR | Status |
|---|---|---|
| [CPU engine: custom Rust ARMv7E-M interpreter](ADR-0001-cpu-engine) | 0001 | Accepted |
| [Loading firmware by URL: CORS findings and proxy](ADR-0002-cors-and-proxy) | 0002 | Accepted |
| [Hosting: one Cloudflare Worker with static assets](ADR-0003-hosting) | 0003 | Accepted |
| [UI framework: Preact](ADR-0004-ui-framework) | 0004 | Accepted |
| [Pinned firmware versions and the no-binaries rule](ADR-0005-firmware-pinning) | 0005 | Accepted |
| [No analytics for now](ADR-0006-no-analytics) | 0006 | Accepted |
| [FP context stacking is eager, not lazy](ADR-0007-eager-fp-stacking) | 0007 | Accepted |
| [Floating point follows the ARM pseudocode, not the host](ADR-0008-fp-semantics) | 0008 | Accepted |
| [Unmodelled hardware: read-as-zero, write-ignored, always reported](ADR-0009-unmodelled-hardware) | 0009 | Accepted |
| [Peripheral registers come from the SVD; behaviour is added per peripheral](ADR-0010-svd-register-files) | 0010 | Accepted |
| [CPU2 is not emulated; the firmware's "C2 startup failed" path is used](ADR-0011-cpu2-not-emulated) | 0011 | Superseded |
| [CPU2 is a behavioural FUS with no wireless stack; the virtual device uses Legacy sleep](ADR-0012-cpu2-fus-model) | 0012 | Accepted |
| [The SD card is a sparse block store owned by the core; the host persists dirty blocks](ADR-0013-sd-card-storage) | 0013 | Accepted |
| [Real OTA runs the firmware's own updater, without installing the radio stack](ADR-0014-real-ota-without-radio) | 0014 | Accepted |
| [Pixel-art device modelled on the real one, with "FL1PP3R" on the body](ADR-0015-device-silhouette) | 0015 | Accepted |
| [A crash stops the emulator; hangs and verdicts are explicit heuristics](ADR-0016-crash-and-hang-detection) | 0016 | Accepted |
| [The nightly matrix commits its results to main](ADR-0017-nightly-results-on-main) | 0017 | Accepted |
| [ADR-0018: The site takes the look of the Firmware Hub](ADR-0018-look-of-the-firmware-hub) | 0018 |  |
