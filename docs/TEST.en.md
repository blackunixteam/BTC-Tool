# BTC-TEST — reference

Bench tool shipped inside `BTC-Watch.exe`. It converts key formats, checks addresses
and keys against the chain, runs batches and decodes transactions. It is **read-only**:
it never touches the monitor files, never writes keys to disk and never signs or
broadcasts anything.

Open it from the Watch window: button **TEST** in the tools row (same executable,
mode `--test`, tray entry `BTC-Tools - Test`).

---

## 1. Converter

One input, every format that makes sense.

**Input** (type is detected automatically):

| input | detected as | what you get |
|---|---|---|
| 64 hex chars | `hex` | WIF (compressed and uncompressed), pubkeys, hash160, P2PKH, P2WPKH, P2SH-P2WPKH, P2TR |
| `5…` / `K…` / `L…` WIF | `wif` | hex, pubkeys, hash160, addresses, compressed flag |
| address (`1…`, `3…`, `bc1q…`, `bc1p…`) | `endereco` | type, network, `scriptPubKey`, `scripthash`, witness program |
| `S…` minikey | `minikey` | the minikey plus the note that it still needs the SHA256 + 0x01 step |
| `xprv` / `xpub` | `xprv`/`xpub` | addresses on `m/44'/0'/0'/0/0`, `m/49'/…`, `m/84'/…`, `m/86'/…` |
| 12+ words | `mnemonic` | BIP-39 seed |

**Options**: `auto` (uses the form the WIF declares), `compressed`, `uncompressed`.
The choice changes which address set is shown for a private key.

`Copy value` copies the selected row. Nothing leaves the machine; the whole tab works
offline.

---

## 2. Lookup

Type an address or a WIF and press `Check`.

| column | meaning |
|---|---|
| form | `address`, or `compressed` / `uncompressed` when the input is a WIF |
| address | the address itself |
| txs | number of transactions seen on that address |
| balance (sats) | confirmed balance in satoshis |
| last move | date of the most recent transaction |
| days | days since that date |
| status | `ACEITA` (≤ 365 days), `RECUSADA_ANTIGA` (> 365 days), `SEM_HISTORICO` |

For a WIF the tool shows **both forms** of the same private key and marks the one the
WIF declares as `(declared)`. That is the form that decides the verdict everywhere in
the suite — a key stored as `5…` is never credited with movement that only exists on the
compressed-key SegWit address.

Data source is printed at the top: `via Electrum (host:port)`. If no server answers, the
row says `no answer` and status is never reported as zero balance.

---

## 3. Batch

Paste a list (one item per line) or `Load file` (`.txt` / `.csv`, `#` starts a comment).
`Run batch` queries every item in parallel.

| column | meaning |
|---|---|
| item | the input as given (keys are shown truncated) |
| type | `wif`, `address` or the detected type |
| txs / balance | summed over the addresses of that item |
| last move / days / status | same rule as Lookup |

`Export CSV` writes `item,type,txs,balance_sats,last_move,days,status`.
Private keys are **only** written when the checkbox `Include private keys in export` is
ticked.

---

## 4. Transaction

Paste a `txid` and press `Fetch`.

Header: confirmations, block date, fee in BTC, virtual size.
Table: every input (`in #n`) and output (`out #n`) with address and value in satoshis.

---

## 5. Tools

| button | result |
|---|---|
| `SAT -> BTC` | satoshis to BTC with 8 decimals |
| `BTC -> SAT` | BTC to satoshis |
| `Double SHA256` | double SHA-256 of the hex input |
| `Script -> asm` | decodes a `scriptPubKey` into opcodes |
| `Address -> scripthash` | Electrum scripthash of an address |

---

## Safety and limits

- private keys are never written to a log, a report or stdout — the export of keys is an
  explicit action inside Batch;
- the tool does not modify `chaves_filtradas.txt`, `chaves_movimentadas.txt` or the
  rejected-key memo;
- mainnet only; no signing, no broadcasting, no address generation for third parties;
- licence validation uses the same key as the rest of the suite (fail-closed: without the
  server the tool does not open);
- no answer from any server is reported as *not verified*, never as zero balance.

## What is tested on every build

`_testes_test.py` runs inside the build checklist:

- type detection for hex, WIF (both forms), address, empty input;
- known vectors from `priv = 1`: WIF compressed/uncompressed, hash160, P2PKH, P2WPKH;
- round trip WIF → hex → WIF and the compressed flag;
- `scriptPubKey` and `scripthash` of a known address;
- sat/BTC conversions, double SHA-256, script disassembly;
- `--online`: one known address and one known key queried against the chain, both forms
  covered, verdict computed from the declared form.

Window, icon, tray entry and palette are checked by the delivery checklist
(`verificar_janelas.py`, `verificar_entrega.py`).
