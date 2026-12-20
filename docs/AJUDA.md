# AJUDA — todos os rótulos do BTC TOOLS

Este arquivo explica **cada label** que aparece na tela das cinco ferramentas
(BTC WATCH, BTC EXTRACT e BTC CRACK), o que ele mostra, de onde vem o número e o
que significa quando aparece um texto em vez de um valor.

Versão em inglês: [HELP.en.md](HELP.en.md)

---

## 1. Barra superior (comum às seis telas)

| Label | O que é |
|---|---|
| `₿ BTC WATCH` / `BTC EXTRACT` / `BTC CRACK` / `BTC VARRE` / `BTC SCRAPPER` | nome da ferramenta aberta. O WATCH é a tela principal e abre as outras quatro: EXTRACT extrai chaves de arquivos, CRACK faz triagem e quebra de `wallet.dat`, VARRE varre faixas de chaves, SCRAPPER baixa arquivos de canais do Telegram. |
| `parado` · `rodando` · `pausado` · `lendo` · `concluido` · `parando...` · `pronto` · `executando...` · `iniciando` | **estado do trabalho atual**, não da licença. `parado` = nada em execução; `rodando` = processo ativo; `pausado` = interrompido por você e retomável; `concluido` = terminou a fila. |
| `✕` | fecha a janela. Se houver trabalho em andamento o app pede confirmação. |
| `SOBRE` | versão do executável, chave de licença e dias restantes. |
| `sempre no topo` | mantém a janela acima das outras. |

---

## 2. BTC WATCH — painel de contadores

| Label | O que é |
|---|---|
| `CHAVES` | quantas chaves estão carregadas no monitor (cada linha de WIF/hex conta uma). |
| `ENDEREÇOS` | quantos endereços essas chaves geram. Uma chave gera até 3: `1…` (P2PKH), `3…` (P2SH-P2WPKH) e `bc1q…` (P2WPKH). |
| `SUBSCRITOS` | endereços em que o servidor Electrum avisa o app quando há mudança (`blockchain.scripthash.subscribe`). É o que faz o monitor reagir em segundos, sem ficar consultando. |
| `HITS` | chaves que já tiveram saldo detectado desde que o app abriu. Hit não é garantia de envio: o envio depende de taxa, dust limit e do destino. |
| `COM SALDO` | entre os hits, quantos têm saldo **agora**. |
| `SALDO TOTAL` | soma em BTC do saldo de todas as chaves monitoradas. |
| `ENVIADO` / `enviadas` | quantidade (e valor) de transações já transmitidas pelo app. |
| `RECEBIDAS` | movimentações de entrada vistas nos endereços monitorados. |
| `MOVIMENTAÇÕES` | total de eventos (entrada/saída) detectados desde que o app abriu. |
| `online` · `offline` · `● caiu` | estado da conexão com o servidor Electrum. `● caiu` = o servidor respondeu e depois caiu; o app troca de servidor sozinho (failover). |
| `0 encontradas / 0 enviadas` | resumo do último ciclo de varredura. |
| `nenhuma movimentacao registrada ainda` | ainda não houve nenhum evento nos endereços monitorados. |
| `REDE:` | rede em uso: `mainnet` (dinheiro real) ou `testnet` (moeda de teste). |

### A TAXA e o famoso `auto`

O label `fee` (taxa) mostra o valor em **sat/vB** (satoshis por vbyte) que o app
vai usar na transação de envio. Quando aparece **`auto`**, significa:

> o app **não** tem uma taxa fixa definida e vai **pedir a estimativa ao próprio
> servidor Electrum** no momento do envio.

Como o `auto` decide, na ordem:

1. **Estimativa do servidor** — `estimatefee` para confirmação em ~2 blocos
   (cerca de 20 minutos). É a taxa de mercado do momento.
2. **Piso e teto** — nunca abaixo de 1 sat/vB (mínimo que a rede aceita, mais o
   `relay fee` do servidor) e nunca acima de 400 sat/vB.
3. **Faixa por valor** — para não queimar o saldo:
   - chave com **menos de 10.000 sats**: taxa limitada a **1 sat/vB**;
   - chave com **menos de 25.000 sats**: taxa limitada a **2 sat/vB**.
4. **Teto de porcentagem** — se a taxa calculada passar de **12% do valor** da
   chave, ela é reduzida até esse limite.
5. Se nenhuma taxa for viável (o valor não paga a transação), aparece
   `inviavel: <sats> sats - fee <n> sats` e **nada é transmitido**.

Para fixar uma taxa em vez de usar o `auto`, define `fee_rate_source` como
`fixed` e `fee_rate_sat_vb` com o valor desejado. Nesse caso o label passa a
mostrar o número fixo, não `auto`.

> Por que não usar sempre a taxa de mercado? Porque um hit de 8.000 sats com
> taxa de 20 sat/vB perde 30% ou mais no caminho. A regra do app é: valor pequeno,
> taxa mínima; valor grande, taxa de mercado.

### Filtros de admissão (quando uma chave entra no monitor)

| Label | O que é |
|---|---|
| `TESTE DE ADMISSÃO (obrigatório antes de adicionar)` | antes de monitorar, o app consulta o endereço para saber se ele já tem uso. |
| `sem filtro — aceita chave sem histórico` | aceita qualquer chave (a consulta ainda precisa responder). |
| `qualquer histórico de transação` | aceita chave que já teve qualquer movimento. |
| `histórico recente (padrão do monitor)` | aceita só chave com movimento dentro da janela de dias escolhida. |
| `janela (dias) para RECENTE:` | quantos dias contam como “recente”. |
| `valido para <endereço>` · `endereco invalido` · `este endereco nao pertence a <chave>` | resultado do teste: a chave gera o endereço esperado ou não. |
| `DESCOBERTO` | chave encontrada automaticamente (discover) ainda não monitorada. |
| `ACEITA / ACCEPTED` (verde) | data **comprovada** e dentro da janela: entra no monitor, com a data e os dias do último movimento. |
| `RECUSADA / REJECTED` | data comprovada e antiga, ou **sem data comprovada** — não entra no monitor. |
| `FALHA / FAILED` | o servidor não respondeu; fica de fora e é tentada de novo depois. |
| `chaves_rejeitadas.json` | memória de recusadas: chave que já foi recusada não volta a ser consultada nas próximas aberturas. |
| `(345/821 keys)` | contador da verificação: posição na lista / total de chaves válidas da rodada. |

### Chaves e destino

| Label | O que é |
|---|---|
| `+ CARREGAR CHAVES` / `CARREGAR CHAVES` | carrega um arquivo `.txt` com uma chave por linha (WIF ou hex). |
| `COLE AS CHAVES (uma por linha, WIF ou hex)` | entrada manual. Nunca use em máquina compartilhada. |
| `ADICIONAR CHAVES` / `VERIFICAR E ADICIONAR` | roda o teste de admissão e só então adiciona. |
| `DESTINO` | endereço que recebe o envio automático. |
| `PUSH` | força o envio imediato do saldo das chaves com hit. |
| `LOOT` | abre `%LOCALAPPDATA%\BTCTools\loot` (log do motor, `sweeps.jsonl`, `servers_in_use.json`). |
| `RECHECK` | reavalia na tela todas as chaves do monitor; sem data comprovada sai da lista. |
| `EXPORTAR CHAVES` | grava `chaves_monitoradas_AAAAMMDD_HHMM.txt` (endereço,WIF) como backup. |
| `EXTRATOR` / `CRACK` / `VARRE` / `SCRAPPER` | abrem as outras ferramentas; a licença é a mesma. |
| `ao fechar o aplicativo sua chave para de ser monitorada` | aviso: monitoramento só existe com a janela aberta. |
| `o monitoramento continua se você minimizar` | minimizar para o tray **não** interrompe. |
| `minimizar no tray` (marcado por padrão) | ao fechar, a janela vai para a bandeja e o monitoramento continua. |
| `iniciar com o Windows` (desmarcado por padrão) | cria o atalho `BTC Tools.lnk` na pasta Iniciar do Windows. |
| `Pausar`/`Retomar`/`Recarregar` | controlam o ciclo de varredura, sem perder as chaves carregadas. |

---

## 3. BTC EXTRACT — extração de chaves de arquivos

| Label | O que é |
|---|---|
| `ORIGEM` | pasta ou arquivo de onde as chaves serão lidas (`.txt`, `.dat`, logs, memória). |
| `SAIDA` | pasta dos arquivos gerados (válidas, com saldo, com histórico). |
| `Arquivo de chaves` | arquivo único de entrada, alternativa à pasta. |
| `Diretorio para varrer` | varredura recursiva da pasta. |
| `wallet.dat` | inclui carteiras Bitcoin Core na varredura (usa o mesmo motor do CRACK). |
| `DA MEMÓRIA` | tenta extrair chaves de processos em execução. |
| `CHAVES VÁLIDAS` | chaves que passaram na validação (checksum/WIF corretos). |
| `INVÁLIDAS` | não são chave válida (linha corrompida, hex errado, base58 quebrado). |
| `COM SALDO` / `COM HISTÓRICO` | quantas das válidas têm saldo agora / já tiveram movimento. |
| `EXPORTADAS` | quantas foram gravadas nos arquivos de saída. |
| `RESULTADO POR CHAVE` | tabela detalhada: `chave (inicio…fim)`, `end.`, `saldo`, `hist.`, `janela(s)`, `estado`. |
| `lote` / `pausa(s)` | quantas chaves são consultadas por rodada e a pausa entre rodadas (protege o servidor). |
| `gravar no monitor` | manda as chaves encontradas direto para o BTC WATCH. |
| `exportar` | grava a tabela em arquivo. |

---

## 4. BTC CRACK — triagem de carteiras Bitcoin Core

| Label | O que é |
|---|---|
| `PASTA` | pasta com os `wallet.dat`. |
| `TRIAR` | para cada carteira: lê o cabeçalho, extrai as **pubkeys** (que ficam em claro), deriva os endereços e consulta o saldo. Não precisa da senha. |
| `DIAGNOSTICAR` | diz se o arquivo é carteira Berkeley DB válida de Bitcoin Core e por quê. |
| selecionar linha | clique numa carteira da tabela: o caminho dela fica escolhido. Linha verde e cifrada habilita o `QUEBRAR SENHA`. |
| `QUEBRAR SENHA` | quebra **a carteira selecionada** (ou todas as cifradas, se nada estiver selecionado): grava o hash no formato do **hashcat modo 11300** e chama o hashcat com a wordlist escolhida. Sem hashcat instalado, mostra o comando pronto. |
| `ARQUIVO` / `CARTEIRAS` / `CHAVES` | nome do arquivo, quantas carteiras foram lidas e quantas chaves privadas cifradas cada uma tem. |
| `ITER` | iterações de hash da senha (parâmetro do arquivo). Quanto maior, mais lento quebrar: 83.000 iterações ≈ 8 mil tentativas/s numa RTX 4050; 306.000 ≈ 2 mil/s. |
| `C/HIST` | endereços daquela carteira que **já tiveram** movimento. |
| `BTC` | saldo somado dos endereços daquela carteira **agora**. |
| `COM SALDO` | carteiras com saldo maior que zero. |

### Vereditos da coluna VEREDITO

| Veredito | Significado |
|---|---|
| `COM SALDO` | tem saldo agora — é o resultado que importa. |
| `com historico` | **teve** movimento no passado e está vazia hoje. Muito comum em carteira antiga: aparece “com histórico” e 0 BTC. |
| `vazia` | nenhum dos endereços teve qualquer transação. |
| `so leitura` | carteira lida sem consultar a rede (modo offline). |
| `sem mkey` | carteira **não é criptografada**: as chaves privadas podem ser lidas diretamente, sem senha. |
| `nao-BDB` | o arquivo não é uma carteira Berkeley DB de Bitcoin Core (é lixo, SQLite, ou outro formato). |
| `rede falhou` | os endereços existem mas nenhum servidor Electrum respondeu; repita depois. |
| `sem endereco` | não foi possível derivar endereço (arquivo corrompido ou sem pubkey). |

### Telegram — agora na janela BTC SCRAPPER

| Label | O que é |
|---|---|
| `TELEGRAM` / `CHAT` | canal ou grupo de onde baixar (aceita `@canal`, link `t.me/...` ou id numérico). |
| `TÓPICO` | só para **fórum** (grupo com tópicos). Em canal ou grupo comum fica **vazio** — a ferramenta baixa a aba **Files** inteira, que todo canal tem. |
| `+ fórum` | mostra/oculta o campo de tópico. |
| `DESTINO` | pasta onde os arquivos baixados serão salvos. |
| `EXT` | extensões desejadas (`dat, txt`); vazio = tudo. |
| `API ID` / `API HASH` | credenciais de **sua conta** em `my.telegram.org` → API development tools. |
| `SESSÃO` | arquivo `.session` já autorizado (criado uma vez, ex.: `tgfiles`). Copie para a pasta do `.exe`. |
| `BAIXAR` / `LISTAR` | baixa os arquivos da aba Files / lista o que existe, sem baixar. |
| `?` | abre o passo a passo de como obter API ID, hash e sessão. |
| `aplicar a todos (lembrar a escolha)` | em conflito de arquivo já existente: Sobrescrever, Renomear ou Pular — e vale para os próximos. |

---

## 5. BTC VARRE — varredura de faixa

| Label | O que é |
|---|---|
| `INICIAR` / `PARAR` | começa/pausa a varredura da faixa de chaves. |
| `modo` | `aleatório`, `sequencial (do início)` ou `contínuo`. |
| `electrum (40 servidores)` | usa a lista de servidores Electrum para conferir saldo. Desmarcado = consulta em lote por blockchain.info. |
| `só com histórico` | mostra apenas chaves que já tiveram movimento. |
| barra laranja | progresso da varredura (cor do tema). |
| `hits_varredura.txt` | arquivo com as chaves que deram resultado (fica ao lado do exe). |

---

## 6. BTC SCRAPPER — arquivos do Telegram

Janela separada (botão **SCRAPPER** no watch). Toda a parte de Telegram saiu do CRACK.

| Label | O que é |
|---|---|
| `CHAT` | canal ou grupo de onde baixar (aceita `@canal`, link `t.me/...` ou id numérico). |
| `TÓPICO` | só para **fórum** (grupo com tópicos). Em canal comum fica vazio. |
| `+ fórum` | mostra/oculta o campo de tópico. |
| `DESTINO` | pasta onde os arquivos baixados serão salvos. |
| `EXT` | extensões desejadas (`dat, txt`); vazio = tudo. |
| `API ID` / `API HASH` | credenciais de **sua conta** em `my.telegram.org` → API development tools. |
| `SESSÃO` | arquivo `.session` já autorizado. Copie para a pasta do `.exe`. |
| `BAIXAR` / `LISTAR` | baixa os arquivos da aba Files / lista o que existe sem baixar. |
| `PARAR` | encerra o download em andamento. |
| `SALVAR` | grava chat, destino, ext e credenciais no `config.json`. |
| `?` | passo a passo para obter API ID, hash e sessão. |

---

## 7. BTC TEST — bancada e consultas

Cinco abas, todas de leitura, exceto quando você aperta o botão de ação.

| Aba | O que faz |
|---|---|
| `CONVERSOR` | chave privada (WIF ou hex) para todas as formas de endereço: p2pkh comprimida e não comprimida, p2sh-p2wpkh, p2wpkh, p2tr |
| `CONSULTA` | saldo e histórico de um endereço ou de uma chave, direto da rede |
| `LOTE` | muitas chaves de uma vez, com o mesmo filtro de admissão do extrator |
| `TRANSAÇÃO` | decodifica uma transação bruta: entradas, saídas, valores |
| `FERRAMENTAS` | utilitários que não pertencem a uma tela |

Consulta que falha aparece como consulta com erro, nunca como resultado vazio.

## 8. Licença

| Texto | Significado |
|---|---|
| `D-XXXX-XXXX-XXXX` | formato da chave. Criada no painel do operador. A licença é **única**: a mesma chave abre todas as ferramentas. |
| `ativa` / `Viva` | licença válida e dentro do prazo. |
| `expirada` | passou da data. A janela de renovação aparece com os planos e o QR de pagamento. |
| `revogada` | bloqueada pelo operador (estorno, uso indevido, troca de licença). |
| `hwid` | identificador da máquina. Cada licença aceita N máquinas; ao atingir o limite, a próxima máquina é recusada com aviso. |
| `dias restantes` | dias até a expiração, contados a partir do servidor, não do relógio local. |
| `lifetime` | licença vitalícia (999 dias ou mais): não vence e não decresce. |
| `versão desatualizada` | o executável é mais antigo que o mínimo exigido; o aviso traz o link do release atual. |

---

## 9. Dúvidas que aparecem sempre

**Mostrou “com histórico” e 0 BTC. Ganhei algo?**
Não. “Com histórico” quer dizer que os endereços **já tiveram** saldo e foram
esvaziados em algum momento. Saldo só aparece em `COM SALDO` / `BTC`.

**A taxa está em `auto`. Isso é seguro?**
Sim, é o recomendado. `auto` pede a estimativa ao servidor e ainda aplica piso de
1 sat/vB, teto de 400 sat/vB e limite de 12% do valor. Para valor pequeno, a
taxa cai para 1–2 sat/vB de propósito, senão o envio come a própria chave.

**Carteira cifrada: preciso da senha para ver o saldo?**
Não. As pubkeys ficam em claro no arquivo, então a triagem deriva os endereços e
consulta a rede sem senha. A senha só é necessária para **gastar** (assinar) — e
aí entra o `QUEBRAR SENHA` com hashcat.

**Quebrar senha vale a pena?**
Só se houver saldo. A regra prática: rode `TRIAR` primeiro; se o veredito for
`com historico` ou `vazia`, a senha não devolve nada.

**Onde ficam meus arquivos de estado?**

`config.json` na pasta do app; log, `sweeps.jsonl`, `servers_in_use.json` e `chaves_rejeitadas.json` em `%LOCALAPPDATA%\BTCTools` (loot). Nada de chave privada vai para servidor.

**A ferramenta guarda minhas chaves em algum lugar?**
Só nos arquivos da pasta `LOOT` da sua máquina, e apenas se você mandar exportar.
Nada sai para servidor nenhum: as consultas vão para servidores Electrum
públicos, que veem endereços e nunca chaves privadas.

---

## 10. Glossário rápido

| Termo | O que é |
|---|---|
| **sat** | satoshi: 1 BTC = 100.000.000 sats. |
| **sat/vB** | unidade de taxa: satoshis por vbyte da transação. |
| **vbyte** | tamanho da transação em bytes virtuais; define quanto de taxa ela paga. |
| **dust limit** | abaixo de ~546 sats um output é considerado pó e a rede recusa. |
| **scripthash** | identificador do endereço usado pelo protocolo Electrum nas assinaturas. |
| **mkey** | registro do `wallet.dat` que guarda a chave-mestra cifrada e as iterações. |
| **ckey** | registro do `wallet.dat` com a chave privada cifrada e a pubkey em claro. |
| **hashcat 11300** | modo do hashcat que quebra senha de `wallet.dat` (Bitcoin/Litecoin Core). |
| **P2PKH / P2SH-P2WPKH / P2WPKH** | os três formatos de endereço: `1…`, `3…` e `bc1q…`. |
| **hwid** | impressão digital do hardware usada para prender a licença à máquina. |


## Bandeja (tray) e filtro de chaves

- **Um ícone para a suíte inteira**, com o nome `BTC-Tools`. Ele aparece assim que qualquer
  ferramenta abre e fica sempre na área de notificação visível.
- **Clique direito** abre o menu com as ferramentas abertas: `Exibir`, `Minimizar` e `Fechar`.
  O `Fechar` encerra a ferramenta direto, sem passar pelo diálogo de minimizar/fechar.
- **Minimizar no tray** decide apenas o que o X faz; não interfere no ícone.
- **Filtro de recência**: cada chave aparece como `prefixo…sufixo - endereço` e o veredito
  sempre traz a data: `ACEITA (último movimento em 2026-11-09 (29d))`.
- **Nenhuma chave é recusada sem prova**: a recusa exige cinco servidores Electrum
  independentes sem movimento e uma segunda opinião de fonte independente. Basta um servidor
  apontar movimento para a chave continuar monitorada.
- Chave com histórico e data não retornada pelos servidores **não é recusada**: continua
  monitorada e a data é buscada na própria transação.
