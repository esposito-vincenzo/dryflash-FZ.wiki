> Generated from [`README.md`](https://github.com/esposito-vincenzo/dryflash-FZ/blob/main/README.md) — edit that file, not this page.

# Getting started

Requirements: `rustup` (the toolchain is pinned in `rust-toolchain.toml`), Node.js ≥ 20.

```sh
tests/build-fw.sh                              # bare-metal test firmwares (benchmark, exception model)
node scripts/fetch-firmware.mjs official --elf # pinned official firmware, hash-checked, into firmware/cache/
cargo test --workspace -- --include-ignored    # core tests, incl. booting the official firmware
cargo install --locked wasm-bindgen-cli --version 0.2.130
scripts/build-wasm.sh                          # wasm core + JS bindings for web/ and runner/
npm install && npm test                        # web tests
npm run dev -w web                             # emulator at http://localhost:5173 (drop a .dfu on the page)
npm run build                                  # static web build in web/dist
npx playwright install --with-deps             # once, from tests/e2e
npm run e2e                                    # the production build on the Worker, in three browser engines
```

Bring-up tool: `cargo run --release -p dryflash-core --example boot -- <firmware.dfu> --elf <firmware.elf>`
prints the boot milestones and the bring-up digest. See [docs/BRINGUP_LOG.md](Bring-up-Log).
```

See also [CLAUDE.md](https://github.com/esposito-vincenzo/dryflash-FZ/blob/main/CLAUDE.md) for the commands used during development.
