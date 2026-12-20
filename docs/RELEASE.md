# Processo de release

## Versionamento

`VERSION` na raiz e a fonte unica. O `CHANGELOG.md` registra a mudanca e a
tag do git marca o ponto.

| Bump | Quando |
|---|---|
| **patch** | correcao que nao muda configuracao nem formato de saida |
| **minor** | funcionalidade nova, config atual continua valendo |
| **major** | muda formato de `config.json`, de saida ou de comportamento |

## Passo a passo

```bash
# 1. testes e portoes
cd ../secp-engine && bash scripts/quality.sh && cd ..

# 2. rebuild + assinatura
bash build-exe.sh
powershell -File sign/sign-exe.ps1

# 3. subir versao
echo "1.0.1" > VERSION          # ou editar o CHANGELOG a mao

# 4. registrar no CHANGELOG
#    (secao nova no topo, com data e o que mudou)

# 5. commit e tag
git add -A
git commit -m "release: v1.0.1"
git tag -a v1.0.1 -m "btc-tools v1.0.1 - <resumo>"

# 6. backup
bash scripts/backup.sh
```

## Checklist

- [ ] os dois `.exe` foram reconstruidos
- [ ] `Get-AuthenticodeSignature` devolve `Valid` nos dois
- [ ] as duas janelas abrem e mostram o motor em uso no log
- [ ] `VERSION` e a secao do `CHANGELOG` batem
- [ ] tag anotada criada
- [ ] `scripts/backup.sh` rodou e o bundle passou na verificacao
- [ ] nenhum arquivo de chave entrou no commit (`git status` limpo)
