# BTC-TEST — manual

Bancada de testes que vem dentro do `BTC-Watch.exe`. Converte formatos de chave, consulta
endereços e chaves na rede, processa listas e decodifica transações. É **somente leitura**:
não mexe nos arquivos do monitor, não grava chave em disco e não assina nem transmite nada.

Abre pelo botão **TEST** na faixa de tools do Watch (mesmo executável, modo `--test`,
entrada de bandeja `BTC-Tools - Test`).

---

## 1. Converter

Uma entrada, todos os formatos que fizerem sentido.

**Entrada** (o tipo é detectado sozinho):

| entrada | detectado | o que aparece |
|---|---|---|
| 64 caracteres hex | `hex` | WIF comprimida e não comprimida, pubkeys, hash160, P2PKH, P2WPKH, P2SH-P2WPKH, P2TR |
| WIF `5…` / `K…` / `L…` | `wif` | hex, pubkeys, hash160, endereços, marca de comprimida |
| endereço (`1…`, `3…`, `bc1q…`, `bc1p…`) | `endereco` | tipo, rede, `scriptPubKey`, `scripthash`, witness program |
| minikey `S…` | `minikey` | a minikey e o aviso de que ainda falta o passo SHA256 + 0x01 |
| `xprv` / `xpub` | `xprv`/`xpub` | endereços em `m/44'/0'/0'/0/0`, `m/49'/…`, `m/84'/…`, `m/86'/…` |
| 12+ palavras | `mnemonic` | seed BIP-39 |

**Opções**: `auto` (usa a forma que a WIF declara), `compressed`, `uncompressed`. A escolha
muda qual conjunto de endereços é mostrado para uma chave privada.

`Copy value` copia a linha selecionada. A aba inteira funciona offline.

---

## 2. Lookup

Digite um endereço ou uma WIF e pressione `Check`.

| coluna | significado |
|---|---|
| form | `address`, ou `compressed` / `uncompressed` quando a entrada é uma WIF |
| address | o endereço |
| txs | número de transações vistas naquele endereço |
| balance (sats) | saldo confirmado em satoshis |
| last move | data da transação mais recente |
| days | dias desde essa data |
| status | `ACEITA` (≤ 365 dias), `RECUSADA_ANTIGA` (> 365 dias), `SEM_HISTORICO` |

Para WIF a ferramenta mostra **as duas formas** da mesma chave e marca com `(declared)`
aquela que a WIF declara. É essa forma que decide o veredito em toda a suíte — chave
gravada como `5…` nunca recebe crédito de movimento que só existe no endereço segwit da
chave comprimida.

A origem do dado aparece no topo: `via Electrum (host:port)`. Se nenhum servidor
responder, a linha diz `no answer` e o status nunca é reportado como saldo zero.

---

## 3. Batch

Cole uma lista (um item por linha) ou use `Load file` (`.txt` / `.csv`, `#` inicia
comentário). `Run batch` consulta tudo em paralelo.

| coluna | significado |
|---|---|
| item | a entrada como foi dada (chaves aparecem truncadas) |
| type | `wif`, `address` ou o tipo detectado |
| txs / balance | somados nos endereços daquele item |
| last move / days / status | mesma regra do Lookup |

`Export CSV` grava `item,type,txs,balance_sats,last_move,days,status`.
Chave privada **só** entra no arquivo se a caixa `Include private keys in export` estiver
marcada.

---

## 4. Transaction

Cole um `txid` e pressione `Fetch`.

Cabeçalho: confirmações, data do bloco, taxa em BTC, tamanho virtual.
Tabela: cada entrada (`in #n`) e saída (`out #n`) com endereço e valor em satoshis.

---

## 5. Tools

| botão | resultado |
|---|---|
| `SAT -> BTC` | satoshis para BTC com 8 casas |
| `BTC -> SAT` | BTC para satoshis |
| `Double SHA256` | SHA-256 duplo do hex informado |
| `Script -> asm` | decodifica um `scriptPubKey` em opcodes |
| `Address -> scripthash` | scripthash Electrum de um endereço |

---

## Segurança e limites

- chave privada nunca vai para log, relatório ou stdout — exportar chave é ação explícita
  dentro do Batch;
- a ferramenta não altera `chaves_filtradas.txt`, `chaves_movimentadas.txt` nem a memo de
  recusadas;
- somente mainnet; sem assinatura, sem transmissão, sem gerar endereço para terceiros;
- a licença é a mesma da suíte (fail-closed: sem servidor, a ferramenta não abre);
- ausência de resposta de servidor é *não verificado*, nunca saldo zero.

## O que é testado em todo build

`_testes_test.py` roda dentro do checklist do build:

- detecção de tipo para hex, WIF (nas duas formas), endereço e entrada vazia;
- vetores conhecidos de `priv = 1`: WIF comprimida/não comprimida, hash160, P2PKH, P2WPKH;
- ida e volta WIF → hex → WIF e a marca de comprimida;
- `scriptPubKey` e `scripthash` de um endereço conhecido;
- conversões sat/BTC, double SHA-256, desmontagem de script;
- `--online`: um endereço e uma chave conhecidos consultados na rede, as duas formas
  cobertas, veredito calculado pela forma declarada.

Janela, ícone, entrada na bandeja e paleta são verificados pelo checklist de entrega
(`verificar_janelas.py`, `verificar_entrega.py`).
