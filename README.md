# Guia de Deploy no CapRover

Este guia descreve como realizar o deploy de uma aplicação no CapRover utilizando GitHub Actions e scripts bash para atualização automática de variáveis de ambiente.

## Pré-requisitos

1. **Servidor CapRover** configurado e acessível.
2. **Docker e CapRover CLI** instalados localmente.
3. **GitHub Actions** configurado para automação do deploy.
4. **Arquivo `captain-definition`** criado com o seguinte conteúdo:

```json
{
  "schemaVersion": 2,
  "dockerfilePath": "./Dockerfile"
}
```

## Passos para Deploy

### 1. Criar Secrets no GitHub

No repositório do GitHub, adicione os seguintes secrets:
- `CAPROVER_PASSWORD`: Senha de administração do CapRover.
- `CAPROVER_SERVER`: URL do servidor CapRover.
- `CAPROVER_APP_NAME`: Nome da aplicação no CapRover.
- `CAPROVER_APP_PORT`: Porta da aplicação.

### 2. Configurar GitHub Actions

Crie um workflow no GitHub Actions (`.github/workflows/deploy.yml`):

```yaml
name: CapRover App Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  SECRETS: ${{ toJson(secrets) || '{}' }}
  CAPROVER_PASSWORD: ${{ secrets.CAPROVER_PASSWORD }}
  CAPROVER_SERVER: ${{ secrets.CAPROVER_SERVER }}
  CAPROVER_APP_NAME: app-exemplo
  CAPROVER_APP_PORT: 8080

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "20"

      - name: Grant execute permissions for update-vars.sh
        run: chmod +x .github/scripts/update-vars.sh

      - name: Update ENV variables
        run: .github/scripts/update-vars.sh

      - name: Install CapRover CLI
        run: npm install -g caprover@2.3.1

      - name: Deploy to CapRover
        run: |
          caprover login -u ${{ env.CAPROVER_SERVER }} -p ${{ env.CAPROVER_PASSWORD }} -n default
          caprover deploy -h ${{ env.CAPROVER_SERVER }} -p ${{ env.CAPROVER_PASSWORD }} -a ${{ env.CAPROVER_APP_NAME }}
```

### 3. Criar Script `update-vars.sh`

Crie o arquivo `.github/scripts/update-vars.sh` com o seguinte conteúdo:

```bash
#!/bin/bash

CAPROVER_PASSWORD="${CAPROVER_PASSWORD}"
SECRETS_JSON="${SECRETS}"
API_URL="${CAPROVER_SERVER}"
APP_NAME="${CAPROVER_APP_NAME}"
APP_PORT="${CAPROVER_APP_PORT}"
AUTH_TOKEN=""

caprover_login() {
    RESPONSE=$(curl -s -X POST "$API_URL/api/v2/login" \
        -H "accept: application/json" \
        -H "content-type: application/json" \
        -d "{\"password\": \"$CAPROVER_PASSWORD\"}")

    AUTH_TOKEN=$(echo "$RESPONSE" | jq -r '.data.token')

    if [[ "$AUTH_TOKEN" == "null" || -z "$AUTH_TOKEN" ]]; then
        echo "Authentication failed on CapRover."
        exit 1
    fi
}

update_app_definitions() {
    JSON_PAYLOAD=$(jq -n \
        --arg appName "$APP_NAME" \
        --arg containerHttpPort "$APP_PORT" \
        '{
            appName: $appName,
            containerHttpPort: ($containerHttpPort | tonumber)
        }')

    RESPONSE=$(curl -s -X POST "$API_URL/api/v2/user/apps/appDefinitions/update" \
        -H "x-captain-auth: $AUTH_TOKEN" \
        -H "x-namespace: captain" \
        -H "Content-Type: application/json" \
        -d "$JSON_PAYLOAD")

    EXPECTED_RESPONSE='{"status":100,"description":"Updated App Definition Saved","data":{}}'

    if [[ "$RESPONSE" != "$EXPECTED_RESPONSE" ]]; then
        echo "❌ Error updating application settings."
        echo "➡️ Server response: $RESPONSE"
        exit 1
    fi

    echo "✅ ENVs update successful!"
}

caprover_login
update_app_definitions
```

### 4. Executar o Deploy

Após configurar o workflow e o script, basta realizar um push para a branch `main` ou acionar o deploy manualmente pelo GitHub Actions.

O CapRover irá processar o deploy automaticamente e a aplicação estará disponível no servidor configurado. 🚀
