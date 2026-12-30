# fes-cdi

The Philips CD-i player core for [FES](https://github.com/fes-system/fes): one
core, `fes.cdi`, a CD-i 490 with its Digital Video board, for the DE25-Nano.
[The core's README](cores/fes-cdi/README.md) describes the machine, and
[the DE25 README](boards/de25nano/cdi/README.md) its package and tested titles.

| Directory | Contents |
| --- | --- |
| `cores/fes-cdi` | The machine and its tests |
| `boards/de25nano/cdi` | The DE25-Nano layer and its simulation |
| `boards/de25nano/producers` | The DE25 package producer |
| `scripts`, `tests` | Simulation and test scripts |
| `fes` | What fes needs to build and test this family (`core.toml`, `core.mk`) |

This is a native core family repository, cut from fes-system/fes with its
history. Its layout, its `fes/core.toml` contract and how fes builds it are
described in
[native core family repositories](https://github.com/fes-system/fes/blob/main/docs/native-core-repos.md).
The SCC68070, the SDRAM controller and the other shared parts it uses stay in
fes.

No Philips ROM or disc is part of this repository or a package: you supply the
player's ROMs and your own discs.

Licence: GPL-3.0-or-later, the same as fes ([LICENSE](LICENSE)). The DE25
component, `boards/de25nano/cdi/fes_de25_cdi_standard.v`, is GPL-2.0-or-later.
