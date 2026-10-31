> Generated from [`firmware/compat.json`](https://github.com/vincenzo-esposit0/dryflash-FZ/blob/main/firmware/compat.json) — edit that file, not this page.

# Firmware compatibility

Pinned firmware packages used by the tests and, from M6, by the nightly compatibility matrix.
Binaries are always fetched from the original host and checked against the pinned SHA-256;
they are never stored in the repository (ADR-0005).

| Firmware | Version | Source | Licence | Browser download | Resources | SHA-256 |
|---|---|---|---|---|---|---|
| Official | `1.5.1` | [source](https://github.com/flipperdevices/flipperzero-firmware/tree/1.5.1) | GPL-3.0 | direct | `resources.ths` | `44d0045d0bfb…` |
| Momentum | `mntm-012` | [source](https://github.com/Next-Flip/Momentum-Firmware/tree/mntm-012) | GPL-3.0 | via proxy | `resources.tar.gz` | `1d9e1e600c86…` |
| Unleashed | `unlshd-094` | [source](https://github.com/DarkFlippers/unleashed-firmware/tree/unlshd-094) | GPL-3.0 | via proxy | `resources.ths` | `fb572b9b6196…` |
| RogueMaster | `RM1024-1347-392a65c3` | [source](https://github.com/RogueMaster/flipperzero-firmware-wPlugins/tree/RM1024-1347-392a65c3) | GPL-3.0 | via proxy | `resources.tar.gz` | `7de72df2abc0…` |

The boot status of each firmware will be published here by CI once the headless runner exists (M6).
