# 🤖 Chatbot WhatsApp com n8n + WAHA + Groq

Workflow de chatbot para WhatsApp usando n8n como orquestrador, WAHA como API do WhatsApp, Groq como modelo de linguagem e Redis para memória de conversas.

---

## 📋 Visão Geral

O bot recebe mensagens do WhatsApp via webhook, filtra mensagens inválidas (grupos, mensagens próprias), processa com IA e responde automaticamente.

**Agente:** Lucas — vendedor da Style Men, loja premium de roupas masculinas.

---

## 🧩 Fluxo do Workflow

```
Webhook → DADOS → If → AI Agent → Send Seen → Send Text
                              ↑          ↑
                        Groq Model    Redis Memory
```

1. **Webhook** — recebe eventos do WAHA via POST
2. **DADOS** — extrai campos relevantes (session, chatid, pushName, etc.)
3. **If** — filtra mensagens: só passa se não for do próprio bot, for evento `message` e não for grupo
4. **AI Agent** — processa a mensagem com o modelo Groq + memória Redis
5. **Send Seen** — marca a mensagem como lida no WhatsApp
6. **Send Text** — envia a resposta do agente ao usuário

---

## 🛠️ Stack

| Serviço | Função |
|---|---|
| [n8n](https://n8n.io) | Orquestrador do workflow |
| [WAHA](https://waha.devlike.pro) | API WhatsApp (engine GOWS) |
| [Groq](https://groq.com) | Modelo de linguagem (llama-3.3-70b-versatile) |
| [Redis](https://redis.io) | Memória de conversas por sessão |
| [PostgreSQL](https://postgresql.org) | Banco de dados do n8n |

---

## 🚀 Como Rodar

### Pré-requisitos

- [Docker](https://www.docker.com/) instalado
- Conta no [Groq](https://console.groq.com) com API Key gratuita

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repo.git
cd seu-repo
```

### 2. Suba os containers

```bash
docker compose up -d
```

### 3. Acesse o n8n

```
http://localhost:5678
```

### 4. Configure as credenciais no n8n

- **Groq API** → adicione sua API Key do Groq
- **WAHA API** → Host URL: `http://localhost:3000`, API Key: `noauth`
- **Redis** → Host: `localhost`, Porta: `6379`, Senha: `default`

### 5. Importe o workflow

- No n8n, vá em **Workflows → Import from file**
- Selecione o arquivo `workflow.json`

### 6. Conecte o WhatsApp

- Acesse `http://localhost:3000`
- Inicie uma sessão e escaneie o QR Code com seu WhatsApp

### 7. Ative o workflow

- No n8n, clique em **Activate** no workflow importado

---

## ⚙️ Configuração do docker-compose

```yaml
services:
  redis:
  postgres:
  waha:
    environment:
      WHATSAPP_HOOK_URL: http://host.docker.internal:5678/webhook/webhook
      WHATSAPP_DEFAULT_ENGINE: GOWS
      WAHA_NO_API_KEY: true
  n8n:
    environment:
      WEBHOOK_URL: http://host.docker.internal:5678
```

---

## 🧠 Memória de Conversas

O Redis armazena o histórico de cada conversa usando o `chatid` como chave de sessão.

- **TTL:** 3600 segundos (1 hora de inatividade)
- **Janela de contexto:** 4 mensagens anteriores

---

## 🔍 Condições do Filtro (nó If)

| Condição | Valor esperado |
|---|---|
| `payload.fromMe` | `false` |
| `event` | `message` |
| `payload._data.Info.IsGroup` | `false` |

---

## 📁 Estrutura do Repositório

```
📁 seu-repo
 ┣ 📄 workflow.json       # Workflow do n8n
 ┣ 📄 docker-compose.yml  # Configuração dos containers
 ┗ 📄 README.md           # Este arquivo
```
