# Visão Geral

A Enterprise Site Monitoring API fornece uma plataforma robusta para registrar URLs, monitorar disponibilidade e expor métricas operacionais por meio de endpoints REST. O foco é permitir que equipes de produto integrem verificações de uptime ao seu ecossistema com segurança e escalabilidade, mantendo autenticação por API key e fluxos alinhados a padrões enterprise.

## Objetivo do Projeto

1. **Disponibilizar um ponto central de monitoração** para serviços HTTP críticos.
2. **Orquestrar cadastros e consultas** dentro de um domínio específico de monitoramento, com validação rígida.
3. **Permitir automação de provisionamento** via CLI ou implementação direta da API.
4. **Fornecer base extensível** para camadas futuras de notificação, relatórios e dashboards.

## Stack Tecnológica

- **Python 3.13+**
- **FastAPI** para exposição REST e documentação automática.
- **SQLAlchemy 2.x** com SQLite como persistência padrão (substituível via variável de ambiente `DATABASE_URL`).
- **Pydantic 2.x** para validação de dados de entrada/saída.
- **HTTPX** como cliente interno para verificações de saúde de sites.
- **Uvicorn** como servidor ASGI.
- **Pytest** para testes automatizados.

## Preparação do Ambiente

1. **Criar ambiente virtual**:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. **Instalar dependências**:
   ```powershell
   pip install -r requirements.txt
   ```
3. **Configurar variáveis de ambiente** (opcional, sobrepõem defaults definidos em `AppSettings`):
   - `APP_NAME`
   - `API_VERSION`
   - `DATABASE_URL`
   - `HTTP_TIMEOUT_SECONDS`
   - `MAX_RETRY_ATTEMPTS`

## Execução Local

1. **Migrar estrutura inicial** (SQLite)
   ```powershell
   python -m src.main --create-user --name "monitoring-admin" --token "seu-token-super-seguro"
   ```
2. **Subir a API**
   ```powershell
   uvicorn src.main:app --host 0.0.0.0 --port 8000
   ```
3. **Explorar documentação interativa** em `http://localhost:8000/docs`.

## Implantação na Railway

1. **Provisionar projeto** via CLI:
   ```bash
   railway login
   railway init monitoring-api
   ```
2. **Definir variáveis**:
   ```bash
   railway variables set DATABASE_URL="postgresql://user:pass@host:5432/db"
   railway variables set APP_NAME="Enterprise Site Monitoring"
   railway variables set API_VERSION="v1"
   ```
3. **Configurar deploy** com build command:
   - Build: `pip install -r requirements.txt`
   - Start: `uvicorn src.main:app --host 0.0.0.0 --port $PORT`
4. **Promover ambiente** após logs confirmarem que o servidor iniciou sem erros.

## Integrações Práticas

### Autenticação

- Cada chamada exige header `Authorization: Bearer <api_key>`.
- Chaves geradas via CLI `--create-user` (armazenadas com hash).

### Exemplo Python (Requests)

```python
import requests

BASE_URL = "https://seu-domino.railway.app"
API_KEY = "token-entregue-pelo-admin"

headers = {"Authorization": f"Bearer {API_KEY}"}

# 1) Registrar um novo site para monitoramento
payload = {
    "name": "Portal Financeiro",
    "url": "https://financeiro.minhaempresa.com"
}

response = requests.post(
    f"{BASE_URL}/monitoring/add-site",
    json=payload,
    headers=headers,
    timeout=10
)
response.raise_for_status()
print("Site registrado", response.json())

# 2) Consultar status agregados
status_response = requests.get(
    f"{BASE_URL}/monitoring/status",
    headers=headers,
    timeout=10
)
status_response.raise_for_status()
print("Status atuais", status_response.json())
```

### Exemplo Node.js (Fetch com Retry)

```javascript
import fetch from "node-fetch";

const BASE_URL = "https://seu-domino.railway.app";
const API_KEY = process.env.MONITORING_API_KEY;

async function registerSite(name, url) {
  const response = await fetch(`${BASE_URL}/monitoring/add-site`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${API_KEY}`,
    },
    body: JSON.stringify({ name, url }),
  });

  if (!response.ok) {
    const details = await response.text();
    throw new Error(`Erro ao registrar site: ${response.status} - ${details}`);
  }

  return response.json();
}

async function listStatuses() {
  const response = await fetch(`${BASE_URL}/monitoring/status`, {
    headers: { Authorization: `Bearer ${API_KEY}` },
  });

  if (!response.ok) {
    const details = await response.text();
    throw new Error(`Erro ao listar status: ${response.status} - ${details}`);
  }

  return response.json();
}

(async () => {
  await registerSite("Checkout", "https://checkout.saaS.com");
  const { sites } = await listStatuses();
  console.log("Status monitorado:", sites);
})();
```

### Exemplo Terraform + External Data Source

```hcl
terraform {
  required_providers {
    http = {
      source  = "hashicorp/http"
      version = "3.4.0"
    }
  }
}

variable "monitoring_api_url" {}
variable "monitoring_api_key" {}

locals {
  headers = {
    "Authorization" = "Bearer ${var.monitoring_api_key}"
  }
}

# Consulta status e expõe para composição com outras infra estruturas
data "http" "monitoring_status" {
  url        = "${var.monitoring_api_url}/monitoring/status"
  request_headers = local.headers
}

output "status_payload" {
  value = jsondecode(data.http.monitoring_status.response_body)
}
```

### Exemplo Workflow GitHub Actions

```yaml
name: Monitor Services

on:
  schedule:
    - cron: "*/15 * * * *"

jobs:
  check-status:
    runs-on: ubuntu-latest
    steps:
      - name: Call Monitoring API
        env:
          MONITORING_API_KEY: ${{ secrets.MONITORING_API_KEY }}
        run: |
          curl --fail \
            --header "Authorization: Bearer $MONITORING_API_KEY" \
            "https://seu-domino.railway.app/monitoring/status"
```

## Fluxo Operacional Interno

1. **Router** recebe payload e injeta dependências (`AuthDependency`, `MonitoringFacade`).
2. **Facade** coordena casos de uso em `SiteService` (camada application).
3. **Service** aplica validações, persiste com repositórios SQLAlchemy e aciona verificações de disponibilidade.
4. **Result Pattern** garante propagação de sucesso/erro controlada até a camada de apresentação.
5. **Response Builder** padroniza envelope de saída, reduzindo acoplamento com FastAPI.

## Testes e Qualidade

- Rodar `pytest` para validar caminhos críticos.
- Diretriz de cobertura: manter cenário feliz e edge cases (URLs inválidas, token ausente, duplicidade de nome).
- Para novos recursos, incluir testes unitários em `tests/modules/monitoring` seguindo organização por caso de uso.

## Boas Práticas

- **Segurança**: tokens nunca armazenados em texto plano; use variáveis de ambiente seguras em produção.
- **Observabilidade**: logging estruturado pronto para integração com ELK/Splunk; configure `configure_logging()` para seu target.
- **Escalabilidade**: substitua SQLite por Postgres ou MySQL em produção; ajustar `DATABASE_URL`.
- **Resiliência**: personalize `HTTP_TIMEOUT_SECONDS` e `MAX_RETRY_ATTEMPTS` para lidar com endpoints instáveis.

## Suporte e Evolução

- **Ponto de contato**: definir responsável conforme políticas da organização.
- **Roadmap sugerido**: incorporar notificações (e-mail/SMS), dashboards, métricas Prometheus, webhooks e auditoria.
- **Contribuições**: seguir diretrizes enterprise descritas em `.zencoder/rules/rules.md` e manter padrões de código sênior (SOLID, camadas independentes, testes adequados).
