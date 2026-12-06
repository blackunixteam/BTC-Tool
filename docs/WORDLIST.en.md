# WORDLIST — where the password lists live

**BTC-CRACK** never asks the customer for a list and **never embeds one in the
`.exe`**. The list is a plain text file that sits **next to the executable**,
alongside `config.json`.

## Release layout

```
BTC-Watch.exe
config.json
wordlist.txt      <- password list (plain text)
```

The customer can replace that `wordlist.txt` with any list of their own, or
point to another file with the **WORDLIST** button.

## dict\ folder (testing only, outside dist)

`dict\` is **not** shipped inside `dist-*`. It exists only in the project, so
the operator can test lists without touching the release:

```
btc-tools\
  dict\
    wordlist.txt            <- lista padrão (67.830 senhas)
    wordlist_grande.txt     <- opcional, teste com 5.035.371 senhas
```

## Lookup order (first hit wins)

1. caminho gravado no `config.json` (botão **WORDLIST**);
2. `wordlist.txt` **next to the `.exe`** (the release case);
3. `wordlist.txt` in the `config.json` folder
   (`%LOCALAPPDATA%\BTCTools\wordlist.txt`);
4. `dict\wordlist.txt` and `dict\wordlist_grande.txt`, walking up to 5 levels
   (testing);
5. `%LOCALAPPDATA%\BTCTools\loot\wordlist.txt` (backwards compatibility).

With no list at all: `wordlist: nenhuma encontrada - use o botao WORDLIST`.

## Hardening (the list is data, never code)

Before use the app validates: size between 16 B and 300 MB, no NUL bytes, no
`MZ`/`ELF` header, lines up to 256 bytes. A rejection shows as
`wordlist recusada: <reason>` and cracking never starts.

The build checklist fails on any `shell=True`, `os.system`, `os.popen`, `eval`,
`exec` or wordlist interpolation inside a command string.

## Format and engines

- plain text, one password per line, UTF-8 (blank lines ignored);
- **GPU (bundled hashcat 11300)**: needs a real file on disk;
- **CPU (the app's own AES)**: reads the same file, sliced when threads are used;
- `tested / total` and `passwords/s` in the status bar come from the chosen file.

## Disk cost

| item | tamanho |
|---|---|
| `wordlist.txt` (release) | 0.96 MB · 67,830 passwords |
| `dict\wordlist_grande.txt` (testing, not published) | 72.9 MB · 5,035,371 passwords |

No list ever goes to a log, a report, the console or Git.
