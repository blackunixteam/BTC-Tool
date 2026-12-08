# BTC Tools

Local tools for Bitcoin key monitoring and extraction, running over the Electrum protocol.

| Tool | File | What it does |
|---|---|---|
| **BTC WATCH** | `btc-watch/BTC-Watch.exe` | monitors keys in real time and forwards incoming funds to the configured destination |
| **BTC EXTRACT** | `btc-extract/BTC-Extract.exe` | scans `.txt`, `.dat` and whole directories, filters keys by history and hands them to the monitor |
| **BTC CRACK** | `btc-crack/BTC-Crack.exe` | triages Bitcoin Core `wallet.dat` files: mkey/PBKDF2, hashcat 11300, trust verdict |
| **BTC PUZZLE** | `btc-puzzle/` | sweep of key ranges |

All tools share one tray icon with Show / Minimize / Close for each open tool.

Current version: see [CHANGELOG.md](CHANGELOG.md) and the [releases page](https://github.com/blackunixteam/BTC-Tool/releases/latest).

Portuguese version: [README.pt-BR.md](README.pt-BR.md)

## Running

Each executable lives **next to its own data**:

```
btc-watch/
    BTC-Watch.exe      <- the program
    secp_engine.dll    <- native engine (optional, ~1.6x faster)
    icon.ico
    config.json        <- destination, keys file, filters
    chaves_movimentadas.txt
    loot/runtime.log
```

Moving the `.exe` alone to another folder breaks the configuration: every path
is resolved relative to the executable.

```bash
btc-watch/BTC-Watch.exe
btc-extract/BTC-Extract.exe
```

## Configuration (`btc-watch/config.json`)

| Field | Meaning |
|---|---|
| `destination` | address that receives the funds |
| `keys_file` | file with the keys (WIF or hex) |
| `filter_recent_days` | recency window of the admission filter |
| `subscribe_connections` | simultaneous Electrum connections (6 is the safe value) |
| `ban_after_fails` | failures before dropping a server for the session |

**The admission filter is mandatory.** A key with no history inside the window
never reaches the monitor.

## Language

The interface starts in **English (en-US)**; Portuguese (pt-BR) is available
from the language selector on the first run and in the watch window.

## Build

```bash
bash build-exe.sh                       # packages the executables
powershell -File sign/sign-exe.ps1      # code signing
```

Requirements and details: [docs/BUILD.md](docs/BUILD.md).

## Native engine

`secp-engine` (C, in `../secp-engine`) derives public keys and addresses.
`secp_native.py` loads the DLL through ctypes; without it everything still
works in pure Python. The startup log says which one is in use:

```
[ok] engine: C secp-engine 0.2.0 (E:\...\secp_engine.dll)
```

## Documentation

| Document | Content |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | how the tools talk to each other |
| [docs/BUILD.md](docs/BUILD.md) | packaging and signing |
| [docs/RELEASE.md](docs/RELEASE.md) | version process |
| [docs/SECURITY.md](docs/SECURITY.md) | private key handling |

## Operational notice

Key files carry material that controls funds. They are listed in `.gitignore`
and must never be committed, uploaded or pasted into a conversation.
See [docs/SECURITY.md](docs/SECURITY.md).

---

## Community

Telegram group — support, release notes and activation help:

https://t.me/+TTasGPDjS4FhZDMx

---

