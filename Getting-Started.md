> Generated from [`README.md`](https://github.com/vincenzo-esposit0/dryflash-FZ/blob/main/README.md) — edit that file, not this page.

# Getting started

Requirements: `rustup` (the toolchain is pinned in `rust-toolchain.toml`), Node.js ≥ 20.

```sh
tests/build-fw.sh                              # bare-metal test firmwares (benchmark, exception model)
node scripts/fetch-firmware.mjs official --elf # pinned official firmware, hash-checked, into firmware/cache/
cargo test --workspace -- --include-ignored    # core tests, incl. booting the official firmware
npm install && npm test                        # web tests
npm run build                                  # static web build in web/dist
```

Bring-up tool: `cargo run --release -p dryflash-core --example boot -- <firmware.dfu> --elf <firmware.elf>`
prints the boot milestones and the bring-up digest. See [docs/BRINGUP_LOG.md](Bring-up-Log).
```

See also [CLAUDE.md](https://github.com/vincenzo-esposit0/dryflash-FZ/blob/main/CLAUDE.md) for the commands used during development.
