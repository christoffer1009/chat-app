# Chat App 💬

Sala de chat em tempo real com React no front e Node.js + Socket.IO no back: mensagens instantâneas, lista de usuários online e indicador de "digitando...".

## Funcionalidades

- Troca de mensagens em tempo real via WebSocket (Socket.IO)
- Lista de usuários online atualizada na entrada e na saída
- Indicador de digitação para os outros participantes
- Front em React com Vite; API em Express

## Stack

- **Front:** React 18 + Vite (`client/`)
- **Back:** Node.js + Express + Socket.IO (`api/`), escutando na porta **4000**

## Como rodar

Suba a API e o front em terminais separados:

```bash
git clone https://github.com/christoffer1009/chat-app.git
cd chat-app

# terminal 1 — API (porta 4000)
cd api
npm install
npm run dev

# terminal 2 — front (Vite)
cd client
npm install
npm run dev
```

Depois abra o endereço que o Vite mostrar no terminal.

## Status

Projeto de 2023, mantido como registro de portfólio. Um remake em TypeScript, com testes, está planejado.
