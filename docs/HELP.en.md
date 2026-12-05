# HELP — every label in BTC TOOLS

This file explains **each label** shown by the three tools (BTC WATCH,
BTC EXTRACT and BTC CRACK): what it displays, where the number comes from, and
what it means when a word appears instead of a value.

Portuguese version: [AJUDA.md](AJUDA.md)

---

## 1. Top bar (shared by all five screens)

| Label | Meaning |
|---|---|
| `₿ BTC WATCH` / `₿ BTC EXTRACT` / `₿ BTC CRACK` | tool currently open. One window hosts all three: WATCH is the monitor, EXTRACT pulls keys out of files, CRACK triages `wallet.dat`. |
| `parado` · `rodando` · `pausado` · `lendo` · `concluido` · `parando...` · `pronto` · `executando...` · `iniciando` | **state of the running job**, not of the licence. `parado` = idle; `rodando` = active; `pausado` = stopped by you and resumable; `concluido` = queue finished. |
| `✕` | closes the window. If a job is running the app asks for confirmation. |
| `SOBRE` | executable version, licence key and remaining days. |
| `sempre no topo` | keeps the window above others. |

---

## 2. BTC WATCH — counter panel

| Label | Meaning |
|---|---|
| `CHAVES` | how many keys are loaded in the monitor (one line of WIF/hex = one key). |
| `ENDEREÇOS` | how many addresses those keys produce. One key yields up to 3: `1…` (P2PKH), `3…` (P2SH-P2WPKH) and `bc1q…` (P2WPKH). |
| `SUBSCRITOS` | addresses the Electrum server notifies when they change (`blockchain.scripthash.subscribe`). This is what makes the monitor react in seconds instead of polling. |
| `HITS` | keys that showed balance at some point since the app started. A hit is not a payout: sending depends on fee, dust limit and the destination. |
| `COM SALDO` | among the hits, how many have balance **right now**. |
| `SALDO TOTAL` | sum in BTC of the balance across monitored keys. |
| `ENVIADO` / `enviadas` | how many transactions (and how much) the app already broadcast. |
| `RECEBIDAS` | incoming movements seen on monitored addresses. |
| `MOVIMENTAÇÕES` | total events (in/out) detected since the app started. |
| `online` · `offline` · `● caiu` | Electrum connection state. `● caiu` = the server answered and then dropped; the app fails over to another server by itself. |
| `0 encontradas / 0 enviadas` | summary of the last scan cycle. |
| `nenhuma movimentacao registrada ainda` | no event seen on the monitored addresses yet. |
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
| `TESTE DE ADMISSÃO (obrigatório antes de adicionar)` | before monitoring, the app checks whether the address has any usage. |
| `sem filtro — chave limpa (aceita sem histórico)` | the key never transacted; accepted anyway. |
| `qualquer histórico de transação` | accept keys with any past movement. |
| `histórico recente (padrão do monitor)` | only keys with movement inside the chosen day window. |
| `janela (dias) para RECENTE:` | how many days count as “recent”. |
| `com saldo` | only keys with balance right now. |
| `vazio` | accept anything without checking. |
| `valido para <endereço>` · `endereco invalido` · `este endereco nao pertence a <chave>` | admission result: the key does or does not produce the expected address. |
| `DESCOBERTO` | key found by discover, not yet monitored. |

### Keys and destination

| Label | Meaning |
|---|---|
| `RECHECK` | re-evaluates every monitored key on screen; no proven date leaves the list. |
| `EXPORTAR CHAVES` / `EXPORT KEYS` | writes `chaves_monitoradas_YYYYMMDD_HHMM.txt` (address,WIF) as a backup. |
| `+ CARREGAR CHAVES` / `CARREGAR CHAVES` | loads a `.txt` with one key per line (WIF or hex). |
| `COLE AS CHAVES (uma por linha, WIF ou hex)` | manual input. Never use on a shared machine. |
| `ADICIONAR CHAVES` / `VERIFICAR E ADICIONAR` | runs the admission test and only then adds. |
| `DESTINO` | address that receives the automatic send. |
| `PUSH` | forces an immediate send of the balance of hit keys. |
| `LOOT` | opens the results folder (keys with balance, transactions, logs). |
| `ao fechar o aplicativo sua chave para de ser monitorada` | warning: monitoring only exists while the window is open. |
| `o monitoramento continua se você minimizar` | minimising to the tray does **not** stop it. |
| `minimizar no tray` / `iniciar com o Windows` | convenience options; they do not change monitoring. |
| `Pausar` / `Retomar` / `Recarregar` | control the scan cycle without dropping loaded keys. |

---

## 3. BTC EXTRACT — key extraction from files

| Label | Meaning |
|---|---|
| `ORIGEM` | folder or file to read keys from (`.txt`, `.dat`, logs, memory). |
| `SAIDA` | output folder (valid, with balance, with history). |
| `Arquivo de chaves` | single input file, as an alternative to a folder. |
| `Diretorio para varrer` | recursive folder scan. |
| `wallet.dat` | include Bitcoin Core wallets in the scan (same engine as CRACK). |
| `DA MEMÓRIA` | attempt to extract keys from running processes. |
| `CHAVES VÁLIDAS` | keys that passed validation (correct WIF/checksum). |
| `INVÁLIDAS` | not a valid key (truncated line, bad hex, broken base58). |
| `COM SALDO` / `COM HISTÓRICO` | how many valid keys have balance now / ever moved. |
| `EXPORTADAS` | how many were written to the output files. |
| `RESULTADO POR CHAVE` | detail table: `chave (inicio…fim)`, `end.`, `saldo`, `hist.`, `janela(s)`, `estado`. |
| `lote` / `pausa(s)` | keys per round and the pause between rounds (protects the server). |
| `gravar no monitor` | sends found keys straight to BTC WATCH. |
| `exportar` | writes the table to a file. |

---

## 4. BTC CRACK — Bitcoin Core wallet triage

| Label | Meaning |
|---|---|
| `PASTA` | folder containing the `wallet.dat` files. |
| `TRIAR` | for each wallet: read the header, pull the **public keys** (stored in clear), derive addresses and check the balance. No password needed. |
| `DIAGNOSTICAR` | says whether the file is a valid Bitcoin Core Berkeley DB wallet, and why. |
| `QUEBRAR SENHA` (cracks the SELECTED row) | writes the hash in **hashcat mode 11300** format and runs hashcat with the wordlist you pick. Without hashcat installed it prints the ready command. |
| `ARQUIVO` / `CARTEIRAS` / `CHAVES` | file name, wallets read, and how many encrypted private keys each holds. |
| `ITER` | password hash iterations stored in the file. Higher is slower to crack: 83,000 ≈ 8k tries/s on an RTX 4050; 306,000 ≈ 2k/s. |
| `C/HIST` | addresses in that wallet that **ever** moved. |
| `BTC` | current balance of that wallet's addresses. |
| `COM SALDO` | wallets with balance above zero. |

### VEREDITO column

| Verdict | Meaning |
|---|---|
| `COM SALDO` | has balance now — the only result that matters. |
| `com historico` | **had** movement in the past and is empty today. Very common in old wallets: “with history” and 0 BTC. |
| `vazia` | none of the addresses ever transacted. |
| `so leitura` | wallet read without querying the network (offline mode). |
| `sem mkey` | the wallet is **not encrypted**: private keys can be read directly, no password. |
| `nao-BDB` | not a Bitcoin Core Berkeley DB wallet (junk, SQLite, another format). |
| `rede falhou` | addresses exist but no Electrum server answered; retry later. |
| `sem endereco` | could not derive an address (corrupt file or missing public key). |

### Telegram — now in the BTC SCRAPPER window

| Label | Meaning |
|---|---|
| `TELEGRAM` / `CHAT` | channel or group to download from (`@channel`, `t.me/...` link or numeric id). |
| `TÓPICO` | **forum** groups only (groups with topics). In a plain channel or group leave it **empty** — the tool downloads the whole **Files** tab, which every channel has. |
| `+ fórum` | shows/hides the topic field. |
| `DESTINO` | folder where downloads land. |
| `EXT` | wanted extensions (`dat, txt`); empty = everything. |
| `API ID` / `API HASH` | credentials of **your account** from `my.telegram.org` → API development tools. |
| `SESSÃO` | an already-authorised `.session` file (created once, e.g. with `tgfiles`). Copy it next to the `.exe`. |
| `BAIXAR` / `LISTAR` | download the Files tab / list what exists without downloading. |
| `?` | step-by-step on how to obtain API ID, hash and session. |
| `aplicar a todos (lembrar a escolha)` | on a file conflict: Overwrite, Rename or Skip — applied to the following ones too. |

---

## 5. BTC VARRE — range scan

| Label | What it is |
|---|---|
| `INICIAR` / `PARAR` | start/pause the key range scan. |
| `modo` | `random`, `sequential (from the start)` or `continuous`. |
| `electrum (40 servidores)` | uses the Electrum server list to check balances. Unchecked = batched blockchain.info lookup. |
| `só com histórico` | only keys that already had movement. |
| orange bar | scan progress (theme colour). |
| `hits_varredura.txt` | file with the keys that hit (next to the exe). |

---

## 6. BTC SCRAPPER — Telegram files

Separate window (**SCRAPPER** button in the watch). The whole Telegram part left CRACK.

| Label | What it is |
|---|---|
| `CHAT` | channel or group to download from (`@channel`, `t.me/...` link or numeric id). |
| `TÓPICO` | forum groups only; leave empty for a normal channel. |
| `+ fórum` | shows/hides the topic field. |
| `DESTINO` | folder where downloads are saved. |
| `EXT` | wanted extensions (`dat, txt`); empty = everything. |
| `API ID` / `API HASH` | your own account credentials at `my.telegram.org` → API development tools. |
| `SESSÃO` | an authorised `.session` file. Copy it next to the `.exe`. |
| `BAIXAR` / `LISTAR` | download the Files tab / list it without downloading. |
| `PARAR` | stops the running download. |
| `SALVAR` | stores chat, destination, ext and credentials in `config.json`. |
| `?` | step-by-step for API ID, hash and session. |

---

## 7. Licence

| Text | Meaning |
|---|---|
| `D-XXXX-XXXX-XXXX` | key format. Created in the operator panel and bound to one or more tools. |
| `ativa` | valid licence, within its term. |
| `expirada` | past the expiry date. The renewal window opens with plans and a payment QR. |
| `revogada` | blocked by the operator (refund, misuse, licence swap). |
| `hwid` | machine fingerprint. Each licence allows N machines; when the limit is reached the next machine is refused with a notice. |
| `lifetime` | lifetime license (999 days or more): never expires, never decreases. |
| `dias restantes` | days until expiry, counted by the server, not the local clock. |
| `versão desatualizada` | the executable is older than the required minimum; the notice carries the current release link. |

---

## 8. Recurring questions

**It says “com historico” and 0 BTC. Did I get anything?**
No. “With history” means the addresses **had** balance and were emptied at some
point. Only `COM SALDO` / `BTC` represent money.

**The fee shows `auto`. Is that safe?**
Yes, it is the recommended mode. `auto` asks the server for an estimate and still
applies a 1 sat/vB floor, a 400 sat/vB ceiling and a 12%-of-value cap. For small
amounts it deliberately drops to 1–2 sat/vB, otherwise the send would eat the key.

**Encrypted wallet: do I need the password to see the balance?**
No. Public keys live in clear inside the file, so triage derives the addresses
and queries the network without the password. The password is only needed to
**spend** (sign) — that is where `QUEBRAR SENHA` and hashcat come in.

**Is cracking the password worth it?**
Only if there is balance. Rule of thumb: run `TRIAR` first; if the verdict is
`com historico` or `vazia`, the password returns nothing.

**Does the tool store my keys anywhere?**
Only in the `LOOT` folder on your machine, and only when you export. Nothing
leaves to any server: queries go to public Electrum servers, which see addresses
and never private keys.

---

## 9. Quick glossary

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
