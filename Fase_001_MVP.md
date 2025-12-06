# 🚀 Fase 1 – MVP

## 📅 Cronograma  
**Início:** 04/12/2025  
**Fim:** 31/12/2025  

---


## 📋 Checklist de Sub-issues

### 🔹 Configuração inicial  
- [ ] Configurar repositório, Wiki, README e Project (#16)  
- [ ] Definir estrutura de branches e convenções de commits (#17)  

### 🔹 Banco de dados  
- [ ] Criar estrutura de banco de dados (usuários, empresas, vagas, avaliações) (#18)  
- [ ] Configurar migrations e seeds iniciais (#19)  

### 🔹 Autenticação  
- [ ] Implementar cadastro de usuários com e-mail/senha (#20)  
- [ ] Implementar cadastro de empresas com autenticação OAuth (#21)  
- [ ] Criar fluxo de login/logout e recuperação de senha (#22)  

### 🔹 Sistema de vagas  
- [ ] Desenvolver sistema de publicação de vagas (CLT, PJ, freelas) (#23)  
- [ ] Implementar busca de vagas (#24)  
- [ ] Criar filtros básicos (área, modelo de trabalho, localização) (#25)  

### 🔹 Funcionalidades extras  
- [ ] Criar sistema de avaliações de empresas (#26)  
- [ ] Criar feed de posts e conquistas (#27)  

### 🔹 Layout e monetização  
- [ ] Configurar layout responsivo (desktop e mobile) (#28)  
- [ ] Integrar AdSense no layout (sidebar desktop, footer mobile) (#29)  

### 🔹 Infra local com Docker  
- [ ] Criar `Dockerfile` para backend (Node.js + Express)  
- [ ] Criar `Dockerfile` para frontend (React + Tailwind)  
- [ ] Configurar `docker-compose.yml` com PostgreSQL, backend e frontend  
- [ ] Criar `.env.example` para variáveis locais (DB, JWT, OAuth)  
- [ ] Documentar instruções de uso no Wiki (subir com `docker-compose up`)  

---


### 🧪 Testes e Garantia de Qualidade
- **Unitários:** validação de senha, cadastro de usuários, criação de vagas.
- **Integração:** endpoints de autenticação e banco de dados.
- **Ferramentas:** Jest, Supertest, React Testing Library.
- **Checklist:**
  - Testar fluxo de login/logout.
  - Testar criação de vaga e candidatura.
  - Validar migrations e seeds iniciais.

---

## 📊 Progresso  
**Sub-issues concluídos:** 0/19  
**Status atual:** In Progress  

---

## 🛠️ Notas Técnicas  
• Frontend: React + Tailwind  
• Backend: Node.js + Express  
• Banco de dados: PostgreSQL  
• Autenticação: JWT + OAuth (Google)  
• Infra: GitHub Projects, GitHub Actions, Vercel  
• **Dev local:** Docker + Docker Compose  

---

## 📌 Resultado esperado  
Até 31/12/2025, o MVP deve estar pronto com:  
• Cadastro de usuários e empresas  
• Publicação e busca de vagas  
• Avaliações e feed  
• Layout responsivo  
• Monetização inicial via AdSense  
• Infra local rodando via Docker Compose  
