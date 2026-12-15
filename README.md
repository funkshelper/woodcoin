# Woodcoin

Woodcoin is an open-source, peer-to-peer digital currency launched in October 2014. Its unit is LOG. It uses double Skein proof of work and a block reward that follows a harmonic series, so the total supply grows logarithmically.

This repository contains the long-running Woodcoin full node and wallet. It includes the command-line daemon (`woodcoind`) and the Qt desktop wallet (`woodcoin-qt`).

## Project resources

- [Woodcoin.info](https://woodcoin.info/), the Woodcoin (LOG) resource hub
- [Twigchain](https://twigchain.com/), a Woodcoin block explorer
- [Woodcoin whitepaper on viXra](https://vixra.org/abs/1602.0033) ([PDF in this repository](doc/woodcoin.pdf))
- [Original BitcoinTalk announcement and discussion](https://bitcointalk.org/index.php?topic=831003.0)
- [Woodcoin Core](https://github.com/funkshelper/woodcore), a Bitcoin Core–based client for the same network
- [Earlier woodcoin.org site files](https://github.com/funkshelper/woodcoin-dot-org)
- [Woodcoin.org](https://woodcoin.org/)

## Build and run

This branch's build instructions target OpenSSL 1.1 and Qt 4. For OpenSSL 1.0.x, see [woodcoin-openssl-1.0](https://github.com/funkshelper/woodcoin-openssl-1.0). See [the build notes](doc/) for platform-specific details.

The original Debian-style dependency list is:

```sh
sudo apt-get install git build-essential libboost-all-dev libssl-dev qt-sdk libdb-dev libdb++-dev libminiupnpc-dev libqrencode-dev
```

```sh
git clone https://github.com/funkshelper/woodcoin.git
cd woodcoin
```

To build the desktop wallet, run `qmake` and then `make` from the repository root. If your system has more than one version of Qt, you may need to run `export QT_SELECT=qt4` first.

To build the daemon on Unix, run `make -f makefile.unix` from `src/`.

### Mining (woodcutting)

With the daemon running, issue `./woodcoind setgenerate true`. In the desktop wallet, open the debug console from the Help menu and enter `setgenerate true`.

## Network parameters

| Parameter | Value |
| --- | --- |
| RPC port | 9338 |
| P2P port | 8338 (testnet 18338) |
| Target block interval | 120 seconds |
| Difficulty retarget interval | 1 hour |
| Confirmations before mined coins are spendable | 30 |
| Proof of work | Double Skein |
| ECDSA curve | `X9_62_prime256v1` |

After the first 100 blocks, which form the unspendable forest of 5,187,377 LOG, the block reward is approximately `1,000,000 / block height` LOG. The cumulative harmonic series grows approximately as `1,000,000 × (ln(block height) + γ)`, where γ is the Euler–Mascheroni constant.

## Changelog

* v1.0 - Baruk Khazad!  Woodcutting for the masses.

* v1.1 - Hard fork to litecoin branch.  Block 3002.

* v1.2 - Solidifying full node w/ version update.  Block 962000

* v1.2 - Edit for building for latest boost, c17 libraries

Dedicated to Log, Twig, Chip, Woody, and the rest of all y'all.
