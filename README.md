# BTC Tools

Local tools for Bitcoin key monitoring and extraction, running over the Electrum protocol.
**One executable, six tools, one tray icon.**

| Tool | Window title | What it does |
|---|---|---|
| **Watch** | `BTC-Tools - Watch` | monitors keys in real time and forwards incoming funds to the configured destination |
| **Extractor** | `BTC-Tools - Extractor` | scans `.txt`, `.dat` and whole directories, filters keys by history or balance and hands them to the monitor |
| **Crack** | `BTC-Tools - Crack` | triages Bitcoin Core `wallet.dat` files: mkey/PBKDF2, hashcat 11300, trust verdict |
| **Puzzle** | `BTC-Tools - Puzzle` | sweep of key ranges |
| **Scrapper** | `BTC-Tools - Scrapper` | downloads files from Telegram channels and groups |
| **Test** | `BTC-Tools - Test` | bench: key/address conversions, balance and history lookup, batches, transaction decoding — see [docs/TEST.en.md](docs/TEST.en.md) |

Current version: **3.5.13** — see [CHANGELOG.md](CHANGELOG.md) and the
[releases page](https://github.com/blackunixteam/BTC-Tool/releases/latest).

Portuguese version: [README.pt-BR.md](README.pt-BR.md)

## Running

Everything lives in **one folder**, next to the executable:

```
BTC-Watch.exe            <- the program (opens all five tools)
secp_engine.dll          <- native engine (optional, ~1.6x faster)
icon.ico
config.json              <- destination, keys file, filters
chaves_movimentadas.txt
servers.json             <- cached server list
loot/runtime.log
```

Moving the `.exe` alone to another folder breaks the configuration: every path
is resolved relative to the executable.

The tools share a single tray icon named **BTC-Tools**; its menu lists only the
tools that are open, each with *Show / Minimize / Close*.

## Configuration (`config.json`)

| Field | Meaning |
|---|---|
| `destination` | address that receives the funds |
| `keys_file` | file with the keys (WIF or hex) |
| `filter_recent_days` | recency window of the admission filter |
| `subscribe_connections` | simultaneous Electrum connections (6 is the safe value) |
| `ban_after_fails` | failures before dropping a server for the session |

**The admission filter is mandatory.** A key with no history inside the window
never reaches the monitor. A query that fails is retried across the whole server
list before any verdict is taken, and a key with history always resolves to a date.

## Language

The interface starts in **English (en-US)**; Portuguese (pt-BR) is available
from the language selector on the first run and in the watch window.

## Documentation

| Document | Content |
|---|---|
| [docs/HELP.en.md](docs/HELP.en.md) | screen-by-screen guide |
| [docs/WORDLIST.md](docs/WORDLIST.md) | wordlist and key formats |

## Operational notice

Key files carry material that controls funds. They are listed in `.gitignore`
and must never be committed, uploaded or pasted into a conversation.

---

## Community

Telegram group — support and release notes:

https://t.me/+TTasGPDjS4FhZDMx
