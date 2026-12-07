# CHANGELOG

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) · Versionamento semântico.


## [3.2.83] — 2026-12-07

### Corrigido
- **Janela ADD KEYS** abre completa: o teste de admissão, o campo de dias e o botão
  `VERIFICAR E ADICIONAR` não apareciam por um erro na construção.
- A janela dimensiona pelo conteúdo e centraliza, em vez de geometria fixa.
- A janela passou a ser coberta pelo checklist de entrega (título, tamanho, tema, barra
  de título escura e botão principal).

## [3.2.81] — 2026-12-07

### Adicionado
- **Aviso quando sai versão nova**, com `BAIXAR` e `DEPOIS` — o app continua funcionando
  enquanto a janela está aberta.
- **Opção "exibir apenas em atualizações obrigatórias"** no aviso: marcada, ele só volta
  quando a versão for realmente exigida.

## [3.2.79] — 2026-12-07

### Adicionado
- **Aviso de versão nova**: o app consulta a última versão publicada e mostra uma janela
  pequena, sem bloquear, com `BAIXAR` e `DEPOIS`.
- **Caixa "exibir apenas em atualizações obrigatórias"** dentro do aviso: marcada, o
  aviso só volta quando a própria licença exigir uma versão mais nova.

### Observações
- O endpoint de versão serve só para o aviso. O bloqueio continua sendo a versão mínima
  da licença, conferida na validação.

## [3.2.77] — 2026-12-07

### Corrigido
- **Fim do "verificação de licença vencida" com o servidor no ar**: quando o endpoint de
  versão não responde, o guarda revalida a licença pelo endpoint de validação e segue
  funcionando.
- **Botão TENTAR DE NOVO responde**: mostra `VERIFICANDO...` e, em falha, escreve o
  motivo na janela em vez de não fazer nada.
- O nome da ferramenta vai dentro do estado local assinado, para a revalidação saber
  qual ferramenta consultar.

## [3.2.76] — 2026-12-07

### Corrigido
- **Cabeçalho do WHAT'S NEW sempre visível**: a janela de aviso traz o próprio rótulo
  (`WHAT'S NEW x.y.z`) acima do corpo, em vez de uma linha vazia.
- **Notas geradas sem markdown**: títulos `###` e marcadores `**negrito**` não vazam
  mais para a janela.
- **Notas no idioma certo**: o gerador lia um `CHANGELOG.en.md` congelado, então o texto
  em inglês podia cair no lugar do português.

## [3.2.74] — 2026-12-07

### Corrigido
- **Extrator e Crack classificam o arquivo da mesma forma**: um `.dat`/`.wallet` sem
  assinatura Berkeley DB é ignorado com `skipped (not BDB)` em vez de ser lido como
  lista de chaves em texto. Uma regra só, nos dois tools.

## [3.2.72] — 2026-12-07

### Corrigido
- **Janelas de diálogo dimensionam pelo conteúdo** — os botões de ação não ficam mais
  fora da moldura em mensagens longas.
- **Títulos**: cada janela tem o seu; a de notas mostra `WHAT'S NEW x.y.z` em vez de um
  título genérico.
- **Crack: filtro de coluna** cabe os botões (320x470).
- **Extrator: tabela de resultados** segue o tema escuro (o tema nativo pintava o campo
  de branco).
- **Contadores do extrator** seguem acumulando quando a varredura passa para o próximo
  arquivo.

## [3.2.69] — 2026-12-07

### Corrigido
- **Contadores do extrator seguem acumulando** quando a varredura passa para o próximo
  arquivo — antes voltavam a zero e escondiam o total de histórico.
- **Títulos das janelas**: a janela de notas mostra `WHAT'S NEW x.y.z` em vez de um
  título genérico, e cada diálogo tem o seu próprio título.

## [3.2.68] — 2026-12-07

### Adicionado
- **Extrator: filtros por coluna na tabela de resultados** — clique no cabeçalho, marque
  os valores e a tabela se redesenha; o funil indica a coluna filtrada.
- **Extrator: exportar CSV** — grava as linhas visíveis, já com os filtros aplicados.

### Corrigido
- **Contador de histórico** podia ficar zerado quando a chave vinha do cache local.

## [3.2.66] — 2026-12-07

### Alterado
- **Janela de pagamento**: mensagens mais claras quando o pagamento ainda não pode ser
  confirmado, e link direto para o grupo de suporte.

## [3.2.64] — 2026-12-07

### Alterado
- **Triagem no extrator antes de extrair**: a carteira é pulada quando é marcada como
  falsa, quando várias carteiras compartilham as mesmas chaves públicas (mesmo molde)
  ou quando não tem histórico nem saldo — não se perde tempo verificando chave que não
  pode pagar.

## [3.2.63] — 2026-12-07

### Adicionado
- **Pagamento por cartão (Stripe)**: quatro planos — 7 dias, 30 dias, 1 ano e vitalício.
- **Filtro da coluna BTC por condição**: `>`, `>=`, `=`, `<=`, `<` e faixa.
- **Seletor de idioma na primeira execução**, inglês (en-US) pré-selecionado.

### Corrigido
- **Ação de confirmação centralizada abaixo dos botões de plano** (quebrava a grade
  de duas colunas) e sem preços nos botões.
- **Janela de notas cabe na tela**: o teto de altura acompanha o monitor.
- **Janela do crack saía branca**: o tema nativo do Windows ignora a cor do campo;
  passou para o tema `clam` com estilo próprio. Idem barras de rolagem, campos
  somente leitura e check buttons.
- **PARAR não fazia nada no CHECK**: agora encerra as conexões em uso e para o trabalho;
  no extractor o PARAR fecha os pools e devolve a interface.
- **Botão PARAR desabilitado durante o CHECK**: um widget duplicado mantinha o visível
  desabilitado.
- **Véu de janela desabilitada**: um bloqueio usava `attributes("-disabled")`, que deixa
  a janela pálida no Windows.
- **Janela de resumo travava a ferramenta**: a passagem de agrupamento rodava na thread
  da interface.
- **wallet.dat lido sem `bitcoin-wallet.exe`**: leitor nativo do Berkeley DB.

## [3.2.35] — 2026-12-06

### Corrigido
- **Coluna TRUST sem resultado provisório**: cada linha é desenhada uma única vez,
  já com o veredito final (FAKE / REAL / VAZIA), decidido com os dados da própria
  carteira — não espera o fim da varredura nem outra linha.
- **Carteira FAKE não soma BTC** no total.
- **Título das janelas no tema escuro**: o atributo DWM é reaplicado depois que a
  janela aparece (antes disso o Windows ignorava e o título saía branco).
- **Janela de resumo** abre inteira: o tamanho vem do conteúdo, não de geometria
  salva.

### Adicionado
- **SALVAR RELATORIO** no CRACK: CSV em `loot\relatorio_AAAAMMDD_HHMMSS.csv`.
- Janelas principais **maximizadas**, sem reduzir.
- Idioma inicial **en-US**; PT-BR só quando escolhido no WATCH.
- Notas da versão uma vez por versão, com marca em `%LOCALAPPDATA%\BTCTools\notas.json`
  (trocar idioma não reabre).
- Checklist item 20: abre **todas** as janelas e reprova tamanho, conteúdo, tema e
  barra de título (estado real do DWM).

## [3.2.24] — 2026-12-06

### Adicionado
- **Guarda de versão e licença**: verifica na abertura da ferramenta, nos botões
  principais, ao minimizar/restaurar e a cada 120 segundos. Havendo versão nova,
  abre janela persistente (sem fechar pelo X ou ESC) e o uso fica bloqueado até
  atualizar ou fechar o app.
- **Estado local assinado** (`lic.dat`) vinculado ao hardware: detecta arquivo
  editado, copiado de outra máquina, verificação vencida e relógio adiantado ou
  atrasado.

### Alterado
- Sem conexão com o servidor, o app só libera com verificação recente (30 min);
- Endpoint público `GET /v1/versao` informa versão publicada, mínima e se a
  atualização é obrigatória.

## [3.2.21] — 2026-12-06

### Corrigido
- **Linha verde sem senha**: ao esgotar a wordlist no brute force, a carteira era
  marcada `OPEN` sem senha (o retorno 1 do hashcat era tratado como senha
  encontrada). Agora só vira `OPEN` com a senha recuperada; a senha é lida da
  linha do potfile correspondente ao hash daquela carteira.
- **Aviso de versão antiga ao fechar**: o encerramento da tool ia ao servidor sem
  a versão e o painel registrava `versao_antiga`. O fechamento passa a informar a
  versão, e o servidor não compara versão que não foi declarada.

### Alterado
- Janelas abrem centralizadas na primeira execução; a memória de posição vale a
  partir da segunda.
- Notas da versão aparecem uma vez a cada versão publicada, com o texto do
  CHANGELOG daquela versão.

## [3.2.17] — 2026-12-06

### Alterado
- Coluna `REAL/FAKE` renomeada para **TRUST**.
- **TRUST** passa a mostrar `REAL`, `FAKE` ou `VAZIA` / `EMPTY`; antes mostrava
  `REAL` em toda linha.

### Corrigido
- Carteira **cifrada com zero movimento** ficava `ENCRYPTED`; agora vai para
  `VAZIA` / `EMPTY` em vermelho. A regra vale para cifrada e para carteira sem
  senha: zero movimento, zero histórico, linha vazia.

## [3.2.16] — 2026-12-06

### Adicionado
- **Ações na carteira aberta**: duplo clique abre a senha em campo somente
  leitura com botão de copiar; menu de contexto com ver senha, copiar senha,
  enviar para o extract e extrair chaves; botão ENVIAR PARA EXTRACT na barra.

### Corrigido
- **Coluna REAL/FAKE** passa a mostrar `VAZIA` / `EMPTY` quando nenhuma chave
  tem histórico.
- **Verde indevido**: carteira cifrada aparecia como `OPEN` mesmo sem senha
  quando o registro de chave mestra não era lido. Agora `OPEN` verde exige senha
  encontrada ou histórico comprovado.
- **Senha na linha**: após a quebra, a linha mostra `OPEN / PASS:<senha>`.

## [3.2.14] — 2026-12-06

### Adicionado
- **TOKENLIST**: gera candidatos a partir da senha provável (maiúsculas, leet,
  anos, símbolos, separadores e palavras do português). Entra **antes** da
  wordlist; a wordlist continua sendo a principal.
- **EXTRAIR CHAVES**: decifra e exporta as chaves da carteira cuja senha foi
  encontrada, com endereço e chave privada, em arquivo na pasta de estado.
- **Classificação por molde**: carteiras que compartilham a maior parte dos
  endereços são marcadas como forjadas; as sem histórico em nenhuma chave são
  marcadas como vazias (`VAZIA` / `EMPTY`).

### Corrigido
- **Quebra no CPU**: o par chave-pública/chave-cifrada era emparelhado na ordem
  errada, e nenhuma senha era aceita. Agora a chave cifrada é lida do registro
  anterior ao da pubkey.
- **Status por linha**: `OPEN` (verde) só com histórico ou com senha achada;
  `VAZIA` e `FAKE` em vermelho; `ENCRYPTED` em amarelo.

### Segurança
- Wordlist e tokenlist são tratadas como dado: tamanho, NUL, cabeçalho
  executável e tamanho de linha validados antes do uso.

## [3.2.8] — 2026-12-06

### Adicionado
- **CRACK: status por linha** — `OPEN` (verde: sem senha ou senha já encontrada),
  `ENCRYPTED` (amarelo: cifrada, senha pendente), `NO HASH` e `NO BDB` (vermelho).
  A linha vira `OPEN` no instante em que a senha é recuperada.
- **CRACK: coluna `PASS/SALT`** — `YES/YES` (com salt), `YES/NO` (sem salt),
  `YES/-` (salt desconhecido), `NO/-`, `-/-`.
- **CRACK: coluna `PASTA`** com o diretório da carteira.
- **CRACK: barra de progresso** entre os botões e a lista — etapa, `testadas / total`
  e `senha/s`, na cor do tema, igual à do extrator.
- **CRACK: motor GPU/CPU** — GPU usa a aceleração da placa; CPU permite escolher de
  1 a 16 threads. Carteira sem salt muda para CPU automaticamente.
- **CRACK: seleção em série** — marcar linhas (☐/☑) quebra uma após a outra;
  selecionar a linha já marca.
- **`wordlist.txt` junto do executável** (67.830 senhas, texto puro). O cliente
  pode substituir o arquivo ou apontar outro pelo botão **WORDLIST**.

### Corrigido
- **Carteira moderna era lida como antiga**: o registro `mkey` passou a ser lido
  por inteiro (chave cifrada, salt, método e iterações). Antes o salt saía vazio e
  a carteira aparecia como "não pode ser quebrada".
- **Varredura recursiva** no CHECK: entra em todas as subpastas da pasta apontada.
- **PARAR** interrompe a quebra de verdade, inclusive no motor GPU.
- **Versão** deixou de ser constante fixa: cada build incrementa e o app lê o
  arquivo `VERSION`.
- **Licença** responde em menos de 2 s mesmo com o domínio indisponível.

### Segurança
- A wordlist é tratada como **dado**: tamanho, NUL, cabeçalho executável e tamanho
  de linha são validados antes do uso; nada do arquivo vira comando.

## [3.2.0]

### Mudado
- **Licença única**: a mesma chave abre todas as ferramentas. O servidor não recusa
  mais por ferramenta; o painel perdeu a coluna "ferramentas", o botão "tools" e os
  checkboxes de ferramenta.
- **`loot/` saiu da pasta do exe**: log, cache de servidores em uso e estado do motor
  ficam em `%LOCALAPPDATA%\BTCTools\loot` (gravavel mesmo em pasta somente leitura).
  A primeira abertura copia os arquivos antigos uma vez.

### Corrigido
- WATCH não revalida mais chaves já recusadas: a lista fica em `chaves_rejeitadas.json`,
  é lida antes de consultar a rede e o add-keys também grava nela.
- WATCH: chave sem data comprovada não entra no monitor (ACEITA/RECUSADA/FALHA).
- Extractor: progresso da consulta de histórico a cada 500 endereços, com rótulo.
- Traduções do log do watch auditadas (0 linhas em português).
### Adicionado
- CRACK: clicar numa carteira cifrada na tabela seleciona o alvo; QUEBRAR usa só ela.
- WATCH: botão RECHECK (na tela) e EXPORTAR CHAVES (backup WIF+endereço).
## [3.1.50] — 2026-12-05

### Adicionado
- WATCH: status ACEITA/ACCEPTED (verde) no hot load, com data do último movimento e dias.
- WATCH: política de admissão "quente" — trocar o radio vale no próximo scan, com o monitor rodando.
- EXTRACTOR: radios na ordem histórico recente (padrão) → com histórico → com saldo.
- Barra de progresso na cor do tema (laranja/ouro) no extrator e na varredura.

### Corrigido
- Traduções do watch: `hot: filter … (N removed)`, `file changed: … -> hot load`, `received … ACCEPTED/REJECTED`.

## [3.1.49] — 2026-12-05

### Corrigido
- "iniciar com o Windows" vinha marcado por entrada órfã apontando para python/venv; agora nasce
  desmarcado e só conta se apontar para o exe atual.
- Ao marcar, cria o atalho `BTC Tools.lnk` na pasta Iniciar (visível em Configurações), via PowerShell.
- "minimizar no tray" passa a ser a única opção marcada por padrão.

## [3.1.48] — 2026-12-05

### Corrigido
- EXTRACTOR: a fila de eventos misturava tuplas de 2 e 4 itens e derrubava a atualização da janela
  (barra travada, tabela parada). Agora aceita os dois formatos.
- Progresso também nas chaves inválidas.
- Duplicadas contadas pela chave privada: `keys2.txt` 11.430 linhas → 2.970 chaves reais.
- CRACK: REAL/FAKE sem depender do `bitcoin-wallet.exe` (leitura nativa do Berkeley DB).

### Adicionado
- SOBRE consulta o servidor a cada clique (dias restantes ou lifetime).
- "sempre no topo" desmarcado por padrão em todas as tools.

## [3.1.47] — 2026-12-05

### Adicionado
- Licença vitalícia: 999 dias ou mais vira `lifetime` (servidor, painel e app).

### Corrigido
- CRACK marcava tudo como FAKE quando faltava o `bitcoin-wallet.exe`.
- EXTRACTOR lia só 6 arquivos de texto (13 mil chaves); agora lê todos os legíveis (55 arquivos,
  107 mil chaves) e entende dumps JSON do pywallet.
- Layout da varredura em duas linhas (em EN estourava a largura).

## [3.1.46] — 2026-12-04

### Adicionado
- BTC SCAN integrada ao padrão das tools (ícone, barra escura, i18n, log traduzido, memória de janela).
- Memória de posição em TODAS as janelas, inclusive diálogos.
- Tela de ativação centralizada e traduzida.

## [3.1.45] — 2026-12-04

### Corrigido
## [3.1.44] — 2026-12-04

### Mudado

- `loot/` saiu da pasta do exe: log, cache de servidores em uso e estado do motor
  agora ficam em `%LOCALAPPDATA%\BTCTools\loot` (gravavel mesmo com o app em pasta
  somente leitura). A primeira abertura copia os arquivos antigos uma vez.

### Adicionado
- **Memória de janela em todas as tools** (watch, crack, extract e varredura): guarda
  geometria **e** estado maximizado em `dados/janela.json`. Fechar maximizado reabre
  maximizado; maximizar em qualquer momento já grava o estado (não depende de fechar
  pelo X); ao restaurar, volta para a última posição normal.

## [3.1.43] — 2026-12-02

### Adicionado
- **Card SERVIDORES** no BTC WATCH, antes do card de chaves: `ativos/total` do ciclo
  de descoberta.

### Alterado
- BTC CRACK: botão **VERIFICAR / CHECK** (era TRIAR); cores por linha com prioridade
  **FAKE vermelho** sobre qualquer outro estado; `com histórico` verde, `com saldo` dourado;
  `mkey` e `read only` vermelhos.
- BTC EXTRACT: botão da pasta virou **ABRIR SAIDA / OPEN OUTPUT** e entrou **SAIR / EXIT**.
- Legendas e logs do crack traduzidos no EN-US (legenda MOV/REAL-FAKE/PASS, contagem de
  arquivos, `skipped (not BDB)`).

## [3.1.42] — 2026-12-02

### Corrigido
- **Descoberta de servidores com apenas 1 resultado**: as duas listas remotas de
  terceiro passaram a responder 404 e sobravam os seeds fixos. Agora o app carrega
  uma **lista base embutida** (centenas de servidores) e usa a rede apenas para
  somar peers novos.

### Adicionado
- `forks/atualizar_servidores.py`: regenera a lista embutida a partir das fontes
  de terceiro (1209k), da lista curada do projeto e dos servidores usados por
  builds anteriores. Roda antes de cada empacotamento.

## [3.1.41] — 2026-12-02

### Corrigido
- **Log do BTC WATCH em EN-US**: o painel traduz as mensagens do motor por
  glossário, cobrindo linhas com valores no meio — leitura de arquivo, filtro,
  cache, descoberta, contagem de chaves/endereços, verificação, registros e
  rejeições. Em pt-BR nada muda.

## [3.1.40] — 2026-12-02

### Adicionado
- **Barra de progresso** no BTC EXTRACT, discreta, logo abaixo do log de status.
- **VELOCIDADE** em faixa própria no BTC EXTRACT e no BTC CRACK (antes ficava
  fora da área visível na barra de ações), com o nível traduzido no EN-US.

### Corrigido
- Log do BTC WATCH em EN-US: descoberta, worker e verificação
  (`discovery: 791 OK / 16 failed in 79s`, `worker at …`, `checked … -> REJECTED`).
- Textos do extrator em EN-US: `Diretório`, `chave i/total`, `GRAVADA`,
  `tem histórico / sem histórico`, `nova(s)`, mensagem de chave fora da curva.
- Log do BTC CRACK traduzido: `fim: N carteira(s), N chave(s), N pulada(s)`.
- BTC WATCH: a linha de destino/fee/conexão usa uma única fonte e tamanho.

## [3.1.37] — 2026-12-02

### Adicionado
- **Filtros por coluna no BTC CRACK** (estilo Excel): clique no cabeçalho, escolha
  valores com caixas de seleção ou digite um termo livre. Filtros combinam entre
  colunas; o cabeçalho mostra `▼` quando o filtro está ativo.
- **Botão ARQUIVO** no BTC CRACK: verifica um `wallet.dat` sozinho, sem varrer a pasta.
- **Coluna REAL/FAKE**: termômetro de autenticidade antes do status, com sete
  checagens locais (Berkeley DB, versões, mkey, pubkeys em secp256k1, hdchain,
  bestblock, orderposnext). Falha crítica marca `FAKE` com o motivo.
- **Coluna PASS**: `YES` carteira com senha, `NO` carteira em claro, `?` ilegível.
- **VELOCIDADE** no BTC CRACK e no BTC EXTRACT: LENTO / NORMAL / RÁPIDO,
  gravada em disco e aplicada na próxima execução.

### Alterado
- `C/HIST` → `MOV`; `VEREDITO` → `STATUS`; colunas numéricas centralizadas.
- BTC CRACK: verificação de carteiras passou a consultar em várias conexões.
  Medido: 17 → 41 → 80 endereços/s (LENTO/NORMAL/RÁPIDO).
- BTC EXTRACT: verificação de chaves 4,9 → 20,7 chaves/s no modo NORMAL.

### Corrigido
- Logs em EN-US: `verificando`/`checking`, `valid`/`with_hist`/`with_balance`/`stored`
  e os status do BTC CRACK (`WITH BALANCE`, `with history`, `empty`, `no address`,
  `no mkey`, `not BDB`, `read only`).

## [3.1.33] — 2026-12-01

### Corrigido
- **Chaves que já estavam em monitoramento não passavam pela verificação.**
  Só as chaves adicionadas naquele momento eram conferidas; as que já estavam no
  arquivo ficavam apenas sendo observadas. Agora, alguns segundos após abrir, o
  app confere o arquivo uma vez por execução
  (`N chave(s) monitorada(s): conferindo uma vez`).
- **Estado local de sincronização bloqueava reenvios.** Uma marca local antiga
  fazia o app considerar o item como já enviado, mesmo quando o servidor não
  tinha o registro. A marca deixou de ser consultada; o servidor deduplica por
  conta própria e responde quantos registros gravou.
- **`AttributeError` na abertura.** Um método novo foi declarado na classe
  errada do arquivo de interface: compilava, passava no pyflakes e derrubava o
  app em `__init__` (`'_tkinter.tkapp' object has no attribute ...`). O método
  foi movido para a classe que o chama, conferido por AST.

### Ferramentas
- **Checklist, item 12 (interface abre)**: passou a ler o `stderr` do executável
  e reprovar qualquer `Traceback`, além de reprovar processo que termina
  sozinho. Antes ele contava janelas do sistema, então uma janela de outro
  programa dava `ok` com o app travando na inicialização.
- **Publicação**: `gh release create` com tag existente não substitui o arquivo
  publicado. A release é apagada e recriada, garantindo que o binário no ar seja
  o mesmo do checklist.

## [3.1.26] — 2026-12-01

### Adicionado
- **Botão VARRE** na barra do BTC WATCH: abre a varredura de faixa dentro do
  mesmo executável (modo `--varre`), sem arquivo extra e sem exe separado.
- Motor de varredura e tela entram no **blob cifrado** como qualquer módulo.

### Corrigido
- **BTC EXTRACT truncava a política**: a janela tinha 840 px e o conteúdo pedia
  859, cortando "com histórico". Agora dimensiona pelo conteúdo (875x732).
- **Política em rádio** no lugar do `OptionMenu` (fonte/altura próprias do Tk):
  `Segoe UI 9`, fundo `#161b22`, texto `#c9d1d9`, rótulos em minúsculas.
- Varredura grava `hits_varredura.txt` e `estado_varredura.json` **ao lado do
  exe** — antes iriam para a pasta temporária do bundle e sumiam ao fechar.

### Adicionado (verificação)
- **Checklist visual** (`forks/verificar_visual.py`): abre cada janela e confere
  elemento por elemento (visível, dentro da área, cor na paleta) + PNG de cada.

## [3.1.25] — 2026-12-01

### Corrigido
- **BTC EXTRACT truncava a política**: a janela tinha 840 px e o conteúdo pedia
  859, cortando o rótulo "com histórico". Agora a janela nasce com o tamanho do
  conteúdo (875x732) e mínimo coerente.
- **Política em rádio**: era um `OptionMenu` (fonte e altura próprias do Tk, fora
  do padrão). Passou a três rádio no mesmo estilo do BTC WATCH — `Segoe UI 9`,
  fundo `#161b22`, texto `#c9d1d9`, rótulos em minúsculas.

### Adicionado
- **Checklist visual** (`forks/verificar_visual.py`): abre cada janela de verdade
  e confere **elemento por elemento** — visível, dentro da área, cor na paleta —
  além de gravar PNG de cada uma. Hoje: 5 janelas, 24 ok, 0 falha.

## [3.1.24] — 2026-12-01

### Adicionado
- **VERIFICAR CHAVE** no BTC EXTRACT: cola-se um WIF, hex de 64 caracteres ou
  endereço e sai o **dossiê completo** — hex, WIF comprimido e não comprimido,
  os três endereços (P2PKH comprimido, P2PKH não comprimido e P2SH-segwit), com
  saldo, número de transações e data da última. Consulta pela cadeia Electrum
  (pool rotativo, 25 req/s) e grava o dossiê em `dossie.txt` na pasta de saída.
- Reprocessa chave de dump sem varrer nada: é a verificação pontual que faltava
  para o caso "essa chave tem dinheiro?".

## [3.1.23] — 2026-11-30

### Corrigido
- **Janela SOBRE refeita**: os três botões agora são idênticos (mesmo fundo,
  mesma cor de texto, mesma largura) e em **caixa alta**. O rodapé é reservado
  antes do conteúdo, então nada fica encostado na borda, e a janela passou a
  dimensionar pelo próprio conteúdo.
- **Nenhuma caixa branca do sistema** em nenhuma das três ferramentas: os
  avisos que usavam `messagebox` (extrator e monitor) abrem no modal escuro; a
  confirmação de troca de rede ganhou diálogo próprio no tema.
- **Nenhum diálogo prende o app**: removido o `grab_set` dos dois diálogos que
  ainda o usavam (conflito de arquivo e confirmação de rede).
- Cor `#d8a32a` (fora da paleta) trocada pela cor de aviso padrão.

### Adicionado
- **Checklist de aparência** no verificador de entrega (item 13): caixa branca
  do sistema, widget sem `bg`/`fg`, cor fora da paleta e diálogo que prende o
  foco. Hoje: 21 ok, 0 falha.

## [3.1.22] — 2026-11-30

### Adicionado
- **Janela NOTAS DA VERSÃO** na primeira abertura, com a lista simples do que
  mudou. Ao fechar, o app grava `changelog: true` no config e não abre mais.
- **Botão ABRIR TICKET** na janela SOBRE, levando a
  `github.com/blackunixteam/BTC-Tool/issues/new/choose`. Rótulo e texto nos dois
  idiomas (PT-BR / EN-US) conforme a seleção.

### Alterado
- Filtros de admissão ajustados para o comportamento atual da verificação.

## [3.1.20] — 2026-11-30

### Corrigido
- **Chave com saldo entra sempre no BTC WATCH.** O filtro de admissão agora decide
  apenas o histórico; qualquer chave com saldo é aceita, qualquer que seja a
  política escolhida, e o log informa quantas entraram e o total em sats.
- **Removida a opção “com saldo”** do teste de admissão: ela existia para filtrar
  o que já entra sem filtro.
- **Alinhamento do `fee`** no BTC WATCH: valor com largura fixa e alinhado à
  direita, então `auto` e `12.5` não deslocam mais o rótulo.
- **Menu de política do BTC EXTRACT**: a largura passou a ser medida pelo maior
  rótulo — “com histórico” não é mais truncado.

## [3.1.19] — 2026-11-30

### Alterado
- Título do aviso na **mesma cor de título das demais janelas** (`#f0b72f`),
  tanto em português quanto em inglês.

## [3.1.18] — 2026-11-30

### Corrigido
- **Nenhuma caixa branca do Windows no BTC CRACK.** Os erros de validação
  (chat ausente, pasta inexistente) e o plano B do help do Telegram usavam o
  `messagebox` nativo, que é claro e ignora o tema. Agora todos abrem no mesmo
  modal escuro.
- Se o modal em si falhar, a rede de segurança também é uma janela escura com
  barra de título no tema — não mais uma caixa branca do sistema.

## [3.1.17] — 2026-11-30

### Corrigido
- **Barra de título branca no aviso**: o `DwmSetWindowAttribute` era aplicado
  antes da janela ficar visível e o Windows ignorava. Agora a janela é
  deiconificada, o atributo é aplicado e repetido 300 ms depois; se o DWM
  recusar, tenta de novo em 200 ms.
- `transient()` estava **escondendo o aviso** (estado `withdrawn`): a janela é
  reexibida no fim da montagem.

## [3.1.16] — 2026-11-30

### Alterado
- A janela de aviso agora **nasce com o tamanho do próprio conteúdo** — cabe os
  passos inteiros do help e o botão FECHAR, sem barra de rolagem.
- A rolagem só aparece quando o conteúdo passa da altura da tela (último recurso).

## [3.1.15] — 2026-11-30

### Corrigido
- **Janela de ajuda (?) do Telegram piscava e sumia**, e depois o BTC CRACK ficava
  travado, só resolvendo finalizar pelo gerenciador de tarefas. Duas causas:
  o modal era maior que a tela e a barra de botões era desenhada por último,
  ficando fora da área visível; e o `grab_set` prendia o foco num diálogo sem
  botão de fechar acessível.
- Removido o `grab_set`: o app não fica mais preso atrás do aviso.
- Falha do modal passou a gravar o traceback no log, em vez de sumir calada.

## [3.1.14] — 2026-11-30

### Adicionado
- **Botão QUEBRAR SENHA** no BTC CRACK. Antes a triagem identificava a carteira
  cifrada e parava por aí; agora ela guarda o hash no formato do **hashcat modo
  11300** e o botão envia esse hash ao hashcat com a wordlist escolhida, com
  `--status` no log. Sem hashcat na máquina, o app mostra o comando exato.
- Os hashes ficam em `loot\hashes_wallet.txt` e o `hashcat.pot` na mesma pasta.

### Corrigido
- **Ícone da janela**: o `iconphoto` era aplicado antes da janela ser mapeada e
  o Windows trocava pelo ícone padrão no primeiro paint. Agora é reaplicado
  350 ms depois.
- Checklist de entrega passou a validar a **cor do ícone do exe** (laranja do
  logo), não apenas a existência do recurso — era o furo que deixou passar um
  ícone errado.

## [3.1.13] — 2026-11-30

### Alterado
- **Sessão do Telegram mora ao lado do executável.** O app não depende mais de
  uma pasta fixa (`D:\Tools\tg-files`): basta o arquivo `sessao.session`
  dentro da pasta do `BTC-Watch.exe`. O campo aceita caminho absoluto, nome
  simples (`sessao.session`) — que resolve contra a pasta do exe — ou fica
  vazio para usar o padrão da pasta do executável.
- **Arquivo `.env` também é lido da pasta do executável** para preencher API ID
  e API HASH automaticamente.
- Texto de ajuda (botão **?**) atualizado: explica que a sessão é a prova de
  login, que deve ser copiada para a pasta do exe e que o campo aceita caminho
  absoluto ou só o nome do arquivo.

### Corrigido
- Caminho relativo digitado no campo era resolvido contra a **pasta de
  trabalho**, que muda conforme o atalho usado para abrir o programa. Agora
  resolve sempre contra a pasta do executável.

## [3.1.12] — 2026-11-30

### Alterado
- **Telegram mais simples**: o campo de tópico ficou recolhido atrás do link
  **+ fórum** — canal comum baixa tudo sem preencher nada além do chat. Antes,
  quem digitava o nome da aba “Files” ali recebia erro e não baixava nada.
- **Campo EXT** ao lado do destino: `dat` por padrão (só o que a triagem usa),
  aceita lista (`dat,txt`) e vazio baixa tudo. Reduz um canal de 51 arquivos /
  6,43 GB para 2 arquivos quando o interesse é `.dat`.
- API ID e API HASH vêm **preenchidos do `.env` do tg-files** quando o config
  está vazio; a sessão é apontada automaticamente para `sessao.session`.
- Botão **?** ao lado das credenciais explica passo a passo onde pegar
  `api_id`/`api_hash` (my.telegram.org) e o que é o arquivo de sessão.

### Corrigido
- **Duas execuções ao mesmo tempo** travavam a sessão (`database is locked`) e a
  janela não dizia nada. Agora a segunda é recusada com aviso claro.
- Erros do Telegram traduzidos: `ChannelPrivateError` e `FloodWait` viram
  “o Telegram recusou a busca agora, aguarde 1 a 2 minutos”.
- **Modal de aviso dentro do app** retornava sem esperar ser fechado
  (faltava `wait_window`), então a janela de ajuda sumia por trás.

## [3.1.11] — 2026-11-29

### Alterado
- A janela de renovação ficou separada por idioma: um bloco **como renovar
  (português)** e outro **how to renew (english)**, cada um com seus passos —
  antes o texto misturava os dois na mesma linha.
- A caixa do aviso mostra o que aconteceu e quando: *"sua licença venceu em
  dd-mm-aaaa / seu acesso foi bloqueado"*.
- A chave aparece inteira no aviso, junto do vencimento em `dd-mm-aaaa`.

### Adicionado
- O botão **RENOVAR NO TELEGRAM** leva a chave no link
  (`t.me/...?start=CHAVE`): o bot vincula a licença ao Telegram do cliente e já
  abre o menu com ela selecionada — sem digitar nada.
- Botão **COPIAR CHAVE / COPY KEY** para quem usa o Telegram Web.
- Orientação no próprio aviso: no Telegram Web, enviar `/start` com a chave.

## [3.1.10] — 2026-11-29

### Corrigido
- **A versão enviada ao servidor vinha do `config.json`.** Sem esse arquivo o app
  se declarava `1.0.0`, o servidor o tratava como cliente antigo e respondia com
  texto puro em vez do modal — resultado: aviso sem estilo, sem ícone e, em
  alguns casos, processo sem janela. Agora a versão vem da constante do próprio
  executável.
- **Avisos em janela única**: versão desatualizada, licença vencida, revogada,
  chave inválida e limite de máquinas usam o mesmo modal escuro, com o ícone do
  aplicativo e a chave mascarada.
- **A janela mede o próprio conteúdo**, em vez de altura fixa — a lista de
  planos aparecia cortada.
- Fechamento correto do processo depois do aviso.

### Adicionado
## [3.1.5] — 2026-11-29

### Adicionado
- Aviso de **versão desatualizada** em **janela modal bilíngue**, com a versão
  instalada, a versão mínima exigida e botão que abre a página de download.
- Clientes anteriores a esta versão recebem a mesma mensagem como texto na
  validação, então o aviso aparece legível mesmo sem o modal.
- **Menu de idioma** (`PT-BR` / `EN-US`) na tela principal. A escolha é gravada no
  perfil da rede ativa e vale para BTC WATCH, BTC EXTRACT e BTC CRACK, que passam
  a abrir já traduzidos.
- **Seletor de rede** `REDE: MAINNET` / `REDE: TESTNET`. Cada rede tem arquivo de
  configuração próprio (`config_mainnet.json`, `config_testnet.json`) e arquivos de
  chaves separados; trocar de rede não mistura nem perde destino configurado.
- **Troca do endereço de destino pelo app**, com validação da rede ativa: endereço
  malformado ou de outra rede é recusado antes de salvar.
- **Verificação de rede da chave na importação**: WIF de testnet é recusado em
  mainnet e WIF de mainnet é recusado em testnet, com o motivo no relatório.
- **Teste de admissão "sem filtro — chave limpa"**: aceita chave válida sem
  consultar histórico nem saldo.
- **Diagnóstico de carteira** no BTC CRACK (botão DIAGNOSTICAR) e no BTC EXTRACT:
  classifica `wallet.dat` em real, suspeita ou falsa, comparando pubkey e privkey
  registro por registro e contando válidos e inválidos.
- **Status de conexão coerente**: sem chave carregada o indicador fica neutro, em
  vez de exibir erro.

### Corrigido
- Contadores, legendas de admissão, colunas e botões do extrator e do crack
  permaneciam em português no modo inglês; acentos escapados escapavam da tradução.
- Extrator e crack não encontravam a configuração ao rodar como executável e
  ficavam sempre em português.
- Janela de fechar e janela SOBRE não eram traduzidas.
- Rótulo de fase ficava preso em "zero chaves" depois de carregar chaves.
- Chaves aceitas eram gravadas no arquivo da rede errada quando a rede ativa era
  testnet, deixando o contador em zero.
- Busca de servidores mainnet era disparada em modo testnet.

### Mudado
- Todos os rótulos de admissão passaram a minúsculas nos dois idiomas.
- Fonte do contador de atividade unificada; largura do seletor de exportação
  aumentada para não truncar "com histórico".

## [2.4.3] — 2026-11-29

### Adicionado
- **Aba SOBRE** com versão, situação da licença e endereço de doação (botão copiar).
- **Pergunta ao fechar**: a janela oferece `MINIMIZAR` (o monitoramento continua na
  bandeja) ou `FECHAR` (o monitoramento para). O aviso em vermelho aparece apenas
  quando há chave carregada.
- **Recarga imediata de chaves** ao adicionar, sem esperar ciclo de verificação.
- **Contador de fase vivo**, atualizado a cada segundo.
- **Painel de licenças** com identificação da máquina por licença e edição das
  ferramentas liberadas.

### Corrigido
- Janela **+ CARREGAR CHAVES** abria com barra de título clara.
- Checkbox **com histórico** do extrator ficava truncado na linha do seletor.
- Chaves adicionadas não apareciam imediatamente na lista de endereços monitorados.

### Mudado
- Versão removida do título das janelas; a informação passou para a aba SOBRE.

## [2.0.0] — 2026-11-29

### Mudado
- **Um executável, três modos**: BTC WATCH (padrão), BTC EXTRACT e BTC CRACK,
  pelos botões da tela principal ou pelos parâmetros `--extract` e `--crack`.
- Validação de licença no início, nas ações e por verificação periódica;
  revogação encerra o aplicativo aberto.
