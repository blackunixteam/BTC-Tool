# CHANGELOG

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) · Versionamento semântico.

## [2.4.3] — 2026-11-29

### Adicionado
- **Aba SOBRE** com versão, situação da licença e endereço de doação (botão copiar).
- **Pergunta ao fechar**: a janela oferece `MINIMIZAR` (o monitoramento continua na bandeja) ou `FECHAR` (o monitoramento para). O aviso em vermelho aparece apenas quando há chave carregada.
- **Recarga imediata de chaves**: ao adicionar chaves, o monitor incorpora os novos endereços na hora, sem esperar ciclo de verificação.
- **Contador de fase vivo**: o rótulo de estado reflete o número real de endereços carregados, atualizado a cada segundo.
- **Painel de licenças** com identificação da máquina por licença e edição das ferramentas liberadas.

### Corrigido
- Janela **+ CARREGAR CHAVES** abria com barra de título clara, destoando do tema escuro.
- Checkbox **com histórico** do extrator ficava truncado na linha do seletor.
- Chaves adicionadas não apareciam imediatamente na lista de endereços monitorados.

### Mudado
- Versão removida do título das janelas; a informação passou para a aba SOBRE.

## [2.0.0] — 2026-11-29

### Mudado
- **Um executável, três modos**: BTC WATCH (padrão), BTC EXTRACT e BTC CRACK, acessíveis pelos botões da tela principal ou pelos parâmetros `--extract` e `--crack`.
- Licenciamento **independente por ferramenta**: cada modo valida sua própria liberação no servidor.
- Validação de licença no início, nas ações e por verificação periódica; revogação encerra o aplicativo aberto.
