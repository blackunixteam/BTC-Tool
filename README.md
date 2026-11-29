# BTC TOOLS 2.4.3

**Monitor, extrator e triagem de chaves Bitcoin — em um único executável licenciado.**

```
BTC-Watch.exe  ·  Windows 10/11 x64  ·  sem instalação  ·  sem dependências
```

*[Read in English](README.en.md)*

---

## O que é

Um aplicativo desktop que reúne três ferramentas em um só binário:

| modo | para quê |
|---|---|
| **BTC WATCH** | monitora endereços Bitcoin em tempo real via servidores Electrum e varre o saldo automaticamente para o endereço de destino configurado |
| **BTC EXTRACT** | varre arquivos `.txt`, `.dat` e diretórios inteiros procurando chaves privadas válidas, com filtro por movimentação recente |
| **BTC CRACK** | triagem de carteiras Bitcoin Core (`wallet.dat`): extrai o `mkey`, testa senhas e consulta histórico e saldo |

Não há instalador, não há Python embutido para instalar, não há serviço em segundo plano. É um arquivo. Copie, execute, pronto.

---

## Requisitos

| item | mínimo |
|---|---|
| Sistema | Windows 10 ou 11, 64 bits |
| Memória | 4 GB |
| Rede | acesso à internet — conexão com servidores Electrum |
| GPU (opcional) | placa NVIDIA para quebra de senha acelerada |

Sem GPU o programa funciona normalmente; apenas a quebra de senha fica mais lenta.

---

## Primeiro uso

### 1. Baixe e execute

Baixe `BTC-Watch.exe`, coloque em uma pasta **sua** (ex.: `C:\BTC\`), e execute com duplo clique.

> O Windows pode exibir "O Windows protegeu o computador". Isso aparece porque o executável não tem certificado comercial de assinatura — clique em **Mais informações** → **Executar assim mesmo**. O hash SHA-256 do arquivo está publicado junto da release para conferência.

### 2. Ative a licença

Na primeira execução abre a janela de ativação. Cole a chave que você recebeu, no formato:

```
XXXX-XXXX-XXXX-XXXX
```

A licença é **vinculada ao seu computador** (identificador interno da máquina) e cobre as ferramentas liberadas para você — `btc-watch`, `btc-crack`, `btc-extract` ou qualquer combinação.

A validação é online e periódica. Se a licença for revogada, o aplicativo fecha a janela aberta — não há como continuar usando depois de revogado, mesmo offline.

### 3. Crie seus arquivos

O aplicativo cria e lê arquivos de texto simples na própria pasta:

```
BTC-Watch.exe
config.json                 ← configurações (editável)
chaves_movimentadas.txt     ← endereços monitorados
chaves_filtradas.txt        ← chaves reprovadas no filtro
loot\sweeps.jsonl           ← histórico de varreduras
loot\state.json             ← estado (evita repetir varredura)
```

---

## BTC WATCH

A tela principal. Mostra o destino, o total recebido, o número de chaves monitoradas e um log ao vivo.

```
DESTINO   bc1q...                       0 sats recebidos
FASE      ativo         CHAVES 11       ENDERECOS 47
[ PAUSAR ] [ RECARREGAR ] [ LOOT ] [ DISCOVER ]
[ + CARREGAR CHAVES ] [ EXTRATOR ] [ CRACK ] [ SOBRE ]
```

| botão | função |
|---|---|
| **PAUSAR / RETOMAR** | interrompe temporariamente o monitoramento (mantém os endereços carregados) |
| **RECARREGAR** | relê o arquivo de chaves e revalida a licença |
| **LOOT** | abre a pasta `loot` com o histórico de varreduras |
| **DISCOVER** | testa e ordena os servidores Electrum disponíveis |
| **+ CARREGAR CHAVES** | janela de entrada de chaves: cole WIF ou arquivo, o programa verifica e adiciona |
| **EXTRATOR** | abre o BTC EXTRACT |
| **CRACK** | abre o BTC CRACK |
| **SOBRE** | versão, licença e endereço de doação |

### Carregar chaves

Abra **+ CARREGAR CHAVES**, cole as chaves (uma por linha, WIF ou hexadecimal) ou aponte um arquivo, e clique em **VERIFICAR E ADICIONAR**.

O programa:

1. valida cada chave e deriva todos os endereços possíveis — P2PKH, P2SH-P2WPKH, P2WPKH e P2TR, incluindo derivação HD (BIP-32/44/49/84/86);
2. grava as aprovadas em `chaves_movimentadas.txt`;
3. grava as reprovadas em `chaves_filtradas.txt`, com o motivo;
4. recarrega o monitor **na hora** — o contador de endereços sobe em segundos.

**Uma chave pode gerar até 8 endereços** (comprimida, não comprimida e as derivações HD). É normal ver 11 chaves virarem 47 endereços.

### Como funciona a varredura

O monitor assina cada endereço no servidor Electrum (`blockchain.scripthash.subscribe`). Quando um endereço recebe qualquer valor, o servidor avisa na hora: o programa calcula a taxa, monta a transação assinada com a chave privada daquele endereço, transmite para a mempool e registra em `loot/sweeps.jsonl`.

Regras de segurança embutidas, configuráveis em `config.json`:

| parâmetro | padrão | significado |
|---|---|---|
| `min_sweep_sats` | `1000` | abaixo disso não vale a taxa, não varre |
| `max_fee_pct` | `12` | taxa nunca pode passar disso do valor recebido |
| `dust_limit` | `546` | limite de poeira do Bitcoin |
| `auto_broadcast` | `true` | transmite automaticamente; `false` só monta e registra |
| `poll_interval_s` | `45` | intervalo de conferência de eventos perdidos |

### Fechar ou minimizar

O **X** da janela sempre pergunta:

- **MINIMIZAR** — a janela vai para a bandeja e **o monitoramento continua**;
- **FECHAR** — encerra o aplicativo e **para o monitoramento**.

Se houver chave carregada, aparece o aviso em vermelho: *ao fechar o aplicativo sua chave para de ser monitorada*.

---

## BTC EXTRACT

Varre arquivos e diretórios atrás de chaves privadas.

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
| **PAUSAS** | segundos de descanso entre janelas — evita travar a máquina |
| **com histórico** | exporta apenas chaves com movimentação no período do filtro |
| **verificar** | confere cada chave contra a rede antes de exportar |
| **gravar no monitor** | joga as aprovadas direto na lista do BTC WATCH |

Saída: `chaves_exportadas.txt` com endereço, tipo e data da última movimentação. Chave sem histórico vai para `chaves_filtradas.txt`.

O extrator **nunca** mostra a chave privada no console nem no log — só endereço e metadados. A chave fica apenas no arquivo de saída.

---

## BTC CRACK

Triagem de carteiras Bitcoin Core.

1. Selecione o `wallet.dat` (ou a pasta com vários);
2. o programa extrai o `mkey` e identifica se a carteira tem senha;
3. escolha o método: dicionário, máscara ou regras;
4. com GPU NVIDIA instalada, a quebra usa aceleração de placa — cerca de **900 mil tentativas por segundo** em uma RTX 4050; sem GPU, cerca de 2 mil por segundo.

Resultado por carteira: saldo, histórico de transações, última movimentação e situação da senha.

> Use apenas em carteiras próprias. A ferramenta não contorna a criptografia da carteira — ela testa senhas, o que só faz sentido em backup que é seu.

---

## Configuração

Todas as opções ficam em `config.json`, na pasta do executável. Editar e reabrir o programa.

### Rede de teste

> Disponível a partir da **2.5.0** (em preparação). Na 2.4.3 o aplicativo opera apenas em mainnet.

Para provar o caminho do dinheiro **sem arriscar um sat**:

```json
"rede": "testnet"
```

Nessa modalidade o aplicativo:

- conecta apenas em servidores Electrum de testnet;
- deriva endereços de testnet (`m…`, `n…`, `2…`, `tb1…`) e WIF de testnet;
- usa arquivos separados (`chaves_testnet.txt`, `loot/state_testnet.json`), sem tocar na lista real;
- o destino também precisa ser um endereço de testnet.

Moedas de teste são gratuitas em faucets públicos. Quando o ciclo completo funcionar na testnet — receber, detectar, assinar, transmitir — o mesmo código roda na mainnet.

### Destino

```json
"destination": "bc1q..."
```

Todo valor varrido vai para este endereço. Confira antes de deixar rodando: a varredura é automática e imediata.

---

## Segurança e privacidade

- O histórico de varredura (`loot/sweeps.jsonl`) grava endereço, valor e txid — nunca material de chave.
- A comunicação com a rede Bitcoin usa os mesmos `scripthash` públicos que qualquer carteira consulta para ver saldo.
- A validação de licença envia ao servidor a chave de licença, o identificador da máquina e a versão do aplicativo.
- Não há rastreio de navegação, histórico do sistema ou arquivos pessoais.

---

## Análise de segurança — falso positivo

O executável foi submetido ao **Hybrid Analysis** (sandbox da CrowdStrike Falcon):

| | |
|---|---|
| relatório | https://hybrid-analysis.com/sample/568222e09a9e4c2f6295dba1693942ffcd215025a25d406821ac58f60c44ba9e |
| amostra | build anterior (2.0.x) — SHA-256 `568222e0…c44ba9e` |
| veredito automático | **malicioso**, 80/100, família `Win/malicious_confidence_70%` |

**É falso positivo.** O próprio relatório mostra por quê:

1. **O único indicador comportamental marcado como malicioso** foi *"wrote data to a remote process `C:\BTC-Watch.exe`"* (MITRE T1055). Isso é o comportamento normal de um executável que se descompacta em um processo filho ao iniciar: o "processo remoto" é ele mesmo, no mesmo caminho — não é injeção em outro programa.
2. Os outros **205 indicadores são "informative"**, não maliciosos: referências a APIs de interface gráfica, compressão e rede — bibliotecas comuns a qualquer aplicativo desktop.
3. Nenhum indicador de: conexão com C2, persistência em registro, serviço instalado, criptografia de arquivos, captura de teclado ou envio de dados para servidor desconhecido.

O SHA-256 de cada binário publicado está em `SHA256SUMS`, na mesma release. Se o seu antivírus acusar, compare o hash: se bater com o publicado, é o nosso binário e trata-se da mesma heurística de empacotador.

---

## Perguntas frequentes

**O antivírus acusou o arquivo.**
Executáveis sem certificado comercial às vezes são marcados por heurística. Confira o SHA-256 publicado na release; se bater, é o nosso binário. Você pode enviá-lo ao VirusTotal para conferência própria.

**Posso usar em outra máquina?**
Cada licença vale para um número limitado de máquinas. Trocar de computador consome uma ativação; se acabar, é preciso liberar no painel.

**Funciona sem internet?**
O monitoramento depende dos servidores Electrum — sem rede, não há detecção. A licença também é validada online periodicamente.

**O que acontece se eu fechar o notebook?**
O monitoramento para junto com o programa. Ao reabrir, o estado é relido e os endereços voltam a ser assinados.

**Ele envia meus arquivos para algum servidor?**
Não. O aplicativo consulta a rede Bitcoin para verificar endereços e valida a licença — nada além disso sai da sua máquina.

---

## Versão

| | |
|---|---|
| versão | **2.4.3** |
| build | 2026-11-29 |
| plataforma | Windows 10/11 x64 |
| licença de uso | comercial, por máquina |

Alterações de cada versão: veja `CHANGELOG.md`.

---

## Suporte e doação

Dúvidas, problemas de ativação ou reenvio de licença: responda no canal onde você recebeu a chave.

Se a ferramenta te foi útil:

```
bc1qv65v7vvh7yef2ku7fnt04y0v6ektuk4rqtn2qf
```

---

*BTC Tools · uso pessoal e comercial licenciado · redistribuição não autorizada.*
