# Aula 14: Projeto: um Codespace pronto para uma aula

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Montar um Codespace em que o aluno abre, resolve um exercício e confere a resposta.

## Quando usar
Em aulas e treinamentos, para ninguém precisar instalar nada.

## Passo a passo
O resultado está no ramo [projeto-aula-14](https://github.com/MarcosProchnow/curso-git-pratica/tree/projeto-aula-14), com o exercício sem resolver.

### 1. Descrever o ambiente
Em um repositório seu já clonado, com a pasta `.devcontainer` criada:
```
git switch -c projeto-aula-14
cat > .devcontainer/devcontainer.json <<'FIM'
{
  "name": "Aula de Python",
  "image": "mcr.microsoft.com/devcontainers/python:3",
  "features": {"ghcr.io/devcontainers/features/sshd:1": {}},
  "forwardPorts": [8000],
  "portsAttributes": {"8000": {"label": "Site da aula"}}
}
FIM
```

![devcontainer](img/01-devcontainer.png)

### 2. Criar o exercício e a conferência
```
printf 'def soma(a, b):\n    return a - b\n' > soma.py
printf 'from soma import soma\nprint("Acertou!" if soma(2, 3) == 5 else "Ainda não: confira a conta.")\n' > verificar.py
printf '# Exercício\n\n1. Corrija soma.py\n2. Rode: python3 verificar.py\n' > README.md
git add .
git commit -qm "Prepara o exercício"
git push -qu origin projeto-aula-14
```

### 3. Fazer o papel do aluno
```
gh codespace create -R SEU_USUARIO/SEU_REPOSITORIO -b projeto-aula-14 -m basicLinux32gb --idle-timeout 10m --retention-period 24h --default-permissions
CS=$(gh codespace list -R SEU_USUARIO/SEU_REPOSITORIO --json name -q '.[0].name')
gh codespace ssh -c $CS -- 'cd /workspaces/SEU_REPOSITORIO; python3 verificar.py'
```

![falhou](img/02-falhou.png)

### 4. Corrigir e conferir
```
gh codespace ssh -c $CS -- 'cd /workspaces/SEU_REPOSITORIO; sed -i "s/a - b/a + b/" soma.py; python3 verificar.py'
```

![acertou](img/03-acertou.png)

### 5. Apagar
```
gh codespace delete -c $CS --force
```

### Pelo navegador (parte 2)
- No ramo do projeto, crie o Codespace pelo botão **Code**.
- Abra `soma.py`, rode `python3 verificar.py`, troque o menos por mais, salve e rode de novo.
- Apague pelo menu do Codespace no botão **Code**.

## Resultado esperado
A conferência passa de "Ainda não" para "Acertou!".

## Cuidados
- Peça aos alunos que apaguem o Codespace ao terminar.
- Não coloque senhas no ramo do exercício.

## O que não foi testado
- Windows e Linux (computador local): não testados.
- Na parte 2, a imagem do menu de apagar é do Codespace da aula 11.

## Vídeo
- [Assistir à aula 14](https://youtu.be/zLx6lrJx1Qo) (disponível a partir de 22/01/2027, 9h)
- [Parte 2, pelo navegador](https://youtu.be/YoL0ayDETw0) (disponível a partir de 22/01/2027, 16h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
