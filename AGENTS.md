# AGENTS.md — agent guide for tuna-os/bootsahi

> **Development moved to [tuna-os/media-writer](https://github.com/tuna-os/media-writer)**
> (`macos/`). This repository keeps its history.

The **Apple Silicon install path** for TunaOS-family bootc images: a macOS
SwiftUI app (Bootsahi) plus a minimal bootstrap payload whose first boot runs
[fisherman](https://github.com/tuna-os/fisherman) to `bootc install`
the image the user picked.

[`CONTRIBUTING.md`](CONTRIBUTING.md) already has the full local test matrix,
code style and branch conventions, and [`docs/DESIGN.md`](docs/DESIGN.md) the
architecture — **read those first**. This file covers the few things that will
cost you a Mac or a wasted week.

## The `verified` field is a safety gate, not metadata

The catalog is just registry refs, so "a new variant needs no installer
change". That must never be read as "a new variant needs no verification".
Every `CatalogEntry` carries `verified` (default `false`) and the app offers
only `true` entries. The catalog verifies only `bonito` and `grouper`: they
passed the Asahi golden-manifest harness 36/36 each on 2026-07-30 and 37/37
each on 2026-11-20 (the runs are linked in `docs/harness-results.json`). On 2026-07-30 the other
six promoted `*-asahi` tags **would have left a Mac unbootable**
([tunaOS#776](https://github.com/tuna-os/tunaOS/issues/776)).

Never set `verified: true` from tag enumeration, a green build, or the fact
that an image exists. It requires a passing harness sweep — see
[#41](https://github.com/tuna-os/bootc-installer-asahi/issues/41).

## Producer-side green is not proof

Everything in `selftest.yml` except `install-selftest` checks *what recipe we
generate* and that fisherman can parse it. None of it observes what fisherman
**does** to a disk, which is where the failures that cost a user their Mac
live ([#26](https://github.com/tuna-os/bootc-installer-asahi/issues/26)).

The repo learned this concretely: the `vfat` defect survived every
producer-side assertion because those assertions were *our opinion of what
fisherman accepts*, never shown to the real consumer. That is why the disk
selftest builds the actual pinned fisherman and runs its own `validate`, and
why `install-selftest` runs a real `bootc install` on `ubuntu-24.04-arm` —
arm64 on purpose, since running it on x86 would test a different image than
the one that ships.

Two claims stay separate (see
[#27](https://github.com/tuna-os/bootc-installer-asahi/issues/27)):
**"a payload boots"** — any asahi-capable image passes, it proves the
packaging — versus **"the product installs"**, which needs the bootstrap
containing `bootsahi-agent`. A stock desktop image boots and cannot install.

## The fisherman pin lives in one file

`bootstrap-image/fisherman.rev` holds the fisherman SHA.
`scripts/build-bootstrap-image.sh` reads it through `scripts/fisherman-rev.sh`.
`selftest.yml` still repeats the SHA in two build steps (#203).
`test-agent-disk.sh` and `test-agent-install.sh` read the `vcs.revision` stamp
in the binary they get. They fail if it is not the SHA in `fisherman.rev`.
Thus a re-pin that misses a copy turns CI red.

The pin is `205e07d`, the squash merge of
[fisherman#70](https://github.com/tuna-os/fisherman/pull/70) on `dev`.
Pin only a commit on `dev`. Do not pin a PR branch head: a squash merge
leaves that head off `dev`. When someone deletes the branch, a fresh
`git clone` + `git checkout <sha>` fails in both workflows and in the
bootstrap build (#106).

Re-pinning is a maintainer decision, not a mechanical bump: it changes what
gets written to a user's disk on hardware CI cannot fully exercise.

## macOS CI is deliberately sparing

`bootsahi-app-build.yml` runs on `macos-15` (plus `macos-26` for the Swift
6.2+ Liquid Glass path) only on pushes to `main` and PRs touching
`macos-app/**`. `macos-14` retired on 2026-11-02, so the `macos-15` jobs pin
what that host used to supply: a pre-6.2 Swift toolchain and
`MACOSX_DEPLOYMENT_TARGET=13.0`, asserted on the built binary (#171). Do not
drop either pin because the host is newer. The PR trigger was added because push-to-main-only meant a
Swift change was compile-checked *after* it landed — the first sign of a break
was a red main. Keep the paths filter; don't widen it to every push.

Locally, `swift test` **SKIPs on CLT-only Macs** (no XCTest), so a clean local
run is not coverage. That suite has already caught what reasoning alone did
not — the Swift 6 "reference to captured var 'self' in concurrently-executing
code" error.

## Checks

```bash
shellcheck -S warning scripts/*.sh components/*/*.sh   # exactly as CI runs it
sudo ./scripts/selftest.sh
./scripts/test-backend-contract.sh                     # needs pytest
./components/bootsahi-agent/test-agent.sh
sudo ./components/bootsahi-agent/test-agent-disk.sh    # needs root, gdisk, a built fisherman
```

`test-backend-contract.sh` pins the asahi-installer revision on purpose, for
the same reason `FISHERMAN_REV` is pinned: the macOS backend and the Linux
agent live in different repos and languages, joined only by
`stub_info.json`. Both sides' suites can stay green while the contract between
them rots — and the failure shows up on real hardware as a refusal to install,
or a resolution to the wrong partition.
