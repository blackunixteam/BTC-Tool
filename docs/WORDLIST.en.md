# WORDLIST — where the password lists live

**BTC-CRACK** never asks the customer for a list and **never embeds one in the
`.exe`**: the default list ships in the `dict\` folder next to the executable,
and the customer can replace it with any list of their own.

## Where the list lives

```
BTC-Watch.exe
dict\
  wordlist.txt          <- default list (67,830 passwords, 0.96 MB)
  wordlist_grande.txt   <- optional, on your machine (5,035,371 passwords)
```

The `dict/` folder is published in the repository
(`https://github.com/blackunixteam/BTC-Tool/tree/main/dict`) and ships with the
release.

## Lookup order (first hit wins)

1. path stored in `config.json` (the **WORDLIST** button in the crack window);
2. `dict\wordlist.txt` next to the `.exe` — walking up to 5 folder levels;
3. `dict\wordlist_grande.txt` in the same place;
4. `wordlist.txt` in the `config.json` folder
   (`%LOCALAPPDATA%\BTCTools\wordlist.txt`);
5. `%LOCALAPPDATA%\BTCTools\loot\wordlist.txt` (backwards compatibility).

When nothing is found the log says
`wordlist: nenhuma encontrada - use o botao WORDLIST`.

## Format and engines

- plain text, one password per line, UTF-8 (blank lines ignored);
- **GPU (bundled hashcat 11300)**: needs a real file on disk;
- **CPU (the app's own AES)**: reads the same file, sliced when threads are used;
- `tested / total` and `passwords/s` in the status bar come from the chosen file.

## Swapping the list

| route | how |
|---|---|
| **WORDLIST** button | pick the file; the path is saved in `config.json` |
| `dict\` folder | replace `wordlist.txt` (or drop `wordlist_grande.txt`) |
| `config.json` folder | replace `%LOCALAPPDATA%\BTCTools\wordlist.txt` |
| undo | remove the `wordlist` key from `config.json` |

## Disk cost

| item | size |
|---|---|
| `dict\wordlist.txt` | 0.96 MB · 67,830 passwords |
| `dict\wordlist_grande.txt` (optional, not published) | 72.9 MB · 5,035,371 passwords |

The `.exe` carries **no** password list: the app size does not change when the
list changes. No list ever goes to a log, a report or the console.
