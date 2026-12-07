# Aula 10: Issues, Projects e templates

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Registrar tarefas em issues, criar modelos e fechar uma issue pelo commit.

## Quando usar
Quando há problemas, ideias ou tarefas para acompanhar no projeto.

## Passo a passo
É preciso ter o `gh` autenticado e um repositório seu clonado.

### 1. Criar issues
```
gh issue create --title "Falta o tempo de forno" --body "Quantos minutos?"
gh issue create --title "Testar sem lactose" --body "Trocar o leite."
```
No site, use **New issue**.

![criar](img/01-criar.png)

### 2. Listar
```
gh issue list
```

![lista](img/02-lista.png)

### 3. Modelo de issue
```
mkdir -p .github/ISSUE_TEMPLATE
cat > .github/ISSUE_TEMPLATE/problema.md <<'FIM'
---
name: Problema na receita
about: Avise o que deu errado
---
**O que aconteceu?**
FIM
```

![modelo](img/03-modelo.png)

### 4. Modelo de pull request
```
echo "O que mudou e por quê?" > .github/pull_request_template.md
git add .github
git commit -m "Adiciona os modelos"
git push
```

### 5. Fechar pelo commit
```
echo "Forno: 40 minutos" >> bolo.txt
git commit -am "Adiciona o forno. Closes #2"
git push
gh issue view 2 --json state,title
```
Use o número da sua issue. O fechamento vale para commits na branch principal.

![closes](img/04-closes.png)

### 6. GitHub Projects
Na aba **Projects**, crie um projeto, adicione as issues e escolha tabela, quadro ou roadmap.

## Resultado esperado
A issue citada com `Closes` fica com a situação `CLOSED`.

## Cuidados
- Não escreva dados pessoais em issues de repositório público.

## O que não foi testado
- GitHub Projects foi só apresentado, não executado.
- O formulário dos modelos no site não foi mostrado.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 10](https://youtu.be/3Qov4VgVERY) (disponível a partir de 08/01/2027)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
