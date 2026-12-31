<div align="center">

<img src="docs/assets/readme-banner.png" alt="Clearcote Profiles: real devices, ready to use, next to Clyde the chameleon" width="100%" />

# clearcote-profiles

**Real devices, ready to use.**

[![Profiles](https://img.shields.io/badge/profiles-72-12b9ad?style=flat-square&labelColor=0d0f14&color=12b9ad)](samples/)
[![License](https://img.shields.io/badge/license-GPL--3.0-12b9ad?style=flat-square&labelColor=0d0f14&color=12b9ad)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-join-12b9ad?logo=discord&logoColor=white&style=flat-square&labelColor=0d0f14&color=12b9ad)](https://discord.gg/WxvCjAnXZm)

[Website](https://www.clearcotelabs.com/?utm_source=github&utm_medium=readme&utm_content=hero-nav) · [Docs](https://www.clearcotelabs.com/docs?utm_source=github&utm_medium=readme&utm_content=hero-nav) · [Pricing](https://www.clearcotelabs.com/pricing?utm_source=github&utm_medium=readme&utm_content=hero-nav) · [Browser](https://github.com/clearcotelabs/clearcote-browser) · [Discord](https://discord.gg/WxvCjAnXZm)

</div>

<img src="docs/assets/how-it-helps.gif" alt="Device parts picked at random do not make a real computer. Pick a profile of a real device instead, and Clearcote shows that device's graphics card, screen, processor and fonts." width="100%" />

A library of **ready-to-use device profiles** for the
[clearcote](https://github.com/clearcotelabs/clearcote-browser) anti-detect browser, built from
the open [chrome-fingerprints](https://github.com/Vinyzu/chrome-fingerprints) dataset of ~10k real
Windows-Chrome fingerprints.

clearcote can present a *real machine's* identity instead of a synthetic seed-derived one via its
`--fingerprint-profile` switch (`fingerprint_profile=` / `fingerprintProfile:` in the SDKs). This
repo's converter turns the public dataset into that profile format, so you get thousands of
coherent, real-hardware personas without capturing your own.

```python
import clearcote
browser = clearcote.launch(
    fingerprint_profile="samples/vinyzu-04201.json",   # an Intel Arc A770 desktop
    fingerprint_noise=False,                           # see rule 2 below
)
```

Pass a profile **instead of** a `fingerprint` seed, not alongside one. A profile substitutes the
*reported* values of one real machine; a seed is for per-account render separation (it drives the
per-site canvas/WebGL noise). Together they score worse on strict tampering checkers: the noise layer
reads as tampering next to a real machine's values, and the profile already supplies the identity.
If you need different canvases per account, use a per-account seed and no profile (see [Profiles and persistence](https://www.clearcotelabs.com/docs/persistence)).

`samples/` ships a small, GPU-diverse, validated set you can use immediately. Run the generator to
produce the full library (see below).

## What gets imported — and what doesn't

Profiles carry only **device characteristics**, which vary per machine:

- GPU: WebGL unmasked vendor/renderer, the driver `getParameter` table (bit depths, aliased
  ranges, anisotropy, MAX_* limits), and the supported-extension list
  (a renderer captured on Chrome up to 117 lacks the PCI device id Chrome 118+ prints before
  `Direct3D11`; `normalize` adds the id real captures of that card print, see `angle_device_id.py`)
- Screen: resolution, available area, colour depth, device-pixel-ratio, colour gamut
- Hardware: `hardwareConcurrency`, `deviceMemory`
- Fonts (the installed set), speech-synthesis voices, audio context sample-rate/latency

They deliberately **do not** carry the browser-version identity (User-Agent, Chrome version, UA-CH
brands). The source dataset is Chrome 117; clearcote ships a newer engine. Importing the old
version would make the browser *claim* 117 while *behaving* like its real version — a mismatch that
is itself detectable. clearcote keeps its own current browser version; only the device is borrowed.

Records captured under software rendering (SwiftShader / llvmpipe) **or inside a virtual machine**
(Parallels / VMware / VirtualBox / SVGA) are filtered out — only real desktop GPUs are kept. A VM
adapter is its own tell to virtualization checks and renders incoherently against a desktop
persona, so those captures score worst against strict tampering classifiers. The 8 VM/software
records in the sample set are preserved under [`excluded/`](excluded/) for transparency, leaving
**72 curated** profiles in `samples/`.

## Picking a profile (coherence beats noise)

Strict browser-tampering / anti-detect classifiers don't just read individual values — they check
whether the whole device is *internally coherent*, and whether its canvas/WebGL/audio output lands
inside the cluster of outputs that real machines with that hardware produce. Two rules follow, both
validated to drop the tampering score sharply:

**1. Match the host GPU vendor.** clearcote renders canvas/WebGL on the *real* host GPU, so the
imported `UNMASKED_RENDERER` string should come from the **same vendor** as the machine running the
browser (Intel host → an Intel profile, etc.). A cross-vendor profile — e.g. an NVIDIA string on an
Intel iGPU — makes the claimed GPU contradict the actual render, a detectable mismatch.
[`samples/index.json`](samples/index.json) is the manifest for this: every profile tagged with
`gpu_vendor` / `gpu_family` / `screen` / `hardware_concurrency`, plus `by_vendor` counts
(currently Intel 29, NVIDIA 34, AMD 9).

```python
import json, random, clearcote
index = json.load(open("samples/index.json"))
pool = [p for p in index["profiles"] if p["gpu_vendor"] == "Intel"]   # match YOUR host GPU vendor
choice = random.choice(pool)
browser = clearcote.launch(
    fingerprint_profile=f"samples/{choice['id']}.json",   # no fingerprint seed alongside it
    fingerprint_noise=False,            # see rule 2
)
```

**2. Keep the farbling noise off for these sites.** The per-site canvas/WebGL *noise* is an added
perturbation layer on top of the real render; strict ML classifiers recognise that layer itself.
With a coherent imported profile you don't need it — the profile already supplies the identity, and
per-profile uniqueness still comes from the differing device characteristics. The noise only runs
with a `fingerprint` seed, so a profile-only launch has none; `fingerprint_noise=False`
(`fingerprintNoise: false`) keeps it off even if a seed reaches the launch some other way (a saved
SDK profile, a wrapper). Seeded launches keep the noise by default for sites that don't score it.

## Generate the full library

```bash
pip install -r requirements.txt      # the dataset + clearcote-browser's canonical converter
python generate.py                   # -> profiles/*.json   (~8.5k curated real-GPU profiles)
python generate.py --samples 80 --out samples   # regenerate the curated sample set + index.json
```

Both write an `index.json` manifest alongside the profiles. To re-apply the curation opinion to an
existing set *without* the upstream dataset (e.g. after the VM/software filter changed), run
`python reindex.py samples` — it quarantines newly-excluded captures into `excluded/`, tags
`meta.gpu_vendor` / `meta.gpu_family`, and rewrites `index.json`.

`profiles/` is git-ignored (large + fully regenerable); commit only `samples/`.

## How it connects to clearcote-browser

The dataset→profile **mapping is not forked here** — it lives in clearcote-browser at
[`tools/fingerprint-collect/convert_dataset.py`](https://github.com/clearcotelabs/clearcote-browser/tree/main/tools/fingerprint-collect)
(the single source of truth, kept in sync with the engine's profile reader). This repo installs it
as a **pinned dependency** (`requirements.txt`, via `pip install … git+…#subdirectory=…`) and adds
only its **curation** on top. Bump the pinned commit to track a newer converter.

## Files

- **`requirements.txt`** — the dataset (`chrome-fingerprints`) + the canonical converter
  (`clearcote-fingerprint`, pinned from the browser repo's subdirectory).
- **`curate.py`** — the library's quality opinion: `is_real_gpu` + `is_vm` + `is_plausible`
  filters, `gpu_vendor` / `gpu_family` bucketing, a `summary` row for the manifest, and small
  engine-readiness fix-ups.
- **`generate.py`** — runs the canonical converter over the dataset, applies curation, writes the
  profiles (all, or a GPU-diverse `--samples` set) and an `index.json` manifest.
- **`reindex.py`** — re-curates an existing profile directory in place (no dataset needed):
  quarantines excluded captures, tags meta, rewrites `index.json`.
- **`samples/`** — 72 curated, validated, ready-to-use profiles + `index.json`.
- **`samples/index.json`** — the pick-by-host-GPU manifest (`by_vendor` counts + one tagged row per
  profile).
- **`excluded/`** — the VM/software captures filtered out of the curated set, kept for transparency.

The profile schema (and a collector to capture your *own* machine) also live under
[`tools/fingerprint-collect`](https://github.com/clearcotelabs/clearcote-browser/tree/main/tools/fingerprint-collect).

## More from Clearcote

<img src="docs/assets/clyde.svg" alt="Clyde, the Clearcote chameleon" width="120" align="right" />

| | |
|---|---|
| [Clearcote Browser](https://github.com/clearcotelabs/clearcote-browser) | The browser itself, with SDKs for Python, Node.js and .NET |
| [Profile Manager](https://github.com/clearcotelabs/clearcote-profile-manager) | Create, organize and launch browser profiles from a desktop app |
| [Jet](https://github.com/clearcotelabs/clearcote-jet) | An agent that does a task on a website for you |
| [Tracker](https://github.com/clearcotelabs/clearcote-tracker) | Which websites work in the Clearcote browser |
| [Hermes plugin](https://github.com/clearcotelabs/hermes-browser-clearcote) | Clearcote as the browser for Hermes Agent |

[Website](https://www.clearcotelabs.com/?utm_source=github&utm_medium=readme&utm_content=more) · [Docs](https://www.clearcotelabs.com/docs?utm_source=github&utm_medium=readme&utm_content=more) · [Pricing](https://www.clearcotelabs.com/pricing?utm_source=github&utm_medium=readme&utm_content=more) · [Discord](https://discord.gg/WxvCjAnXZm)

## Licence & attribution

The profiles are derived from [chrome-fingerprints](https://github.com/Vinyzu/chrome-fingerprints)
© [Vinyzu](https://github.com/Vinyzu/), licensed **GNU GPL-3.0**. As a derivative dataset, **this
repository is also GPL-3.0** (see [`LICENSE`](LICENSE)) — note this differs from the clearcote
*browser*, which is BSD-3-Clause. Keep the attribution and licence if you redistribute.

Use clearcote for lawful automation and privacy. It does not guarantee evasion of any particular
service, and you are responsible for complying with the terms of the sites you visit.
