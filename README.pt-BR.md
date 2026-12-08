# btc-tools

Duas ferramentas locais, em janela flutuante, sobre o protocolo Electrum.

| Ferramenta | Arquivo | Funcao |
|---|---|---|
| **BTC WATCH** | `btc-watch/BTC-Watch.exe` | monitora chaves em tempo real e envia o que entrar para o destino configurado |
| **BTC EXTRACT** | `btc-extract/BTC-Extract.exe` | varre `.txt`, `.dat` e diretorios, filtra chaves por historico e entrega ao monitor |

Versao atual: **1.0.0** (ver [CHANGELOG.md](CHANGELOG.md)).

## Como rodar

Cada executavel mora **ao lado dos seus dados**:

```
btc-watch/
    BTC-Watch.exe      <- o programa
    secp_engine.dll    <- motor nativo (opcional, mas 1,6x mais rapido)
    icon.ico
    config.json        <- destino, arquivo de chaves, filtros
    chaves_movimentadas.txt
    loot/runtime.log
```

Mover o `.exe` sozinho para outra pasta quebra a configuracao: ele resolve
tudo a partir de onde esta.

```bash
btc-watch/BTC-Watch.exe
btc-extract/BTC-Extract.exe
```

## Configuracao (`btc-watch/config.json`)

| Campo | Significado |
|---|---|
| `destination` | endereco que recebe o valor |
| `keys_file` | arquivo com as chaves (WIF ou hex) |
| `filter_recent_days` | janela de recencia do filtro de admissao |
| `subscribe_connections` | conexoes simultaneas ao Electrum (6 e o valor seguro) |
| `ban_after_fails` | falhas antes de descartar um servidor na sessao |

**O filtro de admissao e obrigatorio.** Chave sem historico dentro da janela
nao entra no monitor.

## Build

```bash
bash build-exe.sh        # empacota os dois .exe
powershell -File sign/sign-exe.ps1    # assina
```

Requisitos e detalhes em [docs/BUILD.md](docs/BUILD.md).

## Motor nativo

`secp-engine` (C, em `../secp-engine`) gera chave publica e endereco.
`secp_native.py` carrega a DLL por ctypes; sem ela, tudo continua
funcionando em Python puro. O log de arranque diz qual esta em uso:

```
[ok] motor: C secp-engine 0.2.0 (E:\...\secp_engine.dll)
```

## Documentacao

| Documento | Conteudo |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | como as duas ferramentas conversam |
| [docs/BUILD.md](docs/BUILD.md) | empacotamento e assinatura |
| [docs/RELEASE.md](docs/RELEASE.md) | processo de versao |
| [docs/SECURITY.md](docs/SECURITY.md) | manuseio de chave privada |

## Aviso operacional

Os arquivos de chave contem material que da controle de fundos. Eles estao
no `.gitignore` e nunca devem ser versionados, enviados ou colados em
conversa. Ver [docs/SECURITY.md](docs/SECURITY.md).

---

## Comunidade

Grupo no Telegram — suporte, avisos de versão e ajuda com ativação:

https://t.me/+TTasGPDjS4FhZDMx

---

