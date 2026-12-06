# WORDLIST — onde ficam as listas de senhas

O **BTC-CRACK** não pede lista ao cliente e **não embute lista no `.exe`**.
A lista é um arquivo de texto puro que fica **ao lado do executável**, junto do
`config.json`.

## Layout do release

```
BTC-Watch.exe
config.json
wordlist.txt      <- lista de senhas (texto puro)
```

O cliente pode substituir esse `wordlist.txt` por qualquer lista dele, ou
apontar outro arquivo pelo botão **WORDLIST**.

## Pasta dict\ (só para teste, fora do dist)

`dict\` **não** vai para dentro do `dist-*`. Ela existe apenas no projeto,
para o operador testar listas sem mexer no release:

```
btc-tools\
  dict\
    wordlist.txt            <- lista padrão (67.830 senhas)
    wordlist_grande.txt     <- opcional, teste com 5.035.371 senhas
```

## Ordem de procura (a primeira que existir vence)

1. caminho gravado no `config.json` (botão **WORDLIST**);
2. `wordlist.txt` **ao lado do `.exe`** (é o caso do release);
3. `wordlist.txt` na pasta do `config.json`
   (`%LOCALAPPDATA%\BTCTools\wordlist.txt`);
4. `dict\wordlist.txt` e `dict\wordlist_grande.txt` subindo até 5 níveis
   (uso de teste);
5. `%LOCALAPPDATA%\BTCTools\loot\wordlist.txt` (compatibilidade).

Sem nenhuma lista: `wordlist: nenhuma encontrada - use o botao WORDLIST`.

## Blindagem (a lista é dado, nunca código)

Antes de usar, o app valida: tamanho entre 16 B e 300 MB, sem NUL, sem cabeçalho
`MZ`/`ELF`, linha de até 256 bytes. Recusa aparece como
`wordlist recusada: <motivo>` e a quebra não começa.

O checklist do build reprova qualquer `shell=True`, `os.system`, `os.popen`,
`eval`, `exec` ou interpolação da wordlist em string de comando.

## Formatos e motores

- texto puro, uma senha por linha, UTF-8 (linhas vazias ignoradas);
- **GPU (hashcat 11300 embutido)**: exige arquivo real em disco;
- **CPU (AES do app)**: lê o mesmo arquivo, em fatias quando há threads;
- `testadas / total` e `senha/s` da faixa de status vêm do arquivo escolhido.

## Custos

| item | tamanho |
|---|---|
| `wordlist.txt` (release) | 0,96 MB · 67.830 senhas |
| `dict\wordlist_grande.txt` (teste, não publicado) | 72,9 MB · 5.035.371 senhas |

Nenhuma lista vai para log, relatório, console ou Git.
