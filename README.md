# Guia de Deploy no CapRover

Este guia descreve como realizar o deploy de uma aplicação no CapRover utilizando GitHub Actions com **App Token**.

> **O painel do CapRover tem 2FA (autenticação em dois fatores).** Por isso o deploy **não usa mais a senha de administração**: login por senha falha com `{"status":1114,"description":"Enter OTP token as well"}`. Cada app deve usar o seu próprio *App Token*, que só permite fazer deploy daquele app e não passa pelo 2FA.

## Pré-requisitos

1. **Servidor CapRover** configurado e acessível.
2. **GitHub Actions** configurado para automação do deploy.
3. **Arquivo `captain-definition`** criado com o seguinte conteúdo:

```json
{
  "schemaVersion": 2,
  "dockerfilePath": "./Dockerfile"
}
```

## Passos para Deploy

### 1. Habilitar o App Token no CapRover

No painel do CapRover, abra o app, vá na aba **Deployment** e clique em **Enable App Token**. Copie o token gerado.

O token vale **só para aquele app** e **só para deploy**: ele não consegue alterar variáveis de ambiente nem a definição do app (a API de administração o rejeita com `status 1106`). Para trocar o token (rotação), desabilite e habilite de novo a opção no mesmo lugar e atualize o secret no GitHub.

### 2. Criar Secrets no GitHub

No repositório do GitHub, em um *Environment* (por exemplo `production`), adicione:
- `CAPROVER_SERVER`: URL do servidor CapRover, com `https://`.
- `CAPROVER_APP_TOKEN`: o App Token do passo anterior. É **por app**: crie direto no GitHub, não em uma pasta compartilhada entre repositórios (ela replicaria o mesmo token em todos).

O nome do app fica no próprio workflow (`APP_NAME`), não em secret.

### 3. Configurar GitHub Actions

Crie um workflow no GitHub Actions (`.github/workflows/deploy.yml`):

```yaml
name: CapRover App Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  APP_NAME: app-exemplo
  BRANCH_NAME: main

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "22.x"

      - name: Install CapRover CLI
        run: npm install -g caprover@2.3.1

      - name: Deploy to CapRover
        env:
          CAPROVER_SERVER: ${{ secrets.CAPROVER_SERVER }}
          CAPROVER_APP_TOKEN: ${{ secrets.CAPROVER_APP_TOKEN }}
        run: |
          caprover deploy -h "$CAPROVER_SERVER" --appToken "$CAPROVER_APP_TOKEN" -b "$BRANCH_NAME" -a "$APP_NAME"
```

### 4. Variáveis de ambiente

As variáveis de ambiente do app são **gerenciadas no painel do CapRover** (aba **App Configs**). O workflow não as atualiza: a API que altera variáveis exige login de administração (senha + código do 2FA) e o App Token não tem essa permissão. Ao criar uma variável nova, cadastre-a no painel **antes** do deploy.

> Não use o antigo script `update-vars.sh` / `update-envs-prod.sh`: ele faz login por senha (falha com 2FA) e, além disso, envia `appDeployTokenConfig.enabled=false`, o que **desabilitaria o App Token** do app.

### 5. Executar o Deploy

Após configurar o workflow, basta realizar um push para a branch `main` ou acionar o deploy manualmente pelo GitHub Actions.

**Atenção:** com App Token a CLI não acompanha o build. O job do GitHub termina quando o CapRover **aceita** o envio, antes de o build acabar, e um erro de build não derruba o job. Confira o resultado no painel (aba **Deployment**, logs de build e versão ativa) ou no endpoint de saúde da aplicação.

## Problemas comuns

- `{"status":1114,"description":"Enter OTP token as well"}`: o workflow está usando senha. Troque para App Token.
- `{"status":1106,"description":"Auth token corrupted"}` ao tentar alterar o app: esperado, o App Token só faz deploy.
- Deploy "verde" mas a aplicação não atualizou: veja os logs de build no painel do CapRover.
