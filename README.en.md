# BTC TOOLS 2.4.3

**Bitcoin key monitor, extractor and triage — in a single licensed executable.**

```
BTC-Watch.exe  ·  Windows 10/11 x64  ·  no installation  ·  no dependencies
```

*[Leia em português](README.md)*

---

## What it is

A desktop application that bundles three tools into a single binary:

| mode | purpose |
|---|---|
| **BTC WATCH** | monitors Bitcoin addresses in real time through Electrum servers and automatically sweeps incoming balance to the configured destination address |
| **BTC EXTRACT** | scans `.txt`, `.dat` files and entire directories for valid private keys, filtering by recent activity |
| **BTC CRACK** | Bitcoin Core wallet (`wallet.dat`) triage: extracts the `mkey`, tests passwords, and queries balance and history |

No installer, no Python to set up, no background service. It is a file. Copy it, run it, done.

---

## Requirements

| item | minimum |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Memory | 4 GB |
| Network | internet access — connection to Electrum servers |
| GPU (optional) | NVIDIA card for accelerated password cracking |

Without a GPU the application works normally; only password cracking is slower.

---

## First run

### 1. Download and run

Download `BTC-Watch.exe`, place it in a folder **of your own** (e.g. `C:\BTC\`), and double-click it.

> Windows may show "Windows protected your PC". This appears because the executable has no commercial code-signing certificate — click **More info** → **Run anyway**. The SHA-256 of the file is published with the release so you can verify it.

### 2. Activate the license

On first run the activation window opens. Paste the key you received, in the format:

```
XXXX-XXXX-XXXX-XXXX
```

The license is **bound to your computer** (internal machine identifier) and covers the tools released to you — `btc-watch`, `btc-crack`, `btc-extract`, or any combination.

Validation is online and periodic. If the license is revoked, the application closes the open window — there is no way to keep using it after revocation, even offline.

### 3. Files it creates

The application creates and reads plain text files in its own folder:

```
BTC-Watch.exe
config.json                 ← settings (editable)
chaves_movimentadas.txt     ← watched addresses
chaves_filtradas.txt        ← keys rejected by the filter
loot\sweeps.jsonl           ← sweep history
loot\state.json             ← state (prevents repeating a sweep)
```

---

## BTC WATCH

The main screen. It shows the destination, total received, number of monitored keys, and a live log.

```
DESTINO   bc1q...                       0 sats received
FASE      ativo         CHAVES 11       ENDERECOS 47
[ PAUSAR ] [ RECARREGAR ] [ LOOT ] [ DISCOVER ]
[ + CARREGAR CHAVES ] [ EXTRATOR ] [ CRACK ] [ SOBRE ]
```

| button | function |
|---|---|
| **PAUSAR / RETOMAR** | temporarily stops monitoring (keeps loaded addresses) |
| **RECARREGAR** | re-reads the key file and revalidates the license |
| **LOOT** | opens the `loot` folder with sweep history |
| **DISCOVER** | tests and ranks available Electrum servers |
| **+ CARREGAR CHAVES** | key entry window: paste WIF or file, the program verifies and adds |
| **EXTRATOR** | opens BTC EXTRACT |
| **CRACK** | opens BTC CRACK |
| **SOBRE** | version, license status and donation address |

### Loading keys

Open **+ CARREGAR CHAVES**, paste the keys (one per line, WIF or hexadecimal) or point to a file, then click **VERIFICAR E ADICIONAR**.

The program:

1. validates each key and derives every possible address — P2PKH, P2SH-P2WPKH, P2WPKH and P2TR, including HD derivation (BIP-32/44/49/84/86);
2. writes the approved ones to `chaves_movimentadas.txt`;
3. writes the rejected ones to `chaves_filtradas.txt`, with the reason;
4. reloads the monitor **immediately** — the address counter rises within seconds.

**A single key can produce up to 8 addresses** (compressed, uncompressed and the HD derivations). It is normal to see 11 keys turn into 47 addresses.

### How the sweep works

The monitor subscribes each address on the Electrum server (`blockchain.scripthash.subscribe`). When an address receives any value, the server notifies immediately: the program calculates the fee, builds the transaction signed with that address's private key, broadcasts it to the mempool, and logs it to `loot/sweeps.jsonl`.

Built-in safety rules, configurable in `config.json`:

| parameter | default | meaning |
|---|---|---|
| `min_sweep_sats` | `1000` | below this the fee is not worth it, no sweep |
| `max_fee_pct` | `12` | fee can never exceed this percentage of the received value |
| `dust_limit` | `546` | Bitcoin dust limit |
| `auto_broadcast` | `true` | broadcasts automatically; `false` only builds and logs |
| `poll_interval_s` | `45` | interval for checking missed events |

### Closing or minimizing

The window **X** always asks:

- **MINIMIZAR** — the window goes to the tray and **monitoring continues**;
- **FECHAR** — closes the application and **stops monitoring**.

If a key is loaded, a red warning appears: *ao fechar o aplicativo sua chave para de ser monitorada* (closing the application stops monitoring your key).

---

## BTC EXTRACT

Scans files and directories for private keys.

```
ORIGEM    [ C:\path\file.txt or folder ]
LOTE      2000        JANELAS 600        PAUSAS 10
exportar  [ com histórico ▾ ]
☑ verificar      ☑ gravar no monitor
```

| field | what it does |
|---|---|
| **ORIGEM** | `.txt`/`.dat` file or folder; accepts recursive scans |
| **LOTE** | how many candidates are processed per round |
| **JANELAS** | how many read windows before a pause |
| **PAUSAS** | seconds of rest between windows — prevents freezing the machine |
| **com histórico** | exports only keys with activity within the filter period |
| **verificar** | checks each key against the network before exporting |
| **gravar no monitor** | feeds approved keys straight into the BTC WATCH list |

Output: `chaves_exportadas.txt` with address, type and date of last activity. Keys without history go to `chaves_filtradas.txt`.

The extractor **never** prints the private key to the console or the log — only address and metadata. The key exists only in the output file.

---

## BTC CRACK

Bitcoin Core wallet triage.

1. Select the `wallet.dat` (or a folder with several);
2. the program extracts the `mkey` and identifies whether the wallet is password-protected;
3. choose the method: dictionary, mask or rules;
4. with an NVIDIA GPU installed, cracking is hardware-accelerated — about **900 thousand attempts per second** on an RTX 4050; without a GPU, about 2 thousand per second.

Per-wallet result: balance, transaction history, last activity and password status.

> Use only on wallets you own. The tool does not bypass wallet encryption — it tests passwords, which only makes sense on a backup that is yours.

---

## Configuration

Every option lives in `config.json`, in the executable's folder. Edit and reopen the program.

### Test network

> Available from **2.5.0** onward (in preparation). In 2.4.3 the application runs on mainnet only.

To prove the money path **without risking a single sat**:

```json
"rede": "testnet"
```

In this mode the application:

- connects only to testnet Electrum servers;
- derives testnet addresses (`m…`, `n…`, `2…`, `tb1…`) and testnet WIFs;
- uses separate files (`chaves_testnet.txt`, `loot/state_testnet.json`), never touching the real list;
- the destination must also be a testnet address.

Test coins are free from public faucets. Once the full cycle works on testnet — receive, detect, sign, broadcast — the same code runs on mainnet.

### Destination

```json
"destination": "bc1q..."
```

Every swept value goes to this address. Check it before leaving the app running: the sweep is automatic and immediate.

---

## Security and privacy

- The sweep history (`loot/sweeps.jsonl`) records address, value and txid — never key material.
- Communication with the Bitcoin network uses the same public `scripthash` values any wallet queries to check a balance.
- License validation sends the server the license key, the machine identifier and the application version.
- There is no tracking of browsing, system history or personal files.

---

## Security analysis — false positive

The executable was submitted to **Hybrid Analysis** (CrowdStrike Falcon sandbox):

| | |
|---|---|
| report | https://hybrid-analysis.com/sample/568222e09a9e4c2f6295dba1693942ffcd215025a25d406821ac58f60c44ba9e |
| sample | earlier build (2.0.x) — SHA-256 `568222e0…c44ba9e` |
| automated verdict | **malicious**, 80/100, family `Win/malicious_confidence_70%` |

**It is a false positive.** The report itself shows why:

1. **The only behavioral indicator flagged as malicious** was *"wrote data to a remote process `C:\BTC-Watch.exe`"* (MITRE T1055). That is normal behavior for an executable that unpacks itself into a child process at startup: the "remote process" is itself, at the same path — not injection into another program.
2. The other **205 indicators are "informative"**, not malicious: references to GUI, compression and network APIs — libraries common to any desktop application.
3. No indicators of: C2 connections, registry persistence, installed services, file encryption, keylogging or data sent to unknown servers.

The SHA-256 of every published binary is in `SHA256SUMS`, in the same release. If your antivirus flags it, compare the hash: if it matches the published one, it is our binary and the same packer heuristic applies.

---

## FAQ

**My antivirus flagged the file.**
Executables without a commercial certificate are sometimes flagged by heuristics. Check the SHA-256 published in the release; if it matches, it is our binary. You may also submit it to VirusTotal for your own verification.

**Can I use it on another machine?**
Each license covers a limited number of machines. Changing computers consumes an activation; if you run out, it must be released in the panel.

**Does it work offline?**
Monitoring depends on Electrum servers — without a network, there is no detection. The license is also validated online periodically.

**What happens if I close the laptop?**
Monitoring stops with the program. On reopening, the state is re-read and addresses are subscribed again.

**Does it send my files to any server?**
No. The application queries the Bitcoin network to check addresses and validates the license — nothing else leaves your machine.

---

## Version

| | |
|---|---|
| version | **2.4.3** |
| build | 2026-11-29 |
| platform | Windows 10/11 x64 |
| usage license | commercial, per machine |

Changes per version: see `CHANGELOG.md`.

---

## Support and donation

Questions, activation problems or license resend: reply on the channel where you received the key.

If the tool was useful to you:

```
bc1qv65v7vvh7yef2ku7fnt04y0v6ektuk4rqtn2qf
```

---

*BTC Tools · licensed personal and commercial use · unauthorized redistribution prohibited.*
