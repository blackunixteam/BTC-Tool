# Seguranca e manuseio de chaves

## Regra

Os arquivos de chave contem material que da controle de fundos. Enquanto
ficam nesta maquina, e decisao do operador mante-los. **Nunca** podem ir para
um repositorio, um backup remoto, um anexo ou uma conversa.

## O que o repositorio protege

`.gitignore` exclui, entre outros:

```
chaves*.txt          *chaves*          *keys*.txt
*.wif  *.hex         %LOCALAPPDATA%\BTCTools\loot  dados/  out/  relatorios/
sign/*.pfx  *.p12    config.json
```

Consequencia: `git add -A` nao arrasta chave. Antes de qualquer push:

```bash
git status --porcelain | grep -iE "chave|key|wif" && echo "PARE" || echo "limpo"
```

Se um arquivo de chave ja tiver sido comitado, remover do indice nao basta —
o conteudo continua no historico. O caminho correto e reescrever o historico
(`git filter-repo`) **antes** de qualquer push, e considerar as chaves
comprometidas.

## O que a ferramenta protege

- Chave privada nao vai para log, relatorio ou console. O relatorio mostra
  endereco e motivo do veredito, nunca a WIF.
- Falha de rede nao vira "sem historico": o estado fica `desconhecido` e a
  chave e mantida com aviso, em vez de descartada.
- Destino do envio vem da configuracao; nao existe caminho que aceite destino
  vindo da rede.

## Pontos de atencao conscientes

| Item | Situacao |
|---|---|
| Chave em memoria | buffers nao sao zerados apos uso |
| Motor C | escalar nao e tempo constante (ok para derivacao offline, nao para assinar) |
| Certificado | autoassinado; nao remove aviso do SmartScreen em outra maquina |
| `config.json` | contem o endereco de destino; fora do git |
| Backups | o bundle do git **nao** contem chaves; copia-los exige decisao explicita |
