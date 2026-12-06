# WORDLIST — onde ficam as listas de senhas

O **BTC-CRACK** não pede lista ao cliente e **não embute lista no `.exe`**: a
lista padrão viaja na pasta `dict\`, ao lado do executável, e o cliente pode
trocá-la por qualquer lista dele.

## Onde a lista fica

```
BTC-Watch.exe
dict\
  wordlist.txt          <- lista padrão (67.830 senhas, 0,96 MB)
  wordlist_grande.txt   <- opcional, no seu computador (5.035.371 senhas)
```

A pasta `dict/` está publicada no repositório
(`https://github.com/blackunixteam/BTC-Tool/tree/main/dict`) e vai junto do
release.

## Ordem de procura (a primeira que existir vence)

1. caminho gravado no `config.json` (botão **WORDLIST** da janela do crack);
2. `dict\wordlist.txt` ao lado do `.exe` — subindo até 5 níveis de pasta;
3. `dict\wordlist_grande.txt` no mesmo lugar;
4. `wordlist.txt` na pasta do `config.json`
   (`%LOCALAPPDATA%\BTCTools\wordlist.txt`);
5. `%LOCALAPPDATA%\BTCTools\loot\wordlist.txt` (compatibilidade).

Se nada for encontrado, o log avisa
`wordlist: nenhuma encontrada - use o botao WORDLIST`.

## Formatos e motores

- texto puro, uma senha por linha, UTF-8 (linhas vazias são ignoradas);
- **GPU (hashcat 11300 embutido)**: exige arquivo real em disco;
- **CPU (AES do app)**: lê o mesmo arquivo, dividido em fatias quando há threads;
- `testadas / total` e `senha/s` da faixa de status vêm do arquivo escolhido.

## Trocar a lista

| caminho | como |
|---|---|
| botão **WORDLIST** | escolhe o arquivo e grava o caminho no `config.json` |
| pasta `dict\` | substitua `wordlist.txt` (ou ponha `wordlist_grande.txt`) |
| pasta do `config.json` | substitua `%LOCALAPPDATA%\BTCTools\wordlist.txt` |
| desfazer | apague a chave `wordlist` do `config.json` |

## Custos

| item | tamanho |
|---|---|
| `dict\wordlist.txt` | 0,96 MB · 67.830 senhas |
| `dict\wordlist_grande.txt` (opcional, não publicado) | 72,9 MB · 5.035.371 senhas |

O `.exe` **não** carrega lista de senhas: o tamanho do app não muda quando a
lista muda. Nenhuma lista vai para log, relatório ou console.
