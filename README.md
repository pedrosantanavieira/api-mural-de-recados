# API - Mural de Recados (Back-end)

API RESTful desenvolvida com Node.js e Express para gerenciar os comentários do projeto Mural de Recados. O foco principal é a segurança e a configuração de deploy em produção.

## 🔗 Link da API
- **API no ar (Render):** [https://api-mural-de-recados.onrender.com](https://api-mural-de-recados.onrender.com)

## 🚀 Tecnologias Utilizadas
- **Node.js**
- **Express**
- **CORS** (para permitir a comunicação com o front-end)
- **Dotenv** (para variáveis de ambiente)

## 🛡️ Segurança
A rota `POST /comentarios` possui um middleware de validação que rejeita qualquer comentário que contenha a tag `<script>`. Se um ataque for detectado, a API responde com:
- **Status 400 (Bad Request)**
- **JSON:** `{ "erro": "Ataque detectado!" }`

## ⚙️ Como rodar localmente
1. Clone o repositório.
2. Instale as dependências: `npm install`
3. Inicie o servidor: `node server.js`
4. O servidor rodará na porta 3000 (ou na porta definida no `.env`).

## 🧪 CI (Integração Contínua)
O repositório possui um workflow do GitHub Actions (`.github/workflows/ci.yml`) que verifica a sintaxe do código a cada `push` na branch `main`, garantindo que o servidor não suba com erros de escrita.
