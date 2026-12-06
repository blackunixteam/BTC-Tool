# BTC TOOLS 3.2.17

**Monitor, extrator e triagem de chaves Bitcoin — em um único executável licenciado.**

```
BTC-Watch.exe  ·  Windows 10/11 x64  ·  sem instalação  ·  sem dependências
```

*[Read in English](README.en.md)* · **[AJUDA — todos os rótulos](docs/AJUDA.md)** · *[Changelog](CHANGELOG.md)*

---

## Vouchers de 30 dias

Validos para BTC WATCH, BTC EXTRACT, BTC CRACK e BTC SCAN. Cada codigo vale em **1 maquina**.

| # | voucher | validade |
|---|---|---|
| 01 | `NLBP-TXRB-BUFB-V32M` | 2027-01-04 |
| 02 | `5LXV-AUU9-WK7L-2WXA` | 2027-01-04 |
| 03 | `Q2JD-SM56-K8R2-XSAE` | 2027-01-04 |
| 04 | `TNXK-9ZGP-S8SZ-5T76` | 2027-01-04 |
| 05 | `R25W-4MGU-6649-2FSU` | 2027-01-04 |
| 06 | `BZR3-M4GS-J3PN-V3QX` | 2027-01-04 |
| 07 | `Q4PZ-R23K-RR3G-UBCM` | 2027-01-04 |
| 08 | `BVTQ-9DDJ-3RHJ-BSY2` | 2027-01-04 |
| 09 | `XVZJ-F2SR-ZUBY-GM9S` | 2027-01-04 |
| 10 | `KZS3-JYDH-UGJ4-S9FW` | 2027-01-04 |

Cole o codigo na tela de licenca da ferramenta. A chave trava na primeira maquina que ativar.


## O que é

Um aplicativo desktop que reúne quatro ferramentas em um só binário:

| modo | para quê |
|---|---|
| **BTC WATCH** | monitora endereços Bitcoin em tempo real via servidores Electrum e varre o saldo automaticamente para o endereço de destino configurado |
| **BTC EXTRACT** | varre arquivos `.txt`, `.dat` e diretórios inteiros procurando chaves privadas válidas, com filtro por movimentação recente |
| **BTC VARRE** | varredura contínua de faixas de chaves, com rotatividade de servidores e retomada |
| **BTC CRACK** | triagem de carteiras Bitcoin Core (`wallet.dat`): extrai o `mkey`, testa senhas e consulta histórico e saldo |

---

## O que mudou na 3.2.0

| antes | agora |
|---|---|
| interface só em português | menu de idioma `PT-BR ▾` / `EN-US ▾`; a escolha vale para as três ferramentas |
| operação só em mainnet | botão de rede `REDE: MAINNET / TESTNET`, cada rede com seus próprios arquivos |
| destino só editando `config.json` | janela **alterar** no endereço, com validação da rede ativa |
| chave aceita sem conferir a rede | WIF de testnet recusado em mainnet (e vice-versa), com o motivo no relatório |
| triagem dizia apenas "sem chave" | botão **DIAGNOSTICAR**: carteira real, suspeita ou falsa |
| admissão só por histórico | opção **sem filtro — chave limpa**, sem consultar a rede |

---

## Requisitos

| item | mínimo |
|---|---|
| Sistema | Windows 10 ou 11, 64 bits |
| Memória | 4 GB |
| Rede | acesso à internet — conexão com servidores Electrum |
| GPU (opcional) | placa NVIDIA para quebra de senha acelerada |

---

## Primeiro uso

### 1. Baixe e execute

Baixe `BTC-Watch.exe`, coloque em uma pasta sua (ex.: `C:\\BTC\\`) e execute com duplo clique.

> O Windows pode exibir "O Windows protegeu o computador" porque o executável não tem certificado comercial de assinatura — clique em **Mais informações** → **Executar assim mesmo**. O SHA-256 do arquivo está publicado na release para conferência.

### 2. Ative a licença

Na primeira execução abre a janela de ativação. Cole a chave recebida, no formato:

```
XXXX-XXXX-XXXX-XXXX
```

A licença é vinculada ao computador e é **única**: a mesma chave abre todas as ferramentas
(`btc-watch`, `btc-crack`, `btc-extract`, `btc-scan` e `btc-scrapper`).

### 3. Crie seus arquivos

```
config.json              configuração ativa
config_mainnet.json      perfil da mainnet
config_testnet.json      perfil da testnet (criado ao trocar de rede)
chaves_movimentadas.txt  endereços monitorados na mainnet
chaves_testnet.txt       endereços monitorados na testnet
chaves_filtradas.txt     chaves reprovadas, com o motivo
%LOCALAPPDATA%\\BTCTools\\loot\\   histórico de varreduras
```

---

## BTC WATCH

A tela principal:

```
DESTINO   bc1q...  alterar               fee  auto   ● online
KEYS  ADDRESSES  SUBSCRIBED  RECEIVED  PUSH  HITS  SENT
TOTAL BALANCE  DISCOVERED  TRANSFERRED  NOT TRANSFERRED
ACTIVITY                                0 found / 0 sent
[ PAUSAR ] [ RECARREGAR ] [ LOOT ] [ DISCOVER ] [ PT-BR ▾ ]
[ REDE: MAINNET ] [ + CARREGAR CHAVES ] [ RECHECK ] [ EXPORTAR CHAVES ] [ EXTRATOR ] [ CRACK ] [ VARRE ] [ SCRAPPER ] [ SOBRE ]
```

| botão | função |
|---|---|
| **PAUSAR / RETOMAR** | interrompe temporariamente o monitoramento (mantém os endereços carregados) |
| **RECARREGAR** | relê o arquivo de chaves e revalida a licença |
| **LOOT** | abre `%LOCALAPPDATA%\BTCTools\loot` com o histórico de varreduras |
| **DISCOVER** | testa e ordena os servidores Electrum disponíveis |
| **PT-BR ▾** | menu de idioma: `PT-BR` ou `EN-US` |
| **REDE: MAINNET / TESTNET** | troca de rede; o app reabre na rede escolhida |
| **+ CARREGAR CHAVES** | janela de entrada de chaves com teste de admissão |
| **RECHECK** | reavalia na tela todas as chaves do monitor (sem data comprovada sai) |
| **EXPORTAR CHAVES** | grava backup `chaves_monitoradas_AAAAMMDD_HHMM.txt` (endereço,WIF) |
| **EXTRATOR** | abre o BTC EXTRACT |
| **CRACK** | abre o BTC CRACK |
| **VARRE** | abre a varredura de faixa |
| **SCRAPPER** | abre o BTC SCRAPPER (download de arquivos de canais do Telegram) |
| **SOBRE** | versão, licença e endereço de doação |

### Status das chaves

| status | significado |
|---|---|
| **ACEITA / ACCEPTED** (verde) | data comprovada dentro da janela — entra no monitor, com a data e os dias do último movimento |
| **RECUSADA / REJECTED** | data comprovada e antiga (fora da janela), ou sem data comprovada |
| **FALHA / FAILED** | o servidor não respondeu à consulta; a chave fica de fora e é tentada de novo depois |

Chave recusada vai para `chaves_rejeitadas.json` e **não volta** nas próximas aberturas.

### Carregar chaves

Abra **+ CARREGAR CHAVES**, cole as chaves (uma por linha, WIF ou hexadecimal) ou aponte um arquivo, e escolha o teste:

| teste | aceita |
|---|---|
| **histórico recente (padrão do monitor)** | chave com movimentação dentro da janela configurada |
| **qualquer histórico de transação** | chave com qualquer transação |
| **com saldo** | chave com saldo agora |
| **sem filtro — chave limpa** | qualquer chave válida, sem consultar a rede |

Toda chave passa por três conferências antes de entrar:

1. formato e dígito verificador do WIF ou do hexadecimal;
2. **rede da chave** — WIF de testnet em mainnet é recusado, e o inverso também;
3. derivação dos endereços da rede ativa.

Cada chave gera até 8 endereços (comprimida, não comprimida e derivações HD BIP-32/44/49/84/86). É normal 11 chaves virarem 47 endereços.

### Como funciona a varredura

O monitor assina cada endereço no servidor Electrum. Quando um endereço recebe valor, o servidor avisa na hora: o programa calcula a taxa, monta a transação assinada com a chave daquele endereço, transmite para a mempool e registra em `%LOCALAPPDATA%\BTCTools\loot\sweeps.jsonl`.

| parâmetro | padrão | significado |
|---|---|---|
| `min_sweep_sats` | `1000` | abaixo disso não vale a taxa, não varre |
| `max_fee_pct` | `12` | taxa nunca pode passar disso do valor recebido |
| `dust_limit` | `546` | limite de poeira do Bitcoin |
| `auto_broadcast` | `true` | transmite automaticamente; `false` só monta e registra |

### Fechar ou minimizar

O **X** da janela sempre pergunta:

- **MINIMIZAR** — a janela vai para a bandeja e o monitoramento continua;
- **FECHAR** — encerra o aplicativo e para o monitoramento.

Se houver chave carregada, aparece o aviso: *ao fechar o aplicativo sua chave para de ser monitorada*.

### Idioma

O app nasce em `PT-BR`. O menu **PT-BR ▾** alterna para `EN-US` e reabre as telas traduzidas — inclusive o extrator e o crack. A escolha fica gravada em `idioma`, no perfil da rede ativa.

---

## BTC EXTRACT

```
ORIGEM    [ C:\caminho\arquivo.txt ou pasta ]
LOTE      2000        JANELAS 600        PAUSAS 10
exportar  [ com histórico ▾ ]
☑ verificar      ☑ gravar no monitor
```

| campo | o que faz |
|---|---|
| **ORIGEM** | arquivo `.txt`/`.dat` ou pasta; aceita varredura recursiva |
| **LOTE** | quantos candidatos são processados por rodada |
| **JANELAS** | quantas janelas de leitura antes de uma pausa |
| **PAUSAS** | segundos de descanso entre janelas |
| **com histórico** | exporta apenas chaves com movimentação no período |
| **verificar** | confere cada chave contra a rede antes de exportar |
| **gravar no monitor** | joga as aprovadas direto na lista do BTC WATCH |

Ao abrir um `.dat`, a carteira é **diagnosticada antes** da verificação chave por chave — carteira falsa é descartada sem gastar processamento.

Saída: `chaves_exportadas.txt`. Chave sem histórico vai para `chaves_filtradas.txt`. O extrator nunca mostra material sensível no console nem no log.

---

## BTC CRACK

1. Selecione o `wallet.dat` ou a pasta com vários;
2. **TRIAR** extrai o `mkey` e consulta saldo e histórico;
3. **DIAGNOSTICAR** classifica a carteira.

### Diagnóstico de carteira falsa

Cada registro de chave de uma carteira real carrega pubkey e privkey que conferem entre si. Em arquivo montado à mão, a maioria não confere.

| veredito | significado |
|---|---|
| `carteira real` | 95% ou mais dos registros conferem |
| `suspeita: só N% dos registros válidos` | parte confere, parte não |
| `FALSA: N% dos registros sem pubkey válido` | praticamente nenhum registro confere |

O relatório mostra `registros`, `válidos`, `inválidos` e se a carteira é cifrada.

Com GPU NVIDIA instalada, a quebra usa aceleração de placa — cerca de 900 mil tentativas por segundo em uma RTX 4050; sem GPU, cerca de 2 mil.

> Use apenas em carteiras próprias.

---

## BTC VARRE

Varredura de faixas de chaves, dentro do mesmo executável — o botão **VARRE** na
barra do BTC WATCH abre a tela (modo interno, sem exe separado).

| Item | Comportamento |
|---|---|
| Modo | contínuo ou aleatório, sem faixa fixa: só para quando você clica em PARAR |
| Progresso | cada fatia informa chaves varridas, endereços consultados e achados |
| Servidores | rotatividade entre 40+ servidores Electrum (24 req/s por padrão), failover automático |
| Retomada | estado gravado em `estado_varredura.json`; fechar a janela não perde o ponto |
| Achados | tabela na tela + `hits_varredura.txt`, com endereço, saldo, transações e última atividade |
| Fallback | se o conjunto Electrum não responde, troca para consulta por lote sem perder a execução |
| Onde roda | dentro do blob cifrado, como os demais módulos |

Diferente do radar do BTC WATCH (que vigia endereços que você já tem), o VARRE
percorre faixas de chaves e informa apenas os endereços com movimento ou saldo.

## Configuração

### Rede de teste

Clique em **REDE: MAINNET** e confirme. O aplicativo reabre em testnet com servidores de testnet, endereços `m…`, `n…`, `2…` e `tb1…`, arquivos próprios e destino obrigatoriamente de testnet.

Moedas de teste são gratuitas em faucets públicos. Quando o ciclo completo funciona em testnet — receber, detectar, assinar, transmitir — a volta para mainnet é um clique.

### Destino

Clique em **alterar**, ao lado do endereço, para ver o endereço completo e trocá-lo. A validação é imediata: endereço malformado ou de outra rede é recusado antes de salvar.

---

## Segurança e privacidade

- O histórico de varredura grava endereço, valor e txid — nunca material de chave.
- A consulta à rede Bitcoin usa os mesmos identificadores públicos que qualquer carteira usa para ver saldo.
- A validação de licença envia a chave de licença, o identificador da máquina e a versão do aplicativo.
- Não há rastreio de navegação, histórico do sistema ou arquivos pessoais.

---

## Análise de segurança — falso positivo

Relatório público no **Hybrid Analysis** (CrowdStrike Falcon):

https://hybrid-analysis.com/sample/568222e09a9e4c2f6295dba1693942ffcd215025a25d406821ac58f60c44ba9e

O veredito automático é **malicioso, 80/100**, e **é falso positivo**: o único indicador comportamental apontado foi o executável escrevendo em si mesmo ao iniciar — comportamento de aplicativo que se descompacta, não injeção em outro processo. Os outros 205 indicadores são "informative": referências a APIs de interface gráfica, compressão e rede. Não há conexão com servidor de comando, persistência em registro, serviço instalado, cifragem de arquivos nem captura de teclado.

Compare sempre o SHA-256 publicado em `SHA256SUMS`.

---

## Perguntas frequentes

**O antivírus acusou o arquivo.** Compare o SHA-256 com o publicado; se bater, é o nosso binário e a heurística é a descrita acima.

**Posso usar em outra máquina?** Cada licença vale para um número limitado de máquinas; trocar consome uma ativação.

**Funciona sem internet?** O monitoramento depende dos servidores Electrum; a licença também é validada online.

**Minha chave foi recusada.** O motivo fica em `chaves_filtradas.txt` — os mais comuns são WIF de outra rede e hexadecimal inválido.

**Ele envia meus arquivos para algum servidor?** Não. Consulta a rede Bitcoin e valida a licença.

---

## Versão

| | |
|---|---|
| versão | **3.2.0** |
| plataforma | Windows 10/11 x64 |
| licença de uso | comercial, por máquina |

---

## Suporte e doação

Dúvidas, problemas de ativação ou reenvio de licença: responda no canal onde recebeu a chave.

```
bc1qv65v7vvh7yef2ku7fnt04y0v6ektuk4rqtn2qf
```

---

*BTC Tools · uso pessoal e comercial licenciado · redistribuição não autorizada.*
