# Changelog - btc-tools

Ferramentas locais de monitoramento e extracao de chaves Bitcoin.

- **MAJOR** - quebra de compatibilidade de configuracao ou de formato de saida
- **MINOR** - funcionalidade nova
- **PATCH** - correcao


## [3.5.12] — 2026-12-19

### Alterado
- Status do extrator segue o idioma da interface (18 mensagens passaram pela
  camada de traducao, fonte em ingles e traducao pt-BR).

### Corrigido
- Consulta a servidor que nao completa aparece como consulta com erro, em vez
  de ser contada como historico vazio, no Watch, Extractor, Crack e Puzzle.
  Quando todas falham, o status diz que o resultado nao significa vazio.

## [3.5.11] — 2026-12-19

### Corrigido
- Importacao de chaves deduplica pela chave privada, nao pelo WIF: a mesma
  chave em comprimida e nao comprimida nao conta duas vezes.
- Chave sem historico comprovado e recusada pelo filtro, em vez de entrar em
  silencio.
- Arquivo de chaves monitoradas gravado sem repeticao dentro do lote.
- Card de chaves monitoradas atualiza no hot load.

## [3.5.10] — 2026-12-18

### Alterado
- Janela de atualizacao: botao DOWNLOAD compacto com barra de progresso na cor
  do tema.

### Corrigido
- Download reinicia arquivo parcial maior que o esperado e so anexa em HTTP 206.

## [3.5.1] — 2026-12-13

### Corrigido
- **"Baixar agora" abria a pagina do release em vez de baixar.** O aviso de versao era
  montado a partir de um resumo de dois campos (versao + pagina) e perdia os campos do
  manifesto, entao o downloader interno nao tinha o que baixar e caia no navegador. Agora
  o aviso carrega o manifesto inteiro: URL do asset, tamanho e SHA-256.

## [3.5.0] — 2026-12-13

### Adicionado — atualizacao dentro do app
- **O aviso de nova versao baixa a versao nova sozinho.** `Baixar agora` baixa o asset da
  release com barra de progresso; ao terminar o botao vira `Reiniciar e atualizar`, que
  troca o executavel no lugar e reabre o app.
- **Atualizacao obrigatoria**: versao abaixo da minima exigida, ou prazo vencido, abre
  janela bloqueante sem botao de fechar — download e reinicio acontecem ali.
- **Verificacao antes de executar**: o manifesto e' assinado (Ed25519, chave publica
  dentro do app), o hash do arquivo e' conferido contra ele e o certificado de assinatura
  precisa bater com o publisher fixado. Qualquer divergencia aborta e apaga o download.
- **Rollback**: o executavel anterior fica como `.old-<versao>` e volta se o novo nao
  confirmar a inicializacao em 25 s.
- O download vai por WinHTTP para uma pasta estavel, entao o arquivo nao carrega a marca
  de "baixado da internet" que aciona o SmartScreen.

### Alterado
- Certificado de assinatura reemitido como `CN=BTCTool` (antes era nome pessoal); o app
  aceita o publisher novo e o anterior durante a transicao.
- O comportamento antigo — abrir o navegador no `Baixar` — nao existe mais.

## [3.4.0] — 2026-12-12

### Adicionado — BTC-Test, bancada de testes dentro da suíte
- **Nova ferramenta `BTC-Test`** (janela `BTC-Tools - Test`, modo `--test`, entrada própria
  na bandeja), aberta pelo botão **TEST** na faixa de tools do Watch.
- **Converter** — uma entrada, todos os formatos: hex, WIF (nas duas formas), endereços
  (P2PKH / P2WPKH / P2SH-P2WPKH / P2TR), pubkeys, hash160, `scriptPubKey`, scripthash,
  caminhos xprv/xpub e seed BIP-39. Funciona offline.
- **Lookup** — endereço ou WIF: transações, saldo, primeira e última movimentação, dias,
  status. A WIF aparece nas **duas formas**, com a declarada marcada `(declared)`.
- **Batch** — cola lista ou carrega arquivo, consulta em paralelo, status por linha,
  export CSV com chave privada opcional (desligada por padrão).
- **Transaction** — decodifica txid: confirmações, data, taxa, vsize e cada entrada/saída
  com endereço e valor.
- **Tools** — sat/BTC, double SHA-256, script para asm, endereço para scripthash.
- Somente leitura por desenho: não mexe nos arquivos do monitor e não grava chave em disco.

### Documentação
- `docs/TEST.en.md` e `docs/TEST.pt-BR.md`: referência completa de cada aba, coluna e regra.
- `README.md` / `README.pt-BR.md`: seis ferramentas listadas, versão atualizada.

### Testes
- `_testes_test.py` roda no checklist do build: detecção de tipo, vetores de `priv = 1`,
  ida e volta de WIF, script/scripthash, conversões e (opcional) consulta na rede.
- Janela, ícone, entrada na bandeja e paleta verificados pelo checklist de entrega.

## [3.3.32] — 2026-12-12

### Corrigido — a chave é julgada pela forma de endereço que ela declara
- **O veredito passou a usar só os endereços da forma que a WIF declara.** Chave gravada como `5…`
  (não comprimida) derivava um endereço segwit da chave comprimida e a movimentação recente dele
  era contada como a da chave — o log mostrava data que nenhuma carteira mostra (`ACEITA 2026-12-06`
  para chave cujo próprio endereço parou em 2022). Mesma regra no Watch, no Extractor e no Crack.
- **O rótulo do log mostra a forma real da chave** (antes saía sempre com a WIF comprimida, que
  não existe no arquivo quando a chave é não comprimida).
- O Crack não descarta mais um acerto cujo movimento está na forma declarada pelo pubkey.

### Corrigido — interface
- A janela de arquivos do Extractor acompanha o log até o fim.
- A janela de ativação usa o ícone de 256 px (era uma imagem de 64 px ampliada).

### Testes
- Checklist de chaves reais (`_testes_chaves.py`): 10+ chaves com histórico conhecido, nas duas
  formas, recentes/antigas/sem histórico, conferidas offline e na rede; entrou no checklist do build.
- Novas checagens: veredito pela forma declarada nas três tools, forma do rótulo, ícone das janelas,
  rolagem automática do log.

## [3.3.31] — 2026-12-10

### Corrigido — chave gravada em duas formas é julgada por todos os endereços
- **As formas comprimida e não comprimida da mesma chave agora são as duas derivadas.** São
  endereços diferentes: a ferramenta guardava só a comprimida, então a chave podia sair `ACEITA`
  num endereço e `RECUSADA (sem historico)` no outro. O dedupe passou a ser por script hash.
- **Hot load completa o que falta**: chave já monitorada com endereços ausentes não é mais pulada.
- **A memo de recusadas é limpa sempre que a chave é reenviada** (extractor, entrega direta ou
  importação de arquivo), então uma recusa errada não persegue a chave para sempre.

### Alterado — contagem honesta na importação
- `gravadas na tool principal: N nova(s), M ja gravada(s)` e
  `gravadas no monitor: N nova(s), M ja gravada(s) - total T chave(s)`; as duplicatas são
  removidas por chave privada antes da entrega, então o log não conta mais linhas como chaves.
- A origem da data aparece como `via Blockchain`.

### i18n
- Textos en-US que faltavam no extractor e no watch (chaves válidas, endereços, movimentações,
  teste de admissão, histórico recente) agora traduzem.

## [3.3.30] — 2026-12-10

### Alterado — um fluxo único de filtro, sem veredito de "consulta falhou"
- **Toda chave segue o mesmo caminho: consulta da transação → consulta dos servidores (falhou,
  vai para o próximo) → filtro de 365 dias.** A chave só é aprovada ou recusada quando a última
  transação é conhecida; até lá fica **PENDENTE** e continua sendo consultada (rodadas de 60 s) —
  nunca conta como aprovada nem recusada.
- **Não existem mais** os rótulos "falha na consulta" e "recusa não confirmada": a data decide
  (`ACEITA (último movimento em 2026-10-21 (49d))` / `RECUSADA (… 2019-12-07 (2559d) (>365d))`).
- **Linha por chave também na carga**: o portão de admissão confirmava nos cinco servidores e não
  imprimia a chave — agora cada chave tem a sua linha ACEITA/RECUSADA/PENDENTE.
- **Card ao vivo**: VERIFICADAS / ACEITAS / RECUSADAS / PENDENTES a cada veredito, e a chave
  recusada sai da lista na hora.
- **Volume grande**: o teto do lote cresce com o número de endereços, com seis rodadas de
  retentativa e uma passagem persistente girando pelos servidores até achar a transação.
- **Arranque mais rápido**: subscribe com até 12 conexões (uma por núcleo lógico, com teto) e
  intervalo de 250 ms.
- **Extractor → watch direto**: as chaves novas vão para o app aberto por mensagem de janela, em
  vez de ficarem em arquivo; o próprio app grava a fila e a lista aprovada.
- **Tray**: o item solto `EXIBIR` volta a abrir a tool principal.

## [3.3.29] — 2026-12-09

### Corrigido
- **A verificação não parece mais travada**: o lote tem teto de tempo, então um servidor mudo
  não segura a checagem inteira. As chaves são decididas em paralelo e cada linha sai no
  momento em que a chave é decidida (primeiras em ~3 s, em vez de tudo no fim).
- **Arquivo inteiro caiu de minutos para menos de 30 s.** A confirmação nos servidores usa
  timeout curto e as consultas à fonte independente ficam em cache.
- **Tray**: o item solto `EXIBIR` voltou a funcionar e abre a tool principal (Watch).

## [3.3.28] — 2026-12-09

### Corrigido
- **A fonte independente não bloqueia mais a recusa sozinha**: a chave só é mantida quando
  essa fonte vê movimento **dentro da janela** (ou quando ela não consegue dar a data). Uma
  transação antiga não impede mais a chave de ser recusada como fora do período.
- Chave fora da janela agora é recusada com a data no log, por exemplo
  `RECUSADA (último movimento em 2023-03-07 (1372d) (>365d))`, depois da confirmação nos
  cinco servidores.

## [3.3.27] — 2026-12-09

### Corrigido
- **Toda linha de verificação traz a data**: `prefixo…sufixo da chave - endereço -> ACEITA
  (último movimento em 2026-11-09 (29d))`. Quando o Electrum não devolve o header do bloco,
  a data vem da própria transação e, em último caso, de uma API de exploração independente.
- **Nenhuma chave é recusada sem prova**: a recusa exige cinco servidores Electrum diferentes
  dizendo que não há movimento, mais uma segunda opinião de fonte independente. Basta um
  servidor dizer que há movimento para a chave ficar.
- **A verificação começa junto com o carregamento das chaves**, em vez de esperar o ciclo de
  descoberta de servidores (que podia levar minutos e dava a impressão de nada acontecendo).
- **Contagem de chaves correta**: o aviso de fechamento contava endereços, não chaves (20
  chaves apareciam como 79).
- A confirmação nos cinco servidores roda em paralelo: chave duvidosa leva segundos, não
  meio minuto.

## [3.3.26] — 2026-12-09

### Corrigido
- **O ícone da bandeja aparece assim que o app inicia**, em todas as ferramentas, e não
  apenas ao minimizar.
- **O ícone é criado dentro do processo da ferramenta.** Antes ele era hospedado por um
  processo auxiliar que travava a pasta temporária de extração, o que gerava
  `Failed to remove temporary directory` ao sair e podia deixar um dono de ícone órfão.
  Só uma ferramenta fica com o ícone por vez, e outra aberta reassume sozinha se a dona
  fechar.
- **O menu do botão direito no ícone voltou a funcionar** (uma troca de versão do ícone de
  notificação mudava a mensagem de callback e suprimia o popup).
- O ícone da bandeja sempre entra na área de notificação visível.

## [3.3.21] — 2026-12-08

### Corrigido
- **Ícone escondido pelo Windows 11.** O shell adicionava o ícone, mas o Windows guarda
  todo ícone novo no menu de setinha até ele ser promovido. Cada build em outra pasta conta
  como aplicativo novo, então o ícone nunca aparecia. Agora a ferramenta marca a própria
  entrada como visível antes de adicionar o ícone, e ele sempre entra na área de
  notificação visível.

## [3.3.20] — 2026-12-08

### Corrigido
- **O ícone da bandeja ficava invisível**: o handle entregue ao shell era vazio porque o
  `icon.ico` nunca ia dentro do executável e o fallback não devolvia ícone. Agora o ícone
  é carregado da pasta do exe, do bundle ou do fonte, o fallback usa o recurso real do
  Windows e o `icon.ico` passou a ser embutido no build.

## [3.3.19] — 2026-12-08

### Corrigido
- **Um único ícone na bandeja para a suíte inteira.** Minimizar uma segunda ferramenta não
  deixa mais dois ícones, e o tooltip é sempre `BTC-Tools` (o watch criava ícone próprio
  com o texto `BTC WATCH`).
- **O Fechar do menu da bandeja fecha a ferramenta de verdade, sem o diálogo
  minimizar/fechar**, como pedido: o menu manda um comando direto para a ferramenta em vez
  de um fechamento de janela comum.
- **Scrapper**: o X da janela volta a mostrar o diálogo minimizar/fechar, o `✕` extra ao
  lado do checkbox da bandeja foi removido e o ícone da janela não cai mais na pena padrão
  do Tk.
- **RECHECK lê a fonte em uso** (a lista filtrada) em vez do pool completo, que reportava
  `0 chaves validas -> 0 enderecos` com chaves na tela.
- O rótulo do extrator sobre workers passou a ser traduzido: `5 workers, no rate limit`.

## [3.3.18] — 2026-12-08

### Alterado
- **O título das janelas leva o nome da suíte**: `BTC-Tools - Watch`,
  `BTC-Tools - Extractor`, `BTC-Tools - Crack`, `BTC-Tools - Puzzle`,
  `BTC-Tools - Scrapper`. O ícone da bandeja passa a se chamar **BTC-Tools**, sem repetir
  o nome da ferramenta.
- O menu da bandeja lista cada ferramenta aberta pelo título completo da janela e volta a
  reconhecer as janelas quando elas são restauradas.

### Corrigido
- **A janela "ver senha" é medida pelo conteúdo** (460x127) e centralizada; os botões
  COPIAR e FECHAR não ficam mais fora da janela.
- Removida a linha "minimizado na bandeja (duplo-clique no ícone restaura)" do log.

## [3.3.15] — 2026-12-08

### Corrigido
- **Os rótulos do menu do tray seguem o idioma e o padrão**: `Show`, `Minimize`, `Close`,
  `Exit tray` — só a primeira letra maiúscula, sem tudo em caixa alta ou tudo minúsculo.
- **O checkbox "minimizar no tray" fica ao lado do "sempre no topo" em todas as tools.**
  Na janela do puzzle ele era empacotado no lado oposto da barra e aparecia a centenas de
  pixels de distância; agora segue o mesmo lado do controle de sempre no topo.
- As mensagens novas do filtro ("consultas respondidas", "chaves mantidas em
  monitoramento") passam a ser traduzidas em inglês, sem misturar os dois idiomas no log.

## [3.3.12] — 2026-12-08

### Corrigido
- **Chave com histórico sempre tem data.** Quando nenhum servidor entregou o header do
  bloco, a data vem da própria transação (`transaction.get` devolve o blocktime), então
  chave com movimento não fica mais sem data comprovada.
- **"Sem data comprovada" não é recusa.** Chave que tem histórico mas cuja data não pôde
  ser lida continua monitorada e volta na rodada seguinte, em vez de ir para a lista de
  recusadas.
- O header do bloco passa a ser pedido a todos os servidores da lista, um a um, igual à
  consulta de histórico.

## [3.3.11] — 2026-12-08

### Alterado
- **Consulta que falha não é resposta.** Todo endereço que a primeira passada não leu é
  perguntado de novo, servidor por servidor, na lista inteira, até um deles responder.
  Só então a consulta é dada como falha — e mesmo assim isso não é veredito sobre a
  chave.

### Corrigido
- **Chaves estavam saindo do arquivo filtrado quando a consulta dava timeout**, mesmo já
  tendo sido verificadas em execuções anteriores. Chave que nenhum servidor respondeu
  agora continua monitorada, fica fora da lista de recusadas e é reavaliada na rodada
  seguinte.
- Endereço que não recebeu resposta nenhuma dentro do lote ficava de fora do resultado e
  nunca era retentado; agora conta como falha e passa pelo mesmo retry.

## [3.3.10] — 2026-12-08

### Adicionado
- **Ícone de bandeja em todas as ferramentas**, com um menu único para a suíte: cada
  ferramenta aberta ganha **Exibir / Minimizar / Fechar**, e o menu lista apenas as que
  estão abertas. Nomes em maiúscula e itens no idioma do app.
- **Checkbox "minimizar no tray"** nas cinco janelas, ao lado do "sempre no topo", na
  mesma posição do BTC WATCH.
- **BTC SCAN passa a ser BTC PUZZLE**, com o mesmo tratamento de bandeja das demais.

### Alterado
- **As listas do extrator rolam e acompanham a saída por padrão**: tabela de resultado e
  lista de arquivos mantêm a auto-rolagem ligada; ela desliga só enquanto você rola e
  volta ao chegar no fim.
- **Chave com histórico ou saldo aparece em verde** na tabela do extrator.
- **A política de histórico conta movimentação de qualquer data**; `recent` mantém a
  janela de um ano.
- Quantidade de workers e requisições por worker são escolhidas na janela.

### Corrigido
- **O extrator congelava em `.txt` grande** depois de imprimir a contagem de linhas: a
  lista de lotes era remontada a cada lote (custo quadrático). Arquivo com 130 mil chaves
  voltou a andar na velocidade dos servidores.
- **Minimizar pelo tray fazia a ferramenta sumir do menu**, sem como voltar; janela
  escondida de processo vivo volta a ser listada.
- **Exibir não redimensiona nem move mais a janela** — posição e tamanho preservados.
- **A janela de adicionar chaves abria com barra de título clara**; agora segue o tema.
- Diálogo e itens do tray não ficam mais em português quando o app está em inglês.

## [3.2.87] — 2026-12-07

### Corrigido
- **Extrator lê muito mais chaves por segundo**: o laço processava uma chave por vez e
  todos os workers dividiam um único balde de 20 req/s, então o ajuste de workers não
  tinha efeito. Agora roda um pool de threads (uma conexão por worker), com a taxa vinda
  do limite de cada worker.
- **Uma ida e volta por chave**: as consultas de endereço de uma chave vão numa unica requisicao
  numa única requisição, em vez de três ou quatro em série, e o timestamp do bloco só é
  buscado quando a política de admissão precisa de data.

### Alterado
- A lista de servidores cai para a lista embutida em vez de um único host fixo, então
  cada worker fala com um servidor diferente.

## [3.2.86] — 2026-12-07

### Adicionado
- **Controles de paralelismo no extrator** no lugar do botão de velocidade: campo livre de
  workers, dropdown de **teto seguro** calculado pela máquina (núcleos e memória livre) e
  dropdown de **req/s por worker** de 5 em 5 (5 a 40, padrão 20).
- A janela mostra o produto na hora — `100 x 20 = 2.000 req/s` — e avisa quando o número
  passa do que a máquina ou os servidores aguentam.

### Alterado
- Cada worker fala com um **servidor Electrum diferente**, e o app corta a taxa daquele
  worker pela metade na primeira recusa, subindo devagar depois.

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

## [1.0.11] - 2026-11-27

### Corrigido (causa real do menu não abrir)

- **`AppendMenu` com `None` no separador levantava `TypeError: None is not a
  valid string in this context`.** A exceção acontecia ANTES do
  `TrackPopupMenu`, e o `except Exception: pass` escondia tudo — por isso o
  clique direito não fazia absolutamente nada. Separador agora usa `""`.
- `_menu` passou a registrar `fg` e `rc` no stderr em vez de engolir erro: foi
  assim que a causa apareceu. Com `TPM_RETURNCMD`, o id escolhido é despachado
  direto, sem depender de `WM_COMMAND`.

Verificado no app real, acionando o menu por fora: `tray.menu fg=True rc=1001`
— ou seja, o item *Restaurar* foi selecionado e o comando voltou certo.

### Lição

O `except Exception: pass` do `_menu` escondeu **três** defeitos em sequência:
janela invisível (foreground), incapacidade de foreground, e o separador com
`None`. Um erro silencioso num caminho de UI é pior que um traceback.

## [1.0.10] - 2026-11-27

### Corrigido

- **Menu do ícone na bandeja não abria.** O `_menu()` era chamado (o clique
  chegava), mas `TrackPopupMenu` abria e fechava no mesmo instante porque a
  janela de mensagens nunca virava foreground — `SetForegroundWindow` falha
  para um processo em segundo plano.

  Correções, todas verificadas:
  1. Janela criada como `WS_POPUP | WS_VISIBLE`, 1x1, fora da tela e com
     `WS_EX_TOOLWINDOW` — invisível não consegue foreground.
  2. `_foreground()` com `AttachThreadInput` na thread da janela ativa, seguido
     de `BringWindowToTop`. Medido: `SetForegroundWindow` ainda levanta
     exceção dentro do attach, mas o `BringWindowToTop` funciona e a janela
     vira foreground — por isso o retorno é conferido com
     `GetForegroundWindow`, não pelo retorno das chamadas.
  3. `TPM_RIGHTBUTTON` no `TrackPopupMenu`.

  Antes: `_foreground() -> False`. Depois: `_foreground() -> True` e
  `GetForegroundWindow() == hwnd`.

## [1.0.9] - 2026-11-27

### Corrigido

- Linhas do motor apareciam **duplicadas** no `loot/runtime.log`: o motor já
  gravava, e a interface regravava a mesma mensagem ao renderizá-la. `_log`
  ganhou `arquivo=False` para o caminho que vem de evento do motor; decisões
  próprias da interface (tray, autostart, geometria) continuam sendo gravadas.

## [1.0.8] - 2026-11-27

### Removido (por medição, não por opinião)

- **Endereços HD heurísticos desligados por padrão.** Derivar `m/44'`, `m/49'`,
  `m/84'` e `m/86'` a partir de uma chave crua não é norma de nenhuma BIP —
  não existe seed nem mnemônico atrás de uma WIF. Medido nas 20 chaves reais
  do operador:

  | | endereços | com histórico |
  |---|---|---|
  | Diretos (norma) | 79 | **38** |
  | HD heurístico | 80 | **0** |

  Metade dos endereços monitorados não tinha uma única transação. Cortar
  devolve: **159 → 79 endereços**, os mesmos 38 achados preservados, metade do
  tempo de subscribe e metade dos sockets no mesmo IP público — saturação de
  IP foi a causa do laço de reconexão já diagnosticado.

- `derive_all(priv, with_hd=False)`: a heurística continua disponível como
  opção explícita, para quem souber que a carteira de origem usou essa
  convenção.

### Alterado

- Bateria `_testes_watch.py`: **50 casos**, agora verificando que o padrão são
  4 endereços e que `with_hd=True` ainda devolve 8.

## [1.0.7] - 2026-11-27

### Adicionado

- **"iniciar com o Windows"** (checkbox no topo, grava em
  `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`). Congelado aponta para
  o próprio `.exe`; do fonte, para o interpretador com o script.
- **Menu do ícone na bandeja** com *Restaurar* e *Fechar* (botão direito).
- Bateria de testes `_testes_watch.py`: 49 casos cobrindo parsing, endereços,
  scripthash, BIP-39, xprv/xpub, tray, menu, autostart, geometria e carga de
  chaves do monitor.
- Decisões da interface agora vão para `loot/runtime.log`, não só para o widget.

### Corrigido

- **"minimizar no tray" ligado não funcionava no arranque.** O checkbox refletia
  o `config.json`, mas o ícone só era criado ao alternar a caixa — então
  `self.tray` era `None` e o X fechava o app. Agora sobe junto com a janela,
  com rede de segurança no próprio `_on_close`.
- **Ícone da bandeja era o genérico do Windows** (`IDI_APPLICATION`). Passa a
  carregar `icon.ico` da ferramenta via `LoadImage`.
- **Segunda instância do tray herdava o `WndProc` da primeira.** O nome de
  classe era fixo, então `RegisterClass` falhava e a janela nova usava o
  procedimento da instância anterior — os cliques do menu chamavam os callbacks
  do objeto errado. Nome de classe agora é único por instância.
- **Laço de log**: escrever via `engine.log()` emitia evento que voltava para
  `_log`, com o prefixo acumulando a cada volta. Passa a escrever direto no
  arquivo.

## [1.0.6] - 2026-11-27

### Adicionado

- **Chaves estendidas BIP-32 na entrada**: `xprv`, `yprv`, `zprv` e `tprv`
  (mainnet e testnet) deixam de virar "inválida" e passam a ser expandidas em
  chaves privadas prontas para o pipeline.
  - `depth == 0` (mestre): deriva os quatro caminhos padrão 44/49/84/86.
  - `depth > 0` (conta exportada): deriva `/0/i` (recebimento) e `/1/0`
    (troco), que é o que uma carteira usa a partir de uma conta.
- `xpub`/`ypub`/`zpub`/`tpub` são reconhecidos e reportados como **somente
  observação** — não têm chave privada, logo não há como enviar. O contador
  `watch_only` registra quantos apareceram.

### Verificado

- xprv mestre do vetor 1 do BIP-32: 4/4 caminhos idênticos à derivação por
  seed (`bip32_derive_from_seed`).
- xprv de conta (`m/0'`): `recv/0`, `recv/1` e `troco/0` idênticos aos caminhos
  `m/0'/0/0`, `m/0'/0/1` e `m/0'/1/0`.
- xprv com um caractere trocado é recusado com `checksum base58 invalido`.
- xprv repetido no arquivo não duplica chaves (dedupe global).

### Detalhe de implementação

O desvio para chave estendida acontece **antes** do `looks_like_key`: o
scanner já aceitava `xprv` como "formato de chave", e sem esse desvio a linha
caía no `parse_priv` (feito para 51-53 ou 64 caracteres) e morria como
inválida.

## [1.0.5] - 2026-11-27

### Adicionado

- **Suporte a mnemônico BIP-39.** Uma linha com 12/15/18/21/24 palavras deixa
  de ser "inválida" e passa a ser expandida nas chaves dos caminhos padrão
  (`m/44'/0'/0'/0/0`, `m/49'…`, `m/84'…`, `m/86'…`). Cada chave derivada entra
  no pipeline como qualquer outra, e o endereço "direto" dela **é** o endereço
  padrão do caminho.
- `bip39.py`: lista oficial de 2048 palavras embutida, validação com
  **checksum** (não só contagem de palavras) e geração de seed PBKDF2-HMAC-SHA512.
  A validação importa porque o PBKDF2 aceita qualquer frase: sem checksum,
  "doze palavras quaisquer" viraria seed e endereços inventados.
- `pipeline.expandir_pares()`: pré-filtro extraído para função própria,
  testável sem rede.

### Verificado

- 4/4 endereços oficiais das BIP-44/49/84/86 aparecem entre os derivados do
  mnemônico `abandon…about` (mesmo mnemônico usado nas especificações).
- 7/7 casos de validação: 3 vetores oficiais aceitos, checksum trocado,
  palavras fora da lista e texto curto recusados.
- Dedupe: mnemônico repetido no arquivo não duplica chaves; WIF solta ao lado
  continua sendo processada.

### Nota de projeto

WIF sozinha **não** permite derivação padrão — não há semente atrás dela. Por
isso os endereços `hd-*` de uma WIF continuam sendo heurística (convenção do
btc-sweeper). Medido em 3 chaves conhecidas: diretos 10/12 com histórico,
heurísticos **0/12**. A partir de agora, quem tem o mnemônico tem os endereços
certos.

## [1.0.4] - 2026-11-27

### Adicionado

- Derivacao HD passou a usar o BIP-32 do `secp-engine` (via
  `secp_bip32_from_path`). `derive_all` caiu de 10,15 ms para **5,19 ms**
  (1,96x), com 150/150 caminhos identicos ao Python puro.
- Ponte tolerante a DLL antiga: se a funcao nova nao existe, o modulo carrega
  e o BIP32 continua em Python, em vez de derrubar o import.

### Corrigido no secp-engine (v0.3.1)

- **Carry de 2^256 na soma mod N do BIP32.** A versao somava 1 ao limb baixo,
  o que nao tem relacao com 2^256 mod N; como a soma de duas chaves estoura
  2^256 em ~50% dos casos, metade das derivacoes de nivel 2 ou mais saia
  errada. O vetor oficial do BIP-32 passava por sorte.
- Fingerprint do pai era calculado em todo nivel (uma multiplicacao de curva
  por nivel), deixando o C mais lento que o Python. Agora so e calculado
  quando se vai serializar.

## [1.0.3] - 2026-11-27

### Seguranca

- **`dados/verificadas.json` guardava a WIF em claro como indice do cache.**
  O cache existe para pular verificacao ja feita; nao precisa do segredo para
  nada. Passou a indexar por `sha256(chave)[:32]`, e as 66 entradas existentes
  foram migradas. O arquivo nao contem mais chave privada.
- Varredura de todos os logs e caches por WIF: os unicos arquivos com chave sao
  os de entrada (`chaves_*.txt`) e os relatorios exportados por decisao do
  operador. `loot/sweeps.jsonl` ja estava limpo (12 registros, nenhum com
  campo de chave).

## [1.0.2] - 2026-11-27

### Alterado

- Janela do monitor passa a abrir no mesmo tamanho do extrator (840x740),
  para as duas serem usadas lado a lado.

### Adicionado

- Memoria de tamanho e posicao nas duas janelas:
  - monitor: `config.json` -> `window.geometry` (salva tambem os dois checks)
  - extrator: `dados/janela.json`
  Geometria `1x1` (janela minimizada) e descartada, para nao abrir 1x1 depois.

### Corrigido

- Tabela "RESULTADO POR CHAVE" saia branca com letra preta: `ttk.Treeview`
  ignora cor por widget e o tema nativo do Windows descarta as chaves. Troca
  para o tema `clam` e pinta corpo, cabecalho e selecao.
- Extrator nao importava `json` no modulo (so localmente), entao a memoria de
  geometria falharia em silencio.
- Fechar por Alt+F4 nao passava por `_close`: a geometria nao era salva.
  `WM_DELETE_WINDOW` agora aponta para o mesmo caminho.

## [1.0.1] - 2026-11-27

### Adicionado

- Painel **MOVIMENTACOES** no monitor: lista o que foi encontrado e o que foi
  enviado, com hora, endereco, valor e txid. Carrega o historico do disco.
- Quatro saldos no topo do monitor: **SALDO TOTAL** (o que ainda esta nas
  chaves), **DESCOBERTO**, **TRANSFERIDO** e **NAO TRANSFERIDO**. Reconstruidos
  do historico ao abrir, entao sobrevivem a reinicio.
- Memoria de arquivos ja escaneados (`dados/arquivos_vistos.json`): apontar o
  extrator para o mesmo diretorio nao reprocessa arquivo sem alteracao.
- Mensagens de chave invalida explicam o motivo em portugues (checksum,
  alfabeto base58, tamanho) em vez de `(ValueError)`.

### Corrigido

- Checkbox "minimizar no tray" nascia desabilitado: `pywin32` nao estava no
  ambiente de build e nao ia para o executavel.
- Extrator: linha de opcoes transbordava a janela e cortava "com historico" e
  os checkboxes; agora sao duas linhas e o menu tem largura para o texto.
- **WIF era gravada em `loot/sweeps.jsonl`** junto do registro de saldo. O log
  agora remove qualquer campo de chave antes de escrever.

## [1.0.0] - 2026-11-27

### Adicionado

- Empacotamento em executavel unico (`build-exe.sh`) para as duas ferramentas.
- Icones proprios (moeda Bitcoin no monitor, chave no extrator).
- Barra de titulo escura via DWM (`winui.py`), com cor de legenda e borda.
- Motor nativo `secp-engine` via ctypes (`secp_native.py`), com queda
  automatica para Python quando a DLL nao esta presente.
- Relato do motor em uso no log de arranque.

### Corrigido

- **Endereco P2TR estava errado**: codificava a chave interna sem aplicar o
  TapTweak, gerando endereco inutilizavel. Agora aplica
  `Q = lift_x(P) + tagged_hash("TapTweak", P)*G`, validado contra o vetor
  oficial do BIP-86.
- `monitor.py` usava `sys` sem importar: derrubava a versao congelada em .exe
  sem mensagem visivel (janela sem console).
- Caminho de dados quando congelado: `__file__` aponta para a pasta temporaria
  do PyInstaller; agora usa a pasta do executavel.
### Alterado

- Botao `ABRIR EXTRATOR (2a TOOL)` renomeado para `EXTRATOR`.
- Verificacao de recencia passou a usar one round trip: 0,38 -> 30 enderecos/s.
- Piso de taxa vem de `blockchain.relayfee` em vez de 1 sat/vB fixo.

## [0.x] - sem registro

Versoes anteriores nao tinham controle formal de versao.## [3.5.2] — 2026-12-13

### Corrigido
- **A atualizacao baixa o asset do release**, nao a pagina do release: o download salvava o HTML
  (~147 KB) e reprovava no tamanho.
- **Download retomavel por `urllib` com `Range`**: o GitHub corta a conexao no meio e a transferencia
  retoma ate o arquivo chegar inteiro.
- **Integridade do arquivo inteiro**: o SHA-256 e' calculado sobre o arquivo completo e comparado
  com o manifesto assinado; se nao bater, o download recomeca uma vez.
- **Reinicio espera o processo antigo**, limpa `_MEIPASS2`/`_PYI_*` antes de abrir e nunca sobe uma
  segunda instancia (rollback e' pulado quando o build novo ja esta rodando).
- **A versao vem do arquivo `VERSION` ao lado do exe**, entao o aviso nunca oferece trocar o app
  por ele mesmo.
- **A checagem de versao tenta de novo com dialogo aberto**, em vez de ser pulada pelo What's New.
- **Janela de atualizacao**: botoes centralizados e texto em ingles.

## [3.5.1] — 2026-12-13

### Corrigido
- **"Baixar agora" abria a pagina do release em vez de baixar.** O aviso de versao era
  montado a partir de um resumo de dois campos (versao + pagina) e perdia os campos do
  manifesto, entao o downloader interno nao tinha o que baixar e caia no navegador. Agora
  o aviso carrega o manifesto inteiro: URL do asset, tamanho e SHA-256.

## [3.5.0] — 2026-12-13

### Adicionado — atualizacao dentro do app
- **O aviso de nova versao baixa a versao nova sozinho.** `Baixar agora` baixa o asset da
  release com barra de progresso; ao terminar o botao vira `Reiniciar e atualizar`, que
  troca o executavel no lugar e reabre o app.
- **Atualizacao obrigatoria**: versao abaixo da minima exigida, ou prazo vencido, abre
  janela bloqueante sem botao de fechar — download e reinicio acontecem ali.
- **Verificacao antes de executar**: o manifesto e' assinado (Ed25519, chave publica
  dentro do app), o hash do arquivo e' conferido contra ele e o certificado de assinatura
  precisa bater com o publisher fixado. Qualquer divergencia aborta e apaga o download.
- **Rollback**: o executavel anterior fica como `.old-<versao>` e volta se o novo nao
  confirmar a inicializacao em 25 s.
- O download vai por WinHTTP para uma pasta estavel, entao o arquivo nao carrega a marca
  de "baixado da internet" que aciona o SmartScreen.

### Alterado
- Certificado de assinatura reemitido como `CN=BTCTool` (antes era nome pessoal); o app
  aceita o publisher novo e o anterior durante a transicao.
- O comportamento antigo — abrir o navegador no `Baixar` — nao existe mais.

## [3.4.0] — 2026-12-12

### Adicionado — BTC-Test, bancada de testes dentro da suíte
- **Nova ferramenta `BTC-Test`** (janela `BTC-Tools - Test`, modo `--test`, entrada própria
  na bandeja), aberta pelo botão **TEST** na faixa de tools do Watch.
- **Converter** — uma entrada, todos os formatos: hex, WIF (nas duas formas), endereços
  (P2PKH / P2WPKH / P2SH-P2WPKH / P2TR), pubkeys, hash160, `scriptPubKey`, scripthash,
  caminhos xprv/xpub e seed BIP-39. Funciona offline.
- **Lookup** — endereço ou WIF: transações, saldo, primeira e última movimentação, dias,
  status. A WIF aparece nas **duas formas**, com a declarada marcada `(declared)`.
- **Batch** — cola lista ou carrega arquivo, consulta em paralelo, status por linha,
  export CSV com chave privada opcional (desligada por padrão).
- **Transaction** — decodifica txid: confirmações, data, taxa, vsize e cada entrada/saída
  com endereço e valor.
- **Tools** — sat/BTC, double SHA-256, script para asm, endereço para scripthash.
- Somente leitura por desenho: não mexe nos arquivos do monitor e não grava chave em disco.

### Documentação
- `docs/TEST.en.md` e `docs/TEST.pt-BR.md`: referência completa de cada aba, coluna e regra.
- `README.md` / `README.pt-BR.md`: seis ferramentas listadas, versão atualizada.

### Testes
- `_testes_test.py` roda no checklist do build: detecção de tipo, vetores de `priv = 1`,
  ida e volta de WIF, script/scripthash, conversões e (opcional) consulta na rede.
- Janela, ícone, entrada na bandeja e paleta verificados pelo checklist de entrega.

## [3.3.32] — 2026-12-12

### Corrigido — a chave é julgada pela forma de endereço que ela declara
- **O veredito passou a usar só os endereços da forma que a WIF declara.** Chave gravada como `5…`
  (não comprimida) derivava um endereço segwit da chave comprimida e a movimentação recente dele
  era contada como a da chave — o log mostrava data que nenhuma carteira mostra (`ACEITA 2026-12-06`
  para chave cujo próprio endereço parou em 2022). Mesma regra no Watch, no Extractor e no Crack.
- **O rótulo do log mostra a forma real da chave** (antes saía sempre com a WIF comprimida, que
  não existe no arquivo quando a chave é não comprimida).
- O Crack não descarta mais um acerto cujo movimento está na forma declarada pelo pubkey.

### Corrigido — interface
- A janela de arquivos do Extractor acompanha o log até o fim.
- A janela de ativação usa o ícone de 256 px (era uma imagem de 64 px ampliada).

### Testes
- Checklist de chaves reais (`_testes_chaves.py`): 10+ chaves com histórico conhecido, nas duas
  formas, recentes/antigas/sem histórico, conferidas offline e na rede; entrou no checklist do build.
- Novas checagens: veredito pela forma declarada nas três tools, forma do rótulo, ícone das janelas,
  rolagem automática do log.

## [3.3.31] — 2026-12-10

### Corrigido — chave gravada em duas formas é julgada por todos os endereços
- **As formas comprimida e não comprimida da mesma chave agora são as duas derivadas.** São
  endereços diferentes: a ferramenta guardava só a comprimida, então a chave podia sair `ACEITA`
  num endereço e `RECUSADA (sem historico)` no outro. O dedupe passou a ser por script hash.
- **Hot load completa o que falta**: chave já monitorada com endereços ausentes não é mais pulada.
- **A memo de recusadas é limpa sempre que a chave é reenviada** (extractor, entrega direta ou
  importação de arquivo), então uma recusa errada não persegue a chave para sempre.

### Alterado — contagem honesta na importação
- `gravadas na tool principal: N nova(s), M ja gravada(s)` e
  `gravadas no monitor: N nova(s), M ja gravada(s) - total T chave(s)`; as duplicatas são
  removidas por chave privada antes da entrega, então o log não conta mais linhas como chaves.
- A origem da data aparece como `via Blockchain`.

### i18n
- Textos en-US que faltavam no extractor e no watch (chaves válidas, endereços, movimentações,
  teste de admissão, histórico recente) agora traduzem.

## [3.3.30] — 2026-12-10

### Alterado — um fluxo único de filtro, sem veredito de "consulta falhou"
- **Toda chave segue o mesmo caminho: consulta da transação → consulta dos servidores (falhou,
  vai para o próximo) → filtro de 365 dias.** A chave só é aprovada ou recusada quando a última
  transação é conhecida; até lá fica **PENDENTE** e continua sendo consultada (rodadas de 60 s) —
  nunca conta como aprovada nem recusada.
- **Não existem mais** os rótulos "falha na consulta" e "recusa não confirmada": a data decide
  (`ACEITA (último movimento em 2026-10-21 (49d))` / `RECUSADA (… 2019-12-07 (2559d) (>365d))`).
- **Linha por chave também na carga**: o portão de admissão confirmava nos cinco servidores e não
  imprimia a chave — agora cada chave tem a sua linha ACEITA/RECUSADA/PENDENTE.
- **Card ao vivo**: VERIFICADAS / ACEITAS / RECUSADAS / PENDENTES a cada veredito, e a chave
  recusada sai da lista na hora.
- **Volume grande**: o teto do lote cresce com o número de endereços, com seis rodadas de
  retentativa e uma passagem persistente girando pelos servidores até achar a transação.
- **Arranque mais rápido**: subscribe com até 12 conexões (uma por núcleo lógico, com teto) e
  intervalo de 250 ms.
- **Extractor → watch direto**: as chaves novas vão para o app aberto por mensagem de janela, em
  vez de ficarem em arquivo; o próprio app grava a fila e a lista aprovada.
- **Tray**: o item solto `EXIBIR` volta a abrir a tool principal.

## [3.3.29] — 2026-12-09

### Corrigido
- **A verificação não parece mais travada**: o lote tem teto de tempo, então um servidor mudo
  não segura a checagem inteira. As chaves são decididas em paralelo e cada linha sai no
  momento em que a chave é decidida (primeiras em ~3 s, em vez de tudo no fim).
- **Arquivo inteiro caiu de minutos para menos de 30 s.** A confirmação nos servidores usa
  timeout curto e as consultas à fonte independente ficam em cache.
- **Tray**: o item solto `EXIBIR` voltou a funcionar e abre a tool principal (Watch).

## [3.3.28] — 2026-12-09

### Corrigido
- **A fonte independente não bloqueia mais a recusa sozinha**: a chave só é mantida quando
  essa fonte vê movimento **dentro da janela** (ou quando ela não consegue dar a data). Uma
  transação antiga não impede mais a chave de ser recusada como fora do período.
- Chave fora da janela agora é recusada com a data no log, por exemplo
  `RECUSADA (último movimento em 2023-03-07 (1372d) (>365d))`, depois da confirmação nos
  cinco servidores.

## [3.3.27] — 2026-12-09

### Corrigido
- **Toda linha de verificação traz a data**: `prefixo…sufixo da chave - endereço -> ACEITA
  (último movimento em 2026-11-09 (29d))`. Quando o Electrum não devolve o header do bloco,
  a data vem da própria transação e, em último caso, de uma API de exploração independente.
- **Nenhuma chave é recusada sem prova**: a recusa exige cinco servidores Electrum diferentes
  dizendo que não há movimento, mais uma segunda opinião de fonte independente. Basta um
  servidor dizer que há movimento para a chave ficar.
- **A verificação começa junto com o carregamento das chaves**, em vez de esperar o ciclo de
  descoberta de servidores (que podia levar minutos e dava a impressão de nada acontecendo).
- **Contagem de chaves correta**: o aviso de fechamento contava endereços, não chaves (20
  chaves apareciam como 79).
- A confirmação nos cinco servidores roda em paralelo: chave duvidosa leva segundos, não
  meio minuto.

## [3.3.26] — 2026-12-09

### Corrigido
- **O ícone da bandeja aparece assim que o app inicia**, em todas as ferramentas, e não
  apenas ao minimizar.
- **O ícone é criado dentro do processo da ferramenta.** Antes ele era hospedado por um
  processo auxiliar que travava a pasta temporária de extração, o que gerava
  `Failed to remove temporary directory` ao sair e podia deixar um dono de ícone órfão.
  Só uma ferramenta fica com o ícone por vez, e outra aberta reassume sozinha se a dona
  fechar.
- **O menu do botão direito no ícone voltou a funcionar** (uma troca de versão do ícone de
  notificação mudava a mensagem de callback e suprimia o popup).
- O ícone da bandeja sempre entra na área de notificação visível.

## [3.3.21] — 2026-12-08

### Corrigido
- **Ícone escondido pelo Windows 11.** O shell adicionava o ícone, mas o Windows guarda
  todo ícone novo no menu de setinha até ele ser promovido. Cada build em outra pasta conta
  como aplicativo novo, então o ícone nunca aparecia. Agora a ferramenta marca a própria
  entrada como visível antes de adicionar o ícone, e ele sempre entra na área de
  notificação visível.

## [3.3.20] — 2026-12-08

### Corrigido
- **O ícone da bandeja ficava invisível**: o handle entregue ao shell era vazio porque o
  `icon.ico` nunca ia dentro do executável e o fallback não devolvia ícone. Agora o ícone
  é carregado da pasta do exe, do bundle ou do fonte, o fallback usa o recurso real do
  Windows e o `icon.ico` passou a ser embutido no build.

## [3.3.19] — 2026-12-08

### Corrigido
- **Um único ícone na bandeja para a suíte inteira.** Minimizar uma segunda ferramenta não
  deixa mais dois ícones, e o tooltip é sempre `BTC-Tools` (o watch criava ícone próprio
  com o texto `BTC WATCH`).
- **O Fechar do menu da bandeja fecha a ferramenta de verdade, sem o diálogo
  minimizar/fechar**, como pedido: o menu manda um comando direto para a ferramenta em vez
  de um fechamento de janela comum.
- **Scrapper**: o X da janela volta a mostrar o diálogo minimizar/fechar, o `✕` extra ao
  lado do checkbox da bandeja foi removido e o ícone da janela não cai mais na pena padrão
  do Tk.
- **RECHECK lê a fonte em uso** (a lista filtrada) em vez do pool completo, que reportava
  `0 chaves validas -> 0 enderecos` com chaves na tela.
- O rótulo do extrator sobre workers passou a ser traduzido: `5 workers, no rate limit`.

## [3.3.18] — 2026-12-08

### Alterado
- **O título das janelas leva o nome da suíte**: `BTC-Tools - Watch`,
  `BTC-Tools - Extractor`, `BTC-Tools - Crack`, `BTC-Tools - Puzzle`,
  `BTC-Tools - Scrapper`. O ícone da bandeja passa a se chamar **BTC-Tools**, sem repetir
  o nome da ferramenta.
- O menu da bandeja lista cada ferramenta aberta pelo título completo da janela e volta a
  reconhecer as janelas quando elas são restauradas.

### Corrigido
- **A janela "ver senha" é medida pelo conteúdo** (460x127) e centralizada; os botões
  COPIAR e FECHAR não ficam mais fora da janela.
- Removida a linha "minimizado na bandeja (duplo-clique no ícone restaura)" do log.

## [3.3.15] — 2026-12-08

### Corrigido
- **Os rótulos do menu do tray seguem o idioma e o padrão**: `Show`, `Minimize`, `Close`,
  `Exit tray` — só a primeira letra maiúscula, sem tudo em caixa alta ou tudo minúsculo.
- **O checkbox "minimizar no tray" fica ao lado do "sempre no topo" em todas as tools.**
  Na janela do puzzle ele era empacotado no lado oposto da barra e aparecia a centenas de
  pixels de distância; agora segue o mesmo lado do controle de sempre no topo.
- As mensagens novas do filtro ("consultas respondidas", "chaves mantidas em
  monitoramento") passam a ser traduzidas em inglês, sem misturar os dois idiomas no log.

## [3.3.12] — 2026-12-08

### Corrigido
- **Chave com histórico sempre tem data.** Quando nenhum servidor entregou o header do
  bloco, a data vem da própria transação (`transaction.get` devolve o blocktime), então
  chave com movimento não fica mais sem data comprovada.
- **"Sem data comprovada" não é recusa.** Chave que tem histórico mas cuja data não pôde
  ser lida continua monitorada e volta na rodada seguinte, em vez de ir para a lista de
  recusadas.
- O header do bloco passa a ser pedido a todos os servidores da lista, um a um, igual à
  consulta de histórico.

## [3.3.11] — 2026-12-08

### Alterado
- **Consulta que falha não é resposta.** Todo endereço que a primeira passada não leu é
  perguntado de novo, servidor por servidor, na lista inteira, até um deles responder.
  Só então a consulta é dada como falha — e mesmo assim isso não é veredito sobre a
  chave.

### Corrigido
- **Chaves estavam saindo do arquivo filtrado quando a consulta dava timeout**, mesmo já
  tendo sido verificadas em execuções anteriores. Chave que nenhum servidor respondeu
  agora continua monitorada, fica fora da lista de recusadas e é reavaliada na rodada
  seguinte.
- Endereço que não recebeu resposta nenhuma dentro do lote ficava de fora do resultado e
  nunca era retentado; agora conta como falha e passa pelo mesmo retry.

## [3.3.10] — 2026-12-08

### Adicionado
- **Ícone de bandeja em todas as ferramentas**, com um menu único para a suíte: cada
  ferramenta aberta ganha **Exibir / Minimizar / Fechar**, e o menu lista apenas as que
  estão abertas. Nomes em maiúscula e itens no idioma do app.
- **Checkbox "minimizar no tray"** nas cinco janelas, ao lado do "sempre no topo", na
  mesma posição do BTC WATCH.
- **BTC SCAN passa a ser BTC PUZZLE**, com o mesmo tratamento de bandeja das demais.

### Alterado
- **As listas do extrator rolam e acompanham a saída por padrão**: tabela de resultado e
  lista de arquivos mantêm a auto-rolagem ligada; ela desliga só enquanto você rola e
  volta ao chegar no fim.
- **Chave com histórico ou saldo aparece em verde** na tabela do extrator.
- **A política de histórico conta movimentação de qualquer data**; `recent` mantém a
  janela de um ano.
- Quantidade de workers e requisições por worker são escolhidas na janela.

### Corrigido
- **O extrator congelava em `.txt` grande** depois de imprimir a contagem de linhas: a
  lista de lotes era remontada a cada lote (custo quadrático). Arquivo com 130 mil chaves
  voltou a andar na velocidade dos servidores.
- **Minimizar pelo tray fazia a ferramenta sumir do menu**, sem como voltar; janela
  escondida de processo vivo volta a ser listada.
- **Exibir não redimensiona nem move mais a janela** — posição e tamanho preservados.
- **A janela de adicionar chaves abria com barra de título clara**; agora segue o tema.
- Diálogo e itens do tray não ficam mais em português quando o app está em inglês.

## [3.2.87] — 2026-12-07

### Corrigido
- **Extrator lê muito mais chaves por segundo**: o laço processava uma chave por vez e
  todos os workers dividiam um único balde de 20 req/s, então o ajuste de workers não
  tinha efeito. Agora roda um pool de threads (uma conexão por worker), com a taxa vinda
  do limite de cada worker.
- **Uma ida e volta por chave**: as consultas de endereço de uma chave vão numa unica requisicao
  numa única requisição, em vez de três ou quatro em série, e o timestamp do bloco só é
  buscado quando a política de admissão precisa de data.

### Alterado
- A lista de servidores cai para a lista embutida em vez de um único host fixo, então
  cada worker fala com um servidor diferente.

## [3.2.86] — 2026-12-07

### Adicionado
- **Controles de paralelismo no extrator** no lugar do botão de velocidade: campo livre de
  workers, dropdown de **teto seguro** calculado pela máquina (núcleos e memória livre) e
  dropdown de **req/s por worker** de 5 em 5 (5 a 40, padrão 20).
- A janela mostra o produto na hora — `100 x 20 = 2.000 req/s` — e avisa quando o número
  passa do que a máquina ou os servidores aguentam.

### Alterado
- Cada worker fala com um **servidor Electrum diferente**, e o app corta a taxa daquele
  worker pela metade na primeira recusa, subindo devagar depois.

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

## [1.0.11] - 2026-11-27

### Corrigido (causa real do menu não abrir)

- **`AppendMenu` com `None` no separador levantava `TypeError: None is not a
  valid string in this context`.** A exceção acontecia ANTES do
  `TrackPopupMenu`, e o `except Exception: pass` escondia tudo — por isso o
  clique direito não fazia absolutamente nada. Separador agora usa `""`.
- `_menu` passou a registrar `fg` e `rc` no stderr em vez de engolir erro: foi
  assim que a causa apareceu. Com `TPM_RETURNCMD`, o id escolhido é despachado
  direto, sem depender de `WM_COMMAND`.

Verificado no app real, acionando o menu por fora: `tray.menu fg=True rc=1001`
— ou seja, o item *Restaurar* foi selecionado e o comando voltou certo.

### Lição

O `except Exception: pass` do `_menu` escondeu **três** defeitos em sequência:
janela invisível (foreground), incapacidade de foreground, e o separador com
`None`. Um erro silencioso num caminho de UI é pior que um traceback.

## [1.0.10] - 2026-11-27

### Corrigido

- **Menu do ícone na bandeja não abria.** O `_menu()` era chamado (o clique
  chegava), mas `TrackPopupMenu` abria e fechava no mesmo instante porque a
  janela de mensagens nunca virava foreground — `SetForegroundWindow` falha
  para um processo em segundo plano.

  Correções, todas verificadas:
  1. Janela criada como `WS_POPUP | WS_VISIBLE`, 1x1, fora da tela e com
     `WS_EX_TOOLWINDOW` — invisível não consegue foreground.
  2. `_foreground()` com `AttachThreadInput` na thread da janela ativa, seguido
     de `BringWindowToTop`. Medido: `SetForegroundWindow` ainda levanta
     exceção dentro do attach, mas o `BringWindowToTop` funciona e a janela
     vira foreground — por isso o retorno é conferido com
     `GetForegroundWindow`, não pelo retorno das chamadas.
  3. `TPM_RIGHTBUTTON` no `TrackPopupMenu`.

  Antes: `_foreground() -> False`. Depois: `_foreground() -> True` e
  `GetForegroundWindow() == hwnd`.

## [1.0.9] - 2026-11-27

### Corrigido

- Linhas do motor apareciam **duplicadas** no `loot/runtime.log`: o motor já
  gravava, e a interface regravava a mesma mensagem ao renderizá-la. `_log`
  ganhou `arquivo=False` para o caminho que vem de evento do motor; decisões
  próprias da interface (tray, autostart, geometria) continuam sendo gravadas.

## [1.0.8] - 2026-11-27

### Removido (por medição, não por opinião)

- **Endereços HD heurísticos desligados por padrão.** Derivar `m/44'`, `m/49'`,
  `m/84'` e `m/86'` a partir de uma chave crua não é norma de nenhuma BIP —
  não existe seed nem mnemônico atrás de uma WIF. Medido nas 20 chaves reais
  do operador:

  | | endereços | com histórico |
  |---|---|---|
  | Diretos (norma) | 79 | **38** |
  | HD heurístico | 80 | **0** |

  Metade dos endereços monitorados não tinha uma única transação. Cortar
  devolve: **159 → 79 endereços**, os mesmos 38 achados preservados, metade do
  tempo de subscribe e metade dos sockets no mesmo IP público — saturação de
  IP foi a causa do laço de reconexão já diagnosticado.

- `derive_all(priv, with_hd=False)`: a heurística continua disponível como
  opção explícita, para quem souber que a carteira de origem usou essa
  convenção.

### Alterado

- Bateria `_testes_watch.py`: **50 casos**, agora verificando que o padrão são
  4 endereços e que `with_hd=True` ainda devolve 8.

## [1.0.7] - 2026-11-27

### Adicionado

- **"iniciar com o Windows"** (checkbox no topo, grava em
  `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`). Congelado aponta para
  o próprio `.exe`; do fonte, para o interpretador com o script.
- **Menu do ícone na bandeja** com *Restaurar* e *Fechar* (botão direito).
- Bateria de testes `_testes_watch.py`: 49 casos cobrindo parsing, endereços,
  scripthash, BIP-39, xprv/xpub, tray, menu, autostart, geometria e carga de
  chaves do monitor.
- Decisões da interface agora vão para `loot/runtime.log`, não só para o widget.

### Corrigido

- **"minimizar no tray" ligado não funcionava no arranque.** O checkbox refletia
  o `config.json`, mas o ícone só era criado ao alternar a caixa — então
  `self.tray` era `None` e o X fechava o app. Agora sobe junto com a janela,
  com rede de segurança no próprio `_on_close`.
- **Ícone da bandeja era o genérico do Windows** (`IDI_APPLICATION`). Passa a
  carregar `icon.ico` da ferramenta via `LoadImage`.
- **Segunda instância do tray herdava o `WndProc` da primeira.** O nome de
  classe era fixo, então `RegisterClass` falhava e a janela nova usava o
  procedimento da instância anterior — os cliques do menu chamavam os callbacks
  do objeto errado. Nome de classe agora é único por instância.
- **Laço de log**: escrever via `engine.log()` emitia evento que voltava para
  `_log`, com o prefixo acumulando a cada volta. Passa a escrever direto no
  arquivo.

## [1.0.6] - 2026-11-27

### Adicionado

- **Chaves estendidas BIP-32 na entrada**: `xprv`, `yprv`, `zprv` e `tprv`
  (mainnet e testnet) deixam de virar "inválida" e passam a ser expandidas em
  chaves privadas prontas para o pipeline.
  - `depth == 0` (mestre): deriva os quatro caminhos padrão 44/49/84/86.
  - `depth > 0` (conta exportada): deriva `/0/i` (recebimento) e `/1/0`
    (troco), que é o que uma carteira usa a partir de uma conta.
- `xpub`/`ypub`/`zpub`/`tpub` são reconhecidos e reportados como **somente
  observação** — não têm chave privada, logo não há como enviar. O contador
  `watch_only` registra quantos apareceram.

### Verificado

- xprv mestre do vetor 1 do BIP-32: 4/4 caminhos idênticos à derivação por
  seed (`bip32_derive_from_seed`).
- xprv de conta (`m/0'`): `recv/0`, `recv/1` e `troco/0` idênticos aos caminhos
  `m/0'/0/0`, `m/0'/0/1` e `m/0'/1/0`.
- xprv com um caractere trocado é recusado com `checksum base58 invalido`.
- xprv repetido no arquivo não duplica chaves (dedupe global).

### Detalhe de implementação

O desvio para chave estendida acontece **antes** do `looks_like_key`: o
scanner já aceitava `xprv` como "formato de chave", e sem esse desvio a linha
caía no `parse_priv` (feito para 51-53 ou 64 caracteres) e morria como
inválida.

## [1.0.5] - 2026-11-27

### Adicionado

- **Suporte a mnemônico BIP-39.** Uma linha com 12/15/18/21/24 palavras deixa
  de ser "inválida" e passa a ser expandida nas chaves dos caminhos padrão
  (`m/44'/0'/0'/0/0`, `m/49'…`, `m/84'…`, `m/86'…`). Cada chave derivada entra
  no pipeline como qualquer outra, e o endereço "direto" dela **é** o endereço
  padrão do caminho.
- `bip39.py`: lista oficial de 2048 palavras embutida, validação com
  **checksum** (não só contagem de palavras) e geração de seed PBKDF2-HMAC-SHA512.
  A validação importa porque o PBKDF2 aceita qualquer frase: sem checksum,
  "doze palavras quaisquer" viraria seed e endereços inventados.
- `pipeline.expandir_pares()`: pré-filtro extraído para função própria,
  testável sem rede.

### Verificado

- 4/4 endereços oficiais das BIP-44/49/84/86 aparecem entre os derivados do
  mnemônico `abandon…about` (mesmo mnemônico usado nas especificações).
- 7/7 casos de validação: 3 vetores oficiais aceitos, checksum trocado,
  palavras fora da lista e texto curto recusados.
- Dedupe: mnemônico repetido no arquivo não duplica chaves; WIF solta ao lado
  continua sendo processada.

### Nota de projeto

WIF sozinha **não** permite derivação padrão — não há semente atrás dela. Por
isso os endereços `hd-*` de uma WIF continuam sendo heurística (convenção do
btc-sweeper). Medido em 3 chaves conhecidas: diretos 10/12 com histórico,
heurísticos **0/12**. A partir de agora, quem tem o mnemônico tem os endereços
certos.

## [1.0.4] - 2026-11-27

### Adicionado

- Derivacao HD passou a usar o BIP-32 do `secp-engine` (via
  `secp_bip32_from_path`). `derive_all` caiu de 10,15 ms para **5,19 ms**
  (1,96x), com 150/150 caminhos identicos ao Python puro.
- Ponte tolerante a DLL antiga: se a funcao nova nao existe, o modulo carrega
  e o BIP32 continua em Python, em vez de derrubar o import.

### Corrigido no secp-engine (v0.3.1)

- **Carry de 2^256 na soma mod N do BIP32.** A versao somava 1 ao limb baixo,
  o que nao tem relacao com 2^256 mod N; como a soma de duas chaves estoura
  2^256 em ~50% dos casos, metade das derivacoes de nivel 2 ou mais saia
  errada. O vetor oficial do BIP-32 passava por sorte.
- Fingerprint do pai era calculado em todo nivel (uma multiplicacao de curva
  por nivel), deixando o C mais lento que o Python. Agora so e calculado
  quando se vai serializar.

## [1.0.3] - 2026-11-27

### Seguranca

- **`dados/verificadas.json` guardava a WIF em claro como indice do cache.**
  O cache existe para pular verificacao ja feita; nao precisa do segredo para
  nada. Passou a indexar por `sha256(chave)[:32]`, e as 66 entradas existentes
  foram migradas. O arquivo nao contem mais chave privada.
- Varredura de todos os logs e caches por WIF: os unicos arquivos com chave sao
  os de entrada (`chaves_*.txt`) e os relatorios exportados por decisao do
  operador. `loot/sweeps.jsonl` ja estava limpo (12 registros, nenhum com
  campo de chave).

## [1.0.2] - 2026-11-27

### Alterado

- Janela do monitor passa a abrir no mesmo tamanho do extrator (840x740),
  para as duas serem usadas lado a lado.

### Adicionado

- Memoria de tamanho e posicao nas duas janelas:
  - monitor: `config.json` -> `window.geometry` (salva tambem os dois checks)
  - extrator: `dados/janela.json`
  Geometria `1x1` (janela minimizada) e descartada, para nao abrir 1x1 depois.

### Corrigido

- Tabela "RESULTADO POR CHAVE" saia branca com letra preta: `ttk.Treeview`
  ignora cor por widget e o tema nativo do Windows descarta as chaves. Troca
  para o tema `clam` e pinta corpo, cabecalho e selecao.
- Extrator nao importava `json` no modulo (so localmente), entao a memoria de
  geometria falharia em silencio.
- Fechar por Alt+F4 nao passava por `_close`: a geometria nao era salva.
  `WM_DELETE_WINDOW` agora aponta para o mesmo caminho.

## [1.0.1] - 2026-11-27

### Adicionado

- Painel **MOVIMENTACOES** no monitor: lista o que foi encontrado e o que foi
  enviado, com hora, endereco, valor e txid. Carrega o historico do disco.
- Quatro saldos no topo do monitor: **SALDO TOTAL** (o que ainda esta nas
  chaves), **DESCOBERTO**, **TRANSFERIDO** e **NAO TRANSFERIDO**. Reconstruidos
  do historico ao abrir, entao sobrevivem a reinicio.
- Memoria de arquivos ja escaneados (`dados/arquivos_vistos.json`): apontar o
  extrator para o mesmo diretorio nao reprocessa arquivo sem alteracao.
- Mensagens de chave invalida explicam o motivo em portugues (checksum,
  alfabeto base58, tamanho) em vez de `(ValueError)`.

### Corrigido

- Checkbox "minimizar no tray" nascia desabilitado: `pywin32` nao estava no
  ambiente de build e nao ia para o executavel.
- Extrator: linha de opcoes transbordava a janela e cortava "com historico" e
  os checkboxes; agora sao duas linhas e o menu tem largura para o texto.
- **WIF era gravada em `loot/sweeps.jsonl`** junto do registro de saldo. O log
  agora remove qualquer campo de chave antes de escrever.

## [1.0.0] - 2026-11-27

### Adicionado

- Empacotamento em executavel unico (`build-exe.sh`) para as duas ferramentas.
- Icones proprios (moeda Bitcoin no monitor, chave no extrator).
- Barra de titulo escura via DWM (`winui.py`), com cor de legenda e borda.
- Motor nativo `secp-engine` via ctypes (`secp_native.py`), com queda
  automatica para Python quando a DLL nao esta presente.
- Relato do motor em uso no log de arranque.

### Corrigido

- **Endereco P2TR estava errado**: codificava a chave interna sem aplicar o
  TapTweak, gerando endereco inutilizavel. Agora aplica
  `Q = lift_x(P) + tagged_hash("TapTweak", P)*G`, validado contra o vetor
  oficial do BIP-86.
- `monitor.py` usava `sys` sem importar: derrubava a versao congelada em .exe
  sem mensagem visivel (janela sem console).
- Caminho de dados quando congelado: `__file__` aponta para a pasta temporaria
  do PyInstaller; agora usa a pasta do executavel.
### Alterado

- Botao `ABRIR EXTRATOR (2a TOOL)` renomeado para `EXTRATOR`.
- Verificacao de recencia passou a usar one round trip: 0,38 -> 30 enderecos/s.
- Piso de taxa vem de `blockchain.relayfee` em vez de 1 sat/vB fixo.

## [0.x] - sem registro

Versoes anteriores nao tinham controle formal de versao.
