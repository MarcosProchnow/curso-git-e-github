# Aula 13: Codespaces: portas, secrets, prebuilds e VS Code local

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Guardar senhas fora do código e testar um servidor que roda dentro do Codespace.

## Quando usar
Quando o programa precisa de uma senha ou sobe um site para testar.

## Passo a passo
Use um repositório seu no lugar de `SEU_USUARIO/SEU_REPOSITORIO`.

### 1. Cadastrar um secret
```
gh secret set MENSAGEM --app codespaces -R SEU_USUARIO/SEU_REPOSITORIO --body "valor-de-exemplo"
gh secret list --app codespaces -R SEU_USUARIO/SEU_REPOSITORIO
```
A lista mostra só o nome.

![secret](img/01-secret.png)

### 2. Criar o Codespace e ler o secret
```
gh codespace create -R SEU_USUARIO/SEU_REPOSITORIO -m basicLinux32gb --idle-timeout 10m --retention-period 24h --default-permissions
CS=$(gh codespace list -R SEU_USUARIO/SEU_REPOSITORIO --json name -q '.[0].name')
gh codespace ssh -c $CS -- 'bash -lc "echo \$MENSAGEM"'
```
Pelo SSH, o secret só apareceu com o shell de login (`bash -lc`).

![valor](img/02-valor.png)

### 3. Encaminhar uma porta
```
gh codespace ssh -c $CS -- 'cd /workspaces/SEU_REPOSITORIO; nohup python3 -m http.server 8000 >/dev/null 2>&1 &'
gh codespace ports forward 8000:8000 -c $CS >/dev/null 2>&1 &
curl -s http://localhost:8000/ARQUIVO
gh codespace ports -c $CS
```
A porta começa como `private`.

![porta](img/03-porta.png)

### 4. Limpar
```
gh codespace delete -c $CS --force
gh secret delete MENSAGEM --app codespaces -R SEU_USUARIO/SEU_REPOSITORIO
```

### Pelo navegador (parte 2)
- O endereço da porta aparece na aba **Portas** e abre no navegador.
- Botão direito na porta, em visibilidade, permite torná-la pública.
- Secrets: **Settings > Secrets and variables > Codespaces**. Depois, pare e reinicie o Codespace.
- Prebuild: **Settings > Codespaces**.

## Resultado esperado
O Codespace lê o secret e o arquivo responde em `localhost:8000`.

## Cuidados
- Deixe as portas privadas.
- Nunca exiba um segredo de verdade.
- Prebuild gasta minutos do Actions e armazenamento.

## O que não foi testado
- Prebuild não foi ativado.
- A conexão pelo VS Code local não foi demonstrada.
- No navegador, o secret foi cadastrado pelo `gh`; o formulário só foi mostrado vazio.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 13](https://youtu.be/OO7UjbOjSdg) (disponível a partir de 20/01/2027, 9h)
- [Parte 2, pelo navegador](https://youtu.be/OM94TtTR4WA) (disponível a partir de 20/01/2027, 16h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
