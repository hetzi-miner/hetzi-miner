# Changelog

New versions go on top. The release job takes the section of its version as the
release notes (GitHub, website); the first line is the one-line summary.

## [0.3.1]

Faster Quantus on every architecture.

- Quantus kernels are about 1% faster than in 0.3.0: Pascal +0.9% (GTX 1080 Ti +1.3%), Turing +1.1%, Ampere +1.2%, Ada +1.2%, Blackwell +0.8%.
- Pascal: GTX 1080 Ti class cards get their own kernel, and every Pascal GPU times both kernels for about 15 s at start and keeps the faster one.

## [0.3.0]

Faster Quantus, NOID support and a better auto-tune.

- Quantus is about 0.7% faster than 0.2.0 on average (Pascal +0.7%, Turing +0.7%, Ampere +0.75%, Ada +1.05%, Blackwell +0.3%).
- Added NOID support on GTX 10, GTX 16, RTX 20, RTX 30, RTX 40 and RTX 50, dev fee 1%. Pools: LuckyPool, InnovLab, Suprnova and GB Pool; the default config noid.toml uses Suprnova, InnovLab and LuckyPool.
- Auto-tune is faster and more accurate.

## [0.2.0]

Quantus (QTC) mining.

- Quantus (QTC) on NVIDIA GTX 10xx – RTX 50 with hand-scheduled kernels per architecture
- `-a quantus` mines on the built-in QTC pools without a config file
- Pascal (GTX 10xx) supported and tested on real cards
- Auto-tune while mining, picked by useful hash rate
- Faster job switch and share submit; late pool answers no longer count as rejected
- Built-in QTC pools: Kryptex, HeroMiners, LuckyPool; `configs/qtc.toml` and `start-qtc.bat` / `start-qtc.sh`
- Two-stage auto-tune
- Robustness: restart after a crash, dead GPUs are skipped, pool and extranonce failover
- Linux and HiveOS builds (HiveOS algorithm: `quantus`)
- Dev fee: 1% on every coin (0.5% before); the hashrate shown includes the fee, the fee hashrate is shown separately

## [0.1.0]

First public release.

- ETC, OCTA and ETHW on NVIDIA GTX 10xx – RTX 50
- Volta (Titan V, V100): experimental, not tested on real cards yet
- Windows, Linux and HiveOS
- DAG boost and zombie mode
- Pool failover and TLS
- Web dashboard, watchdog, overclock
