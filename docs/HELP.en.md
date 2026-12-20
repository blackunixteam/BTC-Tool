# HELP — every label in BTC TOOLS

This file explains **each label** shown by the three tools (BTC WATCH,
BTC EXTRACT and BTC CRACK): what it displays, where the number comes from, and
what it means when a word appears instead of a value.

Portuguese version: [AJUDA.md](AJUDA.md)

---

## 1. Top bar (shared by all six screens)

| Label | Meaning |
|---|---|
| `₿ BTC WATCH` / `₿ BTC EXTRACT` / `₿ BTC CRACK` | tool currently open. One window hosts all three: WATCH is the monitor, EXTRACT pulls keys out of files, CRACK triages `wallet.dat`. |
| `stopped` · `running` · `paused` · `reading` · `done` · `stopping...` · `ready` · `running...` · `starting` | **state of the running job**, not of the licence. `stopped` = idle; `running` = active; `paused` = stopped by you and resumable; `done` = queue finished. |
| `✕` | closes the window. If a job is running the app asks for confirmation. |
| `ABOUT` | executable version, licence key and remaining days. |
| `always on top` | keeps the window above others. |

---

## 2. BTC WATCH — counter panel

| Label | Meaning |
|---|---|
| `KEYS` | how many keys are loaded in the monitor (one line of WIF/hex = one key). |
| `ADDRESSES` | how many addresses those keys produce. One key yields up to 3: `1…` (P2PKH), `3…` (P2SH-P2WPKH) and `bc1q…` (P2WPKH). |
| `SUBSCRIBED` | addresses the Electrum server notifies when they change (`blockchain.scripthash.subscribe`). This is what makes the monitor react in seconds instead of polling. |
| `HITS` | keys that showed balance at some point since the app started. A hit is not a payout: sending depends on fee, dust limit and the destination. |
| `WITH BALANCE` | among the hits, how many have balance **right now**. |
| `TOTAL BALANCE` | sum in BTC of the balance across monitored keys. |
| `SENT` / `sent` | how many transactions (and how much) the app already broadcast. |
| `RECEIVED` | incoming movements seen on monitored addresses. |
| `ACTIVITY` | total events (in/out) detected since the app started. |
| `online` · `offline` · `● dropped` | Electrum connection state. `● dropped` = the server answered and then dropped; the app fails over to another server by itself. |
| `0 found / 0 sent` | summary of the last scan cycle. |
| `no activity recorded yet` | no event seen on the monitored addresses yet. |
| `REDE:` | network in use: `mainnet` (real money) or `testnet` (test coins). |

### The fee label and the famous `auto`

The `fee` label shows the rate in **sat/vB** (satoshis per vbyte) used for the
outgoing transaction. When it reads **`auto`** it means:

> no fixed rate is configured, so the app **asks the Electrum server for an
> estimate** at the moment it sends.

How `auto` decides, in order:

1. **Server estimate** — `estimatefee` targeting ~2 blocks (about 20 minutes).
   That is the current market rate.
2. **Floor and ceiling** — never below 1 sat/vB (network relay minimum, plus the
   server's `relay fee`) and never above 400 sat/vB.
3. **Value bands**, so the fee never eats the balance:
   - key worth **less than 10,000 sats**: rate capped at **1 sat/vB**;
   - key worth **less than 25,000 sats**: rate capped at **2 sat/vB**.
4. **Percentage ceiling** — if the computed rate costs more than **12% of the
   key's value**, it is reduced to that limit.
5. If no rate is viable (the amount cannot pay for the transaction), the log
   shows `inviavel: <sats> sats - fee <n> sats` and **nothing is broadcast**.

To pin a rate instead of `auto`, set `fee_rate_source` to `fixed` and
`fee_rate_sat_vb` to the desired number; the label then shows that number rather
than `auto`.

> Why not always pay the market rate? Because an 8,000 sats hit at 20 sat/vB
> loses 30% or more on the way. The rule is: small value, minimum rate; large
> value, market rate.

### Admission filters (what gets monitored)

| Label | Meaning |
|---|---|
| `ADMISSION TEST (required before adding)` | before monitoring, the app checks whether the address has any usage. |
| `no filter — clean key (accepts without history)` | the key never transacted; accepted anyway. |
| `any transaction history` | accept keys with any past movement. |
| `recent history (monitor default)` | only keys with movement inside the chosen day window. |
| `window (days) for RECENT:` | how many days count as “recent”. |
| `with balance` | only keys with balance right now. |
| `empty` | accept anything without checking. |
| `valid for <address>` · `invalid address` · `this address does not belong to <key>` | admission result: the key does or does not produce the expected address. |
| `DISCOVERED` | key found by discover, not yet monitored. |

### Keys and destination

| Label | Meaning |
|---|---|
| `RECHECK` | re-evaluates every monitored key on screen; no proven date leaves the list. |
| `EXPORT KEYS` | writes `chaves_monitoradas_YYYYMMDD_HHMM.txt` (address,WIF) as a backup. |
| `+ LOAD KEYS` / `LOAD KEYS` | loads a `.txt` with one key per line (WIF or hex). |
| `PASTE THE KEYS (one per line, WIF or hex)` | manual input. Never use on a shared machine. |
| `ADD KEYS` / `VERIFY AND ADD` | runs the admission test and only then adds. |
| `DESTINATION` | address that receives the automatic send. |
| `PUSH` | forces an immediate send of the balance of hit keys. |
| `LOOT` | opens `%LOCALAPPDATA%\BTCTools\loot` (engine log, `sweeps.jsonl`, `servers_in_use.json`). |
| `closing the application stops monitoring your key` | warning: monitoring only exists while the window is open. |
| `monitoring continues if you minimise` | minimising to the tray does **not** stop it. |
| `minimize to tray` / `start with Windows` | convenience options; they do not change monitoring. |
| `Pausar` / `Retomar` / `Recarregar` | control the scan cycle without dropping loaded keys. |

---

## 3. BTC EXTRACT — key extraction from files

| Label | Meaning |
|---|---|
| `SOURCE` | folder or file to read keys from (`.txt`, `.dat`, logs, memory). |
| `EXIT` | output folder (valid, with balance, with history). |
| `Key file` | single input file, as an alternative to a folder. |
| `Directory to scan` | recursive folder scan. |
| `wallet.dat` | include Bitcoin Core wallets in the scan (same engine as CRACK). |
| `FROM MEMORY` | attempt to extract keys from running processes. |
| `VALID KEYS` | keys that passed validation (correct WIF/checksum). |
| `INVALID` | not a valid key (truncated line, bad hex, broken base58). |
| `WITH BALANCE` / `WITH HISTORY` | how many valid keys have balance now / ever moved. |
| `EXPORTED` | how many were written to the output files. |
| `RESULT PER KEY` | detail table: `key (start…end)`, `addr.`, `balance`, `hist.`, `window(s)`, `status`. |
| `batch` / `pause(s)` | keys per round and the pause between rounds (protects the server). |
| `save to monitor` | sends found keys straight to BTC WATCH. |
| `export` | writes the table to a file. |

---

## 4. BTC CRACK — Bitcoin Core wallet triage

| Label | Meaning |
|---|---|
| `FOLDER` | folder containing the `wallet.dat` files. |
| `TRIAGE` | for each wallet: read the header, pull the **public keys** (stored in clear), derive addresses and check the balance. No password needed. |
| `DIAGNOSE` | says whether the file is a valid Bitcoin Core Berkeley DB wallet, and why. |
| `CRACK PASSWORD` (cracks the SELECTED row) | writes the hash in **hashcat mode 11300** format and runs hashcat with the wordlist you pick. Without hashcat installed it prints the ready command. |
| `FILE` / `WALLETS` / `KEYS` | file name, wallets read, and how many encrypted private keys each holds. |
| `ITER` | password hash iterations stored in the file. Higher is slower to crack: 83,000 ≈ 8k tries/s on an RTX 4050; 306,000 ≈ 2k/s. |
| `C/HIST` | addresses in that wallet that **ever** moved. |
| `BTC` | current balance of that wallet's addresses. |
| `WITH BALANCE` | wallets with balance above zero. |

### VEREDITO column

| Verdict | Meaning |
|---|---|
| `WITH BALANCE` | has balance now — the only result that matters. |
| `with history` | **had** movement in the past and is empty today. Very common in old wallets: “with history” and 0 BTC. |
| `empty` | none of the addresses ever transacted. |
| `read only` | wallet read without querying the network (offline mode). |
| `no mkey` | the wallet is **not encrypted**: private keys can be read directly, no password. |
| `not BDB` | not a Bitcoin Core Berkeley DB wallet (junk, SQLite, another format). |
| `network failed` | addresses exist but no Electrum server answered; retry later. |
| `no address` | could not derive an address (corrupt file or missing public key). |

---|---|
| `TELEGRAM` / `CHAT` | channel or group to download from (`@channel`, `t.me/...` link or numeric id). |
| `TOPIC` | **forum** groups only (groups with topics). In a plain channel or group leave it **empty** — the tool downloads the whole **Files** tab, which every channel has. |
| `+ forum` | shows/hides the topic field. |
| `DESTINATION` | folder where downloads land. |
| `EXT` | wanted extensions (`dat, txt`); empty = everything. |
| `API ID` / `API HASH` | credentials of **your account** from `my.telegram.org` → API development tools. |
| `SESSION` | an already-authorised `.session` file (created once, e.g. with `tgfiles`). Copy it next to the `.exe`. |
| `DOWNLOAD` / `LIST` | download the Files tab / list what exists without downloading. |
| `?` | step-by-step on how to obtain API ID, hash and session. |
| `apply to all (remember the choice)` | on a file conflict: Overwrite, Rename or Skip — applied to the following ones too. |

---

## 5. BTC VARRE — range scan

| Label | What it is |
|---|---|
| `START` / `STOP` | start/pause the key range scan. |
| `modo` | `random`, `sequential (from the start)` or `continuous`. |
| `electrum (40 servers)` | uses the Electrum server list to check balances. Unchecked = batched blockchain.info lookup. |
| `with history only` | only keys that already had movement. |
| orange bar | scan progress (theme colour). |
| `hits_varredura.txt` | file with the keys that hit (next to the exe). |

---

## 6. BTC SCRAPPER — Telegram files

Separate window (**SCRAPPER** button in the watch). The whole Telegram part left CRACK.

| Label | What it is |
|---|---|
| `CHAT` | channel or group to download from (`@channel`, `t.me/...` link or numeric id). |
| `TOPIC` | forum groups only; leave empty for a normal channel. |
| `+ forum` | shows/hides the topic field. |
| `DESTINATION` | folder where downloads are saved. |
| `EXT` | wanted extensions (`dat, txt`); empty = everything. |
| `API ID` / `API HASH` | your own account credentials at `my.telegram.org` → API development tools. |
| `SESSION` | an authorised `.session` file. Copy it next to the `.exe`. |
| `DOWNLOAD` / `LIST` | download the Files tab / list it without downloading. |
| `STOP` | stops the running download. |
| `SAVE` | stores chat, destination, ext and credentials in `config.json`. |
| `?` | step-by-step for API ID, hash and session. |

---

## 7. BTC TEST — bench and lookups

Five tabs, all read-only unless you press the action button.

| Tab | What it does |
|---|---|
| `CONVERTER` | private key (WIF or hex) to every address form: p2pkh compressed and uncompressed, p2sh-p2wpkh, p2wpkh, p2tr |
| `LOOKUP` | balance and history for an address or a key, straight from the network |
| `BATCH` | many keys at once, with the same admission filter used by the extractor |
| `TRANSACTION` | decodes a raw transaction: inputs, outputs, values |
| `TOOLS` | the small utilities that do not belong to a screen |

A failed query is reported as a failed query, never as an empty result.

## 8. Licence

| Text | Meaning |
|---|---|
| `D-XXXX-XXXX-XXXX` | key format. Created in the operator panel and bound to one or more tools. |
| `ativa` | valid licence, within its term. |
| `expirada` | past the expiry date. The renewal window opens with plans and a payment QR. |
| `revogada` | blocked by the operator (refund, misuse, licence swap). |
| `hwid` | machine fingerprint. Each licence allows N machines; when the limit is reached the next machine is refused with a notice. |
| `lifetime` | lifetime license (999 days or more): never expires, never decreases. |
| `dias restantes` | days until expiry, counted by the server, not the local clock. |
| `outdated version` | the executable is older than the required minimum; the notice carries the current release link. |

---

## 9. Recurring questions

**It says “com historico” and 0 BTC. Did I get anything?**
No. “With history” means the addresses **had** balance and were emptied at some
point. Only `WITH BALANCE` / `BTC` represent money.

**The fee shows `auto`. Is that safe?**
Yes, it is the recommended mode. `auto` asks the server for an estimate and still
applies a 1 sat/vB floor, a 400 sat/vB ceiling and a 12%-of-value cap. For small
amounts it deliberately drops to 1–2 sat/vB, otherwise the send would eat the key.

**Encrypted wallet: do I need the password to see the balance?**
No. Public keys live in clear inside the file, so triage derives the addresses
and queries the network without the password. The password is only needed to
**spend** (sign) — that is where `CRACK PASSWORD` and hashcat come in.

**Is cracking the password worth it?**
Only if there is balance. Rule of thumb: run `TRIAGE` first; if the verdict is
`with history` or `empty`, the password returns nothing.

**Does the tool store my keys anywhere?**
Only in the `LOOT` folder on your machine, and only when you export. Nothing
leaves to any server: queries go to public Electrum servers, which see addresses
and never private keys.

---

## 10. Quick glossary

| Term | Meaning |
|---|---|
| **sat** | satoshi: 1 BTC = 100,000,000 sats. |
| **sat/vB** | fee unit: satoshis per vbyte of the transaction. |
| **vbyte** | virtual byte; transaction size that determines the fee. |
| **dust limit** | below ~546 sats an output counts as dust and the network rejects it. |
| **scripthash** | address identifier used by the Electrum protocol. |
| **mkey** | `wallet.dat` record holding the encrypted master key and iterations. |
| **ckey** | `wallet.dat` record with the encrypted private key and the public key in clear. |
| **hashcat 11300** | hashcat mode that cracks `wallet.dat` passwords (Bitcoin/Litecoin Core). |
| **P2PKH / P2SH-P2WPKH / P2WPKH** | the three address formats: `1…`, `3…` and `bc1q…`. |
| **hwid** | hardware fingerprint used to bind the licence to the machine. |


## Tray and key filter

- **One icon for the whole suite**, named `BTC-Tools`. It shows up as soon as any tool opens
  and always stays in the visible notification area.
- **Right-click** opens the menu with the tools that are open: `Show`, `Minimize` and `Exit`.
  `Exit` closes the tool right away, without the minimize/close dialog.
- **Minimize to tray** only decides what the X does; it does not control the icon.
- **Recency filter**: every key is listed as `prefix…suffix - address` and the verdict always
  carries the date: `ACCEPTED (last move 2026-11-09 (29d))`.
- **No key is rejected without proof**: rejection requires five independent Electrum servers
  reporting no movement plus a second opinion from an independent source. One server seeing
  movement keeps the key monitored.
- A key with history whose date the servers do not return is **not rejected**: it stays
  monitored and the date is fetched from the transaction itself.
