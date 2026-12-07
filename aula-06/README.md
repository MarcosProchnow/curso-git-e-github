# Aula 06: Boas mensagens de commit e aliases

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Escrever mensagens que explicam a mudança e criar atalhos para comandos frequentes.

## Quando usar
Em todo commit, e quando você se cansa de digitar o mesmo comando.

## Passo a passo
O ponto de partida é um repositório com três commits chamados "teste", "ajustes" e "agora vai".

Uma boa mensagem tem um resumo curto (perto de 50 letras), trata de um assunto só e, quando preciso, explica o motivo no corpo.

### 1. Corrigir a última mensagem
```
git commit --amend -m "Adiciona o acucar na receita"
git log --oneline
```
Use só em commits que ainda estão no seu computador.

![amend](img/01-amend.png)

### 2. Resumo e corpo
```
echo "Forno: 45 minutos" >> bolo.txt
git commit -am "Aumenta o tempo de forno" -m "Com 30 minutos ficava cru."
git log -1
```
O primeiro `-m` é o resumo, o segundo é o corpo.

![corpo](img/02-corpo.png)

### 3. Prefixos
Muitas equipes usam `feat:` (novidade), `fix:` (correção) e `docs:` (documentação). A convenção se chama Conventional Commits. O Git não obriga.

### 4. Primeiro atalho
```
git config --global alias.st "status -s"
echo "rascunho" > notas.txt
git st
```

![alias-st](img/03-alias-st.png)

### 5. Histórico resumido
```
git config --global alias.lg "log --oneline --graph --all"
git lg
```

![alias-lg](img/04-alias-lg.png)

### 6. Listar e remover
```
git config --global alias.ultimo "log -1 --stat"
git ultimo
git config --global --get-regexp alias
git config --global --unset alias.ultimo
git config --global --get-regexp alias
```

![lista-aliases](img/05-lista-aliases.png)

## Resultado esperado
`git st` e `git lg` funcionam, e o atalho removido sai da lista.

## Cuidados
- O `amend` cria um commit novo no lugar do antigo. Evite em commits já compartilhados.
- `--global` altera a configuração de todos os seus repositórios.

## O que não foi testado
- Conventional Commits foi só apresentada, sem ferramenta de validação.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 06](https://youtu.be/i17lW9RgxjU) (disponível a partir de 25/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
