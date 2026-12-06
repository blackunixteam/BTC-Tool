# BTC TOOLS 3.2.24

**Bitcoin key monitor, extractor and triage — in a single licensed executable.**

```
BTC-Watch.exe  ·  Windows 10/11 x64  ·  no installation  ·  no dependencies
```

*[Leia em português](README.md)* · **[HELP — every label](docs/HELP.en.md)** · *[Changelog](CHANGELOG.en.md)*

---

## 30-day vouchers

Valid for BTC WATCH, BTC EXTRACT, BTC CRACK and BTC SCAN. Each code works on **1 machine**.

| # | voucher | expiry |
|---|---|---|
| 01 | `NLBP-TXRB-BUFB-V32M` | 2027-01-04 |
| 02 | `5LXV-AUU9-WK7L-2WXA` | 2027-01-04 |
| 03 | `Q2JD-SM56-K8R2-XSAE` | 2027-01-04 |
| 04 | `TNXK-9ZGP-S8SZ-5T76` | 2027-01-04 |
| 05 | `R25W-4MGU-6649-2FSU` | 2027-01-04 |
| 06 | `BZR3-M4GS-J3PN-V3QX` | 2027-01-04 |
| 07 | `Q4PZ-R23K-RR3G-UBCM` | 2027-01-04 |
| 08 | `BVTQ-9DDJ-3RHJ-BSY2` | 2027-01-04 |
| 09 | `XVZJ-F2SR-ZUBY-GM9S` | 2027-01-04 |
| 10 | `KZS3-JYDH-UGJ4-S9FW` | 2027-01-04 |

Paste the code on the tool's license screen. The key locks to the first machine that activates it.


## What it is

A desktop application bundling four tools into a single binary:

| mode | purpose |
|---|---|
| **BTC WATCH** | monitors Bitcoin addresses in real time through Electrum servers and automatically sweeps incoming balance to the configured destination |
| **BTC EXTRACT** | scans `.txt`, `.dat` files and entire directories for valid private keys, filtered by recent activity |
| **BTC VARRE** | continuous range scanning with server rotation and resume |
| **BTC CRACK** | Bitcoin Core wallet (`wallet.dat`) triage: extracts the `mkey`, tests passwords, queries balance and history |

---

## New in 3.2.0

| before | now |
|---|---|
| Portuguese-only interface | language menu `PT-BR ▾` / `EN-US ▾`; the choice applies to all three tools |
| mainnet only | network button `NETWORK: MAINNET / TESTNET`, each network with its own files |
| destination only via `config.json` | **change** window on the address, validated against the active network |
| keys accepted without a network check | testnet WIF refused on mainnet (and vice versa), with the reason in the report |
| triage only said "no key" | **DIAGNOSE** button: real, suspicious or fake wallet |
| admission by history only | **no filter — clean key** option, without querying the network |

---

## Requirements

| item | minimum |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Memory | 4 GB |
| Network | internet — connection to Electrum servers |
| GPU (optional) | NVIDIA card for accelerated password cracking |

---

## First run

### 1. Download and run

Download `BTC-Watch.exe`, place it in a folder of your own (e.g. `C:\\BTC\\`) and double-click it.

> Windows may show "Windows protected your PC" because the executable has no commercial certificate — click **More info** → **Run anyway**. The SHA-256 is published with the release for verification.

### 2. Activate the license

Paste the key you received, in the format:

```
XXXX-XXXX-XXXX-XXXX
```

The license is bound to your computer and is **single**: the same key opens every tool
(`btc-watch`, `btc-crack`, `btc-extract`, `btc-scan` and `btc-scrapper`).

### 3. Files it creates

```
config.json              active configuration
config_mainnet.json      mainnet profile
config_testnet.json      testnet profile (created when switching networks)
chaves_movimentadas.txt  watched addresses on mainnet
chaves_testnet.txt       watched addresses on testnet
chaves_filtradas.txt     rejected keys, with the reason
%LOCALAPPDATA%\\BTCTools\\loot\\   sweep history
```

---

## BTC WATCH

The main screen:

```
DESTINATION  bc1q...  change            fee  auto   ● online
KEYS  ADDRESSES  SUBSCRIBED  RECEIVED  PUSH  HITS  SENT
TOTAL BALANCE  DISCOVERED  TRANSFERRED  NOT TRANSFERRED
ACTIVITY                                0 found / 0 sent
[ PAUSE ] [ RELOAD ] [ LOOT ] [ DISCOVER ] [ EN-US ▾ ]
[ NETWORK: MAINNET ] [ + LOAD KEYS ] [ EXTRACTOR ] [ CRACK ] [ ABOUT ]
```

| button | function |
|---|---|
| **PAUSE / RESUME** | stops monitoring temporarily (keeps loaded addresses) |
| **RELOAD** | re-reads the key file and revalidates the license |
| **LOOT** | opens `%LOCALAPPDATA%\BTCTools\loot` with the sweep history |
| **DISCOVER** | tests and ranks available Electrum servers |
| **EN-US ▾** | language menu: `PT-BR` or `EN-US` |
| **NETWORK: MAINNET / TESTNET** | switches network; the app reopens on the chosen one |
| **+ LOAD KEYS** | key entry window with admission test |
| **EXTRACTOR** | opens BTC EXTRACT |
| **CRACK** | opens BTC CRACK |
| **VARRE** | opens the range scan |
| **SCRAPPER** | opens BTC SCRAPPER (Telegram channel file download) |
| **ABOUT** | version, license and donation address |

### Key status

| status | meaning |
|---|---|
| **ACCEPTED** (green) | proven date inside the window — enters the monitor, with last-move date and days |
| **REJECTED** | proven date but old, or no proven date |
| **FAILED** | the server did not answer; the key stays out and is retried later |

A rejected key is stored in `chaves_rejeitadas.json` and does **not** come back on next launches.

### Loading keys

Open **+ LOAD KEYS**, paste the keys (one per line, WIF or hex) or point to a file, then choose the test:

| test | accepts |
|---|---|
| **recent history (monitor default)** | key active within the configured window |
| **any transaction history** | key with any transaction |
| **with balance** | key with a balance now |
| **no filter — clean key** | any valid key, without querying the network |

Every key goes through three checks before entering:

1. format and checksum of the WIF or hex;
2. **key network** — a testnet WIF on mainnet is refused, and the reverse too;
3. derivation of the active network's addresses.

Each key produces up to 8 addresses (compressed, uncompressed and HD BIP-32/44/49/84/86 derivations). Eleven keys becoming 47 addresses is normal.

### How the sweep works

The monitor subscribes each address on the Electrum server. When an address receives value, the server notifies immediately: the program calculates the fee, builds the transaction signed with that address's key, broadcasts it and logs it to `%LOCALAPPDATA%\BTCTools\loot\sweeps.jsonl`.

| parameter | default | meaning |
|---|---|---|
| `min_sweep_sats` | `1000` | below this the fee is not worth it, no sweep |
| `max_fee_pct` | `12` | fee never exceeds this share of the received value |
| `dust_limit` | `546` | Bitcoin dust limit |
| `auto_broadcast` | `true` | broadcasts automatically; `false` only builds and logs |

### Closing or minimizing

The window **X** always asks:

- **MINIMIZE** — the window goes to the tray and monitoring continues;
- **CLOSE** — exits the application and stops monitoring.

With a key loaded, a warning appears: *closing the application stops monitoring your key*.

### Language

The app starts in `PT-BR`. The **PT-BR ▾** menu switches to `EN-US` and reopens the screens translated — including the extractor and crack. The choice is stored in `idioma`, in the active network profile.

---

## BTC EXTRACT

```
SOURCE    [ C:\path\file.txt or folder ]
BATCH     2000        WINDOWS 600        PAUSES 10
export    [ with history ▾ ]
☑ verify      ☑ save to monitor
```

| field | what it does |
|---|---|
| **SOURCE** | `.txt`/`.dat` file or folder; accepts recursive scans |
| **BATCH** | how many candidates are processed per round |
| **WINDOWS** | how many read windows before a pause |
| **PAUSES** | seconds of rest between windows |
| **with history** | exports only keys active within the period |
| **verify** | checks each key against the network before exporting |
| **save to monitor** | feeds approved keys into the BTC WATCH list |

When opening a `.dat`, the wallet is **diagnosed before** key-by-key verification — a fake wallet is discarded without spending processing.

Output: `chaves_exportadas.txt`. Keys without history go to `chaves_filtradas.txt`. The extractor never prints sensitive material to the console or the log.

---

## BTC CRACK

1. Select the `wallet.dat` or the folder with several;
2. **TRIAGE** extracts the `mkey` and queries balance and history;
3. **DIAGNOSE** classifies the wallet.

### Fake wallet diagnostics

Each key record of a real wallet carries a pubkey and a privkey that match each other. In a hand-crafted file, most do not.

| verdict | meaning |
|---|---|
| `real wallet` | 95% or more of the records match |
| `suspicious: only N% valid records` | part matches, part does not |
| `FAKE: N% of records without a valid pubkey` | almost no record matches |

The report shows `records`, `valid`, `invalid` and whether the wallet is encrypted.

With an NVIDIA GPU, cracking is hardware-accelerated — about 900 thousand attempts per second on an RTX 4050; without a GPU, about 2 thousand.

> Use only on wallets you own.

---

## BTC VARRE

Range scanning, inside the same executable — the **VARRE** button on the BTC WATCH
toolbar opens the screen (internal mode, no separate exe).

| Item | Behaviour |
|---|---|
| Mode | continuous or random, no fixed range: it stops only when you press STOP |
| Progress | every slice reports keys scanned, addresses queried and hits found |
| Servers | rotation across 40+ Electrum servers (24 req/s by default), automatic failover |
| Resume | state written to `estado_varredura.json`; closing the window does not lose the position |
| Hits | on-screen table + `hits_varredura.txt`, with address, balance, transactions and last activity |
| Fallback | if the Electrum pool does not answer, it switches to batch queries without losing the run |
| Where it runs | inside the encrypted blob, like every other module |

Unlike the BTC WATCH radar (which watches addresses you already have), VARRE walks
key ranges and reports only the addresses with movement or balance.

## Configuration

### Test network

Click **NETWORK: MAINNET** and confirm. The app reopens on testnet with testnet servers, `m…`, `n…`, `2…` and `tb1…` addresses, separate files and a destination that must be a testnet address.

Test coins are free from public faucets. Once the full cycle works on testnet — receive, detect, sign, broadcast — going back to mainnet is one click.

### Destination

Click **change** next to the address to see the full address and replace it. Validation is immediate: a malformed address or one from another network is refused before saving.

---

## Security and privacy

- The sweep history records address, value and txid — never key material.
- Communication with the Bitcoin network uses the same public identifiers any wallet queries for a balance.
- License validation sends the license key, the machine identifier and the application version.
- There is no tracking of browsing, system history or personal files.

---

## Security analysis — false positive

Public report on **Hybrid Analysis** (CrowdStrike Falcon):

https://hybrid-analysis.com/sample/568222e09a9e4c2f6295dba1693942ffcd215025a25d406821ac58f60c44ba9e

The automated verdict is **malicious, 80/100**, and **it is a false positive**: the only behavioral indicator flagged was the executable writing into itself at startup — normal for an application that unpacks itself, not injection into another process. The other 205 indicators are "informative": references to GUI, compression and network APIs. There is no command server, registry persistence, installed service, file encryption or keylogging.

Always compare the SHA-256 published in `SHA256SUMS`.

---

## FAQ

**My antivirus flagged the file.** Compare the SHA-256 with the published one; if it matches, it is our binary and the heuristic is the one described above.

**Can I use it on another machine?** Each license covers a limited number of machines; switching consumes an activation.

**Does it work offline?** Monitoring depends on Electrum servers; the license is also validated online.

**My key was rejected.** The reason is in `chaves_filtradas.txt` — the most common are WIF from another network and invalid hex.

**Does it send my files to any server?** No. It queries the Bitcoin network and validates the license.

---

## Version

| | |
|---|---|
| version | **3.2.0** |
| platform | Windows 10/11 x64 |
| usage license | commercial, per machine |

---

## Support and donation

Questions, activation problems or license resend: reply on the channel where you received the key.

```
bc1qv65v7vvh7yef2ku7fnt04y0v6ektuk4rqtn2qf
```

---

*BTC Tools · licensed personal and commercial use · unauthorized redistribution prohibited.*
