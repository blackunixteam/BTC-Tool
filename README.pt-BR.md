# BTC Tools

Ferramentas locais de monitoramento e extracao de chaves Bitcoin pelo protocolo Electrum.
**Um executavel, seis ferramentas, um icone de bandeja.**

| Ferramenta | Título da janela | O que faz |
|---|---|---|
| **Watch** | `BTC-Tools - Watch` | monitora chaves em tempo real e envia o que entra para o destino configurado |
| **Extractor** | `BTC-Tools - Extractor` | varre `.txt`, `.dat` e diretorios, filtra chaves por historico ou saldo e entrega ao monitor |
| **Crack** | `BTC-Tools - Crack` | triagem de `wallet.dat` do Bitcoin Core: mkey/PBKDF2, hashcat 11300, veredito de confianca |
| **Puzzle** | `BTC-Tools - Puzzle` | varredura de faixas de chaves |
| **Scrapper** | `BTC-Tools - Scrapper` | baixa arquivos de canais e grupos do Telegram |
| **Test** | `BTC-Tools - Test` | bancada: conversão de chaves e endereços, consulta de saldo e histórico, lote, decodificação de transação — veja [docs/TEST.pt-BR.md](docs/TEST.pt-BR.md) |

Versao atual: **3.5.13** — veja [CHANGELOG.pt-BR.md](CHANGELOG.pt-BR.md) e a
[pagina de releases](https://github.com/blackunixteam/BTC-Tool/releases/latest).

English version: [README.md](README.md)

## Execucao

Tudo vive em **uma pasta**, ao lado do executavel:

```
BTC-Watch.exe            <- o programa (abre as cinco ferramentas)
secp_engine.dll          <- motor nativo (opcional, ~1,6x mais rapido)
icon.ico
config.json              <- destino, arquivo de chaves, filtros
chaves_movimentadas.txt
servers.json             <- cache da lista de servidores
loot/runtime.log
```

Mover o `.exe` sozinho para outra pasta quebra a configuracao: todo caminho e'
resolvido relativo ao executavel.

As ferramentas compartilham **um unico icone de bandeja, "BTC-Tools"**; o menu lista
apenas as ferramentas abertas, cada uma com *Exibir / Minimizar / Fechar*.

## Configuracao (`config.json`)

| Campo | Significado |
|---|---|
| `destination` | endereco que recebe os fundos |
| `keys_file` | arquivo com as chaves (WIF ou hex) |
| `filter_recent_days` | janela de recencia do filtro de admissao |
| `subscribe_connections` | conexoes Electrum simultaneas (6 e' o valor seguro) |
| `ban_after_fails` | falhas antes de descartar um servidor na sessao |

**O filtro de admissao e' obrigatorio.** Chave sem historico dentro da janela nao
chega ao monitor. Consulta que falha e' refeita na lista inteira de servidores antes de
qualquer veredito, e chave com historico sempre resolve a data.

## Idioma

A interface inicia em **ingles (en-US)**; portugues (pt-BR) fica no seletor de idioma
da primeira execucao e na janela do watch.

## Documentacao

| Documento | Conteudo |
|---|---|
| [docs/AJUDA.md](docs/AJUDA.md) | guia tela por tela |
| [docs/WORDLIST.md](docs/WORDLIST.md) | wordlist e formatos de chave |

## Aviso operacional

Arquivos de chaves carregam material que controla fundos. Estao no `.gitignore` e nunca
devem ser commitados, enviados ou colados em conversa.

---

## Comunidade

Grupo no Telegram — suporte e notas de versao:

https://t.me/+TTasGPDjS4FhZDMx
