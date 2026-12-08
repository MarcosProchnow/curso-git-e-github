# Aula 21: Proteção de branch, rulesets e CODEOWNERS

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Impedir envio direto para a main e exigir teste aprovado.

## Quando usar
Em projetos com mais de uma pessoa.

## Passo a passo
Troque o usuário e o repositório pelos seus. O workflow de testes precisa ter um job chamado `testes`.

### 1. CODEOWNERS
```
echo '* @MarcosProchnow' > .github/CODEOWNERS
git add .github
git commit -qm "Define os donos do código"
git push -q
```

### 2. Criar a regra
```
cat > /tmp/regra.json <<'FIM'
{
  "name": "protege-main",
  "target": "branch",
  "enforcement": "active",
  "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
  "rules": [
    {"type": "pull_request", "parameters": {"required_approving_review_count": 0,
      "dismiss_stale_reviews_on_push": false, "require_code_owner_review": false,
      "require_last_push_approval": false, "required_review_thread_resolution": false}},
    {"type": "required_status_checks", "parameters": {"strict_required_status_checks_policy": false,
      "required_status_checks": [{"context": "testes"}]}}
  ]
}
FIM
gh api -X POST repos/MarcosProchnow/curso-git-pratica/rulesets --input /tmp/regra.json -q .name
```
No site: **Settings > Rules**.

![regra](img/01-regra.png)

### 3. Tentar enviar direto
```
echo 'Mudança direta' >> README.md
git commit -qam "Muda direto na main"
git push
```
![recusado](img/02-recusado.png)

### 4. Passar pelo pull request
```
git switch -qc ajuste-leia-me
git branch -f main origin/main
git push -qu origin ajuste-leia-me
gh pr create --title "Ajusta o README" --body "Passa pela regra"
gh pr checks --watch
```
```
gh pr merge --squash --delete-branch
```
![passou](img/03-passou.png)

### 5. Remover a regra (só no teste)
```
RID=$(gh api repos/MarcosProchnow/curso-git-pratica/rulesets -q '.[0].id')
gh api -X DELETE repos/MarcosProchnow/curso-git-pratica/rulesets/$RID
gh api repos/MarcosProchnow/curso-git-pratica/rulesets
```

## Resultado esperado
O push direto é recusado e o merge acontece pelo pull request.

## Cuidados
- Em um projeto real, deixe a regra ligada.

## O que não foi testado
- Aprovação obrigatória por outra pessoa e por CODEOWNERS não foi testada.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 21](https://youtu.be/V_DDf9xLMEc) (disponível a partir de 17/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
