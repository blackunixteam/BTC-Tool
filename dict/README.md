# dict — listas de senhas

Esta pasta é o lugar das listas usadas pelo **BTC-CRACK**. Nada é embutido no
`.exe`: o app procura aqui, ao lado dele.

## Arquivos

| arquivo | senhas | tamanho | uso |
|---|---|---|---|
| `wordlist.txt` | 67.830 | 0,96 MB | lista padrão, vai junto do app |

Uma lista maior (por exemplo `wordlist_grande.txt`, 5.035.371 senhas) pode ser
colocada nesta mesma pasta, no seu computador: o app usa a primeira que achar,
sem precisar de build novo. Ela **não** é publicada aqui (72,9 MB).

## Como o app procura

1. caminho gravado em `config.json` (botão **WORDLIST**);
2. `dict\wordlist.txt` ao lado do `.exe` (subindo até 5 níveis);
3. `dict\wordlist_grande.txt` no mesmo lugar;
4. `wordlist.txt` na pasta do `config.json`
   (`%LOCALAPPDATA%\BTCTools\wordlist.txt`);
5. `%LOCALAPPDATA%\BTCTools\loot\wordlist.txt` (versões antigas).

## Instalação

```
BTC-Watch.exe
dict\
  wordlist.txt
```

Basta manter a pasta `dict\` ao lado do executável. Para usar outra lista,
substitua o `wordlist.txt` — ou aponte pelo botão **WORDLIST** na janela.

Formato: texto puro, uma senha por linha, UTF-8. Linhas vazias são ignoradas.

Detalhes completos: [`docs/WORDLIST.md`](../docs/WORDLIST.md) ·
[`docs/WORDLIST.en.md`](../docs/WORDLIST.en.md)
