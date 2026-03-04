# Ticket

**Projeto:** Ticket  
**Desenvolvedores:** Stelvio Ribeiro, Pavlov Calymor  

---

## Descrição do Projeto

O **Ticket** é um sistema web para gerenciamento e venda de tickets de eventos. O sistema permite que o **admin** crie e gerencie eventos, enquanto os usuários podem comprar tickets diretamente pelo site. Após a compra, um **QR code único** é gerado para cada ticket, garantindo a verificação de identidade no dia do evento.  

O projeto tem foco em ser escalável, seguro e responsivo, utilizando as tecnologias modernas de frontend e backend.

---

## Tecnologias Utilizadas

**Frontend:**  
- React  
- TailwindCSS  
- React Router  
- Axios (para comunicação com o backend)  

**Backend:**  
- Node.js  
- Express  
- MySQL (banco de dados)  
- JWT (autenticação do admin)  
- Bibliotecas auxiliares: QR code, validação de dados, integração com gateways de pagamento  

---

## Estrutura de Pastas

### Frontend
```bash
/frontend
├─ /src
│ ├─ /components # Componentes reutilizáveis (Botões, Cards, Formulários)
│ ├─ /pages # Páginas principais (Eventos, Compra, QR code)
│ ├─ /services # Chamadas API para o backend
│ ├─ /utils # Funções auxiliares (validação, formatação)
│ ├─ /styles # Configurações e customizações TailwindCSS
│ └─ App.jsx # Componente principal do React
└─ package.json
```

### Backend
```bash
/backend
├─ /src
│ ├─ /controllers # Lógica dos endpoints
│ ├─ /routes # Definição das rotas
│ ├─ /models # Modelos do banco de dados (Eventos, Tickets, Admin)
│ ├─ /services # Serviços auxiliares (Pagamentos, QR code, autenticação)
│ ├─ /middlewares # Middleware (JWT, validação, tratamento de erros)
│ └─ server.js # Inicialização do servidor Express
└─ package.json
```

---

## Funcionalidades

- Login único para o **admin** (sem cadastro de usuários).  
- CRUD de eventos pelo admin (criar, editar, excluir, listar).  
- Compra de tickets pelo usuário com integração de pagamento.  
- Geração de **QR code único** para cada ticket.  
- Validação do ticket no dia do evento.  
- Armazenamento seguro de informações dos usuários e eventos.  

---

## Como Executar

### Frontend
```bash
cd frontend
npm install
npm start
```
### Frontend
```bash
cd backend
npm install
node src/server.js
```

## Observações

O sistema foi desenvolvido com divisão clara de responsabilidades:

**Frontend:** Pavlov Calymor

**Backend:** Stelvio Ribeiro

O projeto é escalável e pode ser expandido para suportar múltiplos eventos e administradores no futuro.

**Ticket – Sistema de venda de tickets de eventos, moderno, seguro e funcional.**