# API Simples com SQLite e Frontend HTML

Este projeto/prova consiste em uma API simples desenvolvida em Node.js com banco de dados SQLite, e uma interface HTML que consome seus endpoints através de JavaScript.

## 🚀 Como executar o projeto

### 1️⃣ Iniciar o servidor
1. Acesse o arquivo principal do backend:
   app.js

2. Execute o comando no terminal:
   npm run start

3. O servidor será iniciado em:
   http://localhost:3000

### 2️⃣ Abrir o frontend
1. Localize o arquivo:
   index.html

2. Abra-o diretamente em um navegador.

3. A interface permitirá criar, listar, editar e excluir itens conectando-se à API.

## ⚙️ Tecnologias utilizadas
- Node.js  
- Express  
- SQLite3  
- HTML  
- CSS  
- JavaScript

## 📚 Endpoints principais
| Método | Rota         | Descrição                  |
|--------|---------------|----------------------------|
| GET    | /items        | Lista todos os itens       |
| POST   | /items        | Cria um novo item          |
| PUT    | /items/:id    | Atualiza um item existente |
| DELETE | /items/:id    | Remove um item             |

## 🧩 Observações
- Certifique-se de instalar as dependências antes de iniciar:
  npm install
- Caso ocorra erro com o SQLite, utilize a versão **Node 20 LTS**.
- A documentação Swagger estará disponível em:
  http://localhost:3000/api-docs
