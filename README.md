# Aria Energy MCA

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Aria Energy MCA, the Mercatura miner of AriaPool" width="100%">
</picture>

**The Mercatura (MCA) miner of AriaPool. NVIDIA GPUs and x86-64 CPUs in one program, Linux, Windows and HiveOS.**

[AriaPool MCA](https://pool.ariabrain.com/mca.html) | [Discord](https://discord.gg/7M966hHqfQ) | Linux x86-64, Windows and HiveOS | binaries only

Aria Energy MCA mines Mercatura (MCA), whose proof of work is MercaHash V2, on NVIDIA GPUs and on the CPU at the
same time. It is developed by the AriaPool team. This repository publishes the Linux, Windows and HiveOS builds.

## Table of contents
- [Highlights](#highlights)
- [Benchmarks](#benchmarks)
- [Download](#download)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [HiveOS](#hiveos)
- [Main options](#main-options)
- [Dev fee](#dev-fee)
- [Verifying a download](#verifying-a-download)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [License](#license)

## Highlights
- **CPU and GPU in one program.** `--mode both` (default) mines on every NVIDIA card and on the CPU, `--mode gpu` on
  the cards only, `--mode cpu` on the CPU only.
- **Never a wrong share.** Every share found by a card is computed again on the CPU before it is sent. `--selftest`
  checks the CPU and every card against reference vectors.
- **GPU code for each generation.** Native code for the RTX 30, 40 and 50 series and the A100. The miner runs one
  persistent kernel on every card that has no active screen, and switches to short launches by itself on a card that
  drives a screen.
- **Paged scratchpad on the RTX 50 series.** Memory pages are handed from hash to hash while they mine, so more hashes
  fit in the same memory: +8 % on an RTX 5080 and +5 % on an RTX 5090 compared with version 1.0.0.
- **CPU threads placed by cache.** By default one thread per 16 MiB of L3 cache, pinned to physical cores, with
  AVX-512 when the processor has it. On the processors measured below this is faster than using every thread.
- **Nothing to install.** The CUDA runtime is built into the miner. GPU mining only needs the NVIDIA driver.
- **Ready for HiveOS and monitoring.** A HiveOS package and a JSON stats file (`--stats-file`).

## Benchmarks
Measured on December 1, 2026, the same card for both versions (hashrate printed by the miner, every GPU solution
recomputed on the CPU, shares accepted on AriaPool MCA). "-" = not measured with this version.

| Hardware | 1.1.0 | 1.0.0 |
|---|---|---|
| RTX 5090 (500 W limit, no screen) | 27.0 kH/s | 25.6 kH/s |
| RTX 5090 (575 W limit, card driving a screen) | - | 33.6 kH/s, about 447 W |
| RTX 5080 (360 W limit) | 20.7 kH/s, about 244 W | 19.2 kH/s, about 248 W |
| RTX 5080 (300 W limit, 10 cards) | - | 19.0 to 19.6 kH/s, 228 to 264 W |
| RTX 5080 under Windows 11 (driver 610.88) | 17.5 to 17.8 kH/s | - |
| RTX 4090 (450 W limit) | 21.6 kH/s | 21.5 kH/s |
| A100 PCIe 40 GB | 24.9 kH/s | not supported |
| RTX 4070 Ti | - | 11.3 kH/s |
| RTX 3080 (320 W limit) | 10.3 kH/s | 10.2 kH/s |
| RTX 3080 10 GB (220 W limit) | - | 8.7 kH/s, about 193 W |
| Ryzen 9 9950X3D, CPU only | same CPU code | 3.0 kH/s |
| Ryzen 9 9950X3D, while two GPUs mine on the same rig | same CPU code | 2.5 to 2.8 kH/s |
| Ryzen 9 7950X3D, while two GPUs mine on the same rig | same CPU code | 1.7 kH/s |
| RTX 5080 + Ryzen 9 9950X3D, `--mode both` | - | 22.2 kH/s |

MercaHash V2 is limited by memory bandwidth: on an RTX 5080 a power limit above 300 W does not add hashrate. On the
CPU, the default thread count (8 threads on a 9950X3D) gives about twice the hashrate of 30 threads.

## Download
| File | Content |
|---|---|
| `aria-energy-mca-v<version>-linux-x86_64.tar.gz` | the miner, `run.sh`, README |
| `aria-energy-mca-<version>.tar.gz` | the HiveOS package (custom miner) |
| `aria-energy-mca-v<version>-windows-x86_64.zip` | the miner for Windows, `run.bat`, README (from 1.1.0) |
| `SHA256SUMS.txt` | SHA-256 checksums of the Linux and HiveOS archives |
| `SHA256SUMS-windows.txt` | SHA-256 checksum of the Windows archive |

The files are in the [releases](../../releases) of this repository and on the
[AriaPool MCA page](https://pool.ariabrain.com/mca.html).

## Requirements
- Linux x86-64: Ubuntu 20.04 or newer, Debian, HiveOS. Or Windows 10 or 11, 64-bit.
- GPU mining: an NVIDIA GeForce RTX 30, 40 or 50 series card, or an A100, and the NVIDIA driver 580 or newer.
- CPU mining: any x86-64 processor (AVX-512 is used when present), 16 MiB of RAM per thread.
- A Mercatura address (mca1...).

## Quick start
```
tar xzf aria-energy-mca-v<version>-linux-x86_64.tar.gz
cd aria-energy-mca-v<version>
./run.sh --address mca1YOUR_ADDRESS --worker rig1
```
The default pool is AriaPool MCA (`stratum+tcp://mca.ariabrain.com:3374`). Another MercaHash V2 stratum pool can be
given with `--pool stratum+tcp://host:port`.

Choose what mines:
```
./run.sh --address mca1YOUR_ADDRESS --worker rig1 --mode gpu        # cards only (--gpu 0,1 picks the cards)
./run.sh --address mca1YOUR_ADDRESS --worker rig1 --mode cpu        # CPU only (--cpu-threads N sets the threads)
```
One process mines every card of the rig and the CPU.

Windows: extract the zip, open a command prompt in the folder and run
`run.bat --address mca1YOUR_ADDRESS --worker rig1` (same options). Windows keeps part of the card memory for itself, so a
card holds fewer hashes in flight than under Linux: an RTX 5080 gives about 17.5 kH/s under Windows and 20.7 kH/s under
Linux. The miner is not signed: the first start may show a SmartScreen warning ("More info", then "Run anyway").

## HiveOS
In a new flight sheet:
1. Miner: pick "Custom miner".
2. Installation URL: the link of `aria-energy-mca-<version>.tar.gz` in the [releases](../../releases). HiveOS fills
   in the miner name, `aria-energy-mca`.
3. Wallet: your Mercatura address (mca1...).
4. Pool URL: `stratum+tcp://mca.ariabrain.com:3374`. Pass: leave empty.
5. Extra config arguments (optional): `--mode gpu`, `--mode cpu`, `--gpu 0,1`.

## Main options
```
  --mode both|cpu|gpu   what to mine with: CPU and NVIDIA GPUs (default), CPU only, or GPUs only
  --pool URL            stratum pool (stratum+tcp://host:port)
  --address ADDR        your MCA payout address (mca1...)
  --worker NAME         worker name (default: host name)
  --password X          pool password (default: x)
  --gpu all|off|0,1     NVIDIA GPUs to use (default: all)
  --cpu-threads N|auto|off  CPU mining threads (default: auto = one per 16 MiB of L3 cache, pinned)
  --cpu-pin LIST        pin CPU threads to these logical CPUs (e.g. 0-7,16)
  --selftest            check CPU and GPU results against the reference vectors, then exit
  --tune-only           benchmark the enabled devices (no pool), then exit
  --duration S          benchmark length in seconds (default 60)
  --stats-file FILE     write the hashrate and share counts as JSON every 10 s
  --color auto|always|never  (--no-color = never)
```

## Dev fee
1 % of mining time: 60 seconds every 6,000 seconds are mined in a separate pool session, worker "dev". It is
announced at start-up.

## Verifying a download
In the folder of the download:
```
sha256sum -c --ignore-missing SHA256SUMS.txt
```
A checksum only proves that the file is the one that was published: download only from the releases of this
repository or from the AriaPool MCA page.

## Troubleshooting
- **No GPU found.** Check that `nvidia-smi` lists the cards and that the driver is 580 or newer. `--mode cpu` mines
  on the CPU without any NVIDIA driver.
- **Low CPU hashrate.** Leave `--cpu-threads` on auto: more threads than the L3 cache can hold make every thread
  slower.
- **A GPU share fails the CPU check.** The miner drops it and says so. This usually comes from an overclock that is
  too high: lower the core or memory clock offset.

## Support
- [Aria DevCode Discord](https://discord.gg/7M966hHqfQ)
- [AriaPool MCA](https://pool.ariabrain.com/mca.html)

## License
Proprietary, see [LICENSE](LICENSE). The binaries may be redistributed and used as published, unmodified.
