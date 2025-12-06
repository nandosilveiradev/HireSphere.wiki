# 🌱 Fase 2 – Crescimento

## 📅 Cronograma  
**Início:** 01/01/2026  
**Fim:** 31/01/2026  



## 📋 Checklist de Sub-issues

### 🔹 Engajamento  
- [ ] Implementar sistema de notificações (novas vagas, avaliações, interações no feed)  
- [ ] Criar sistema de mensagens diretas entre usuários e empresas  
- [ ] Adicionar curtidas e comentários em posts do feed  

### 🔹 Escalabilidade  
- [ ] Otimizar consultas no banco de dados para vagas e avaliações  
- [ ] Implementar cache para buscas mais rápidas  
- [ ] Configurar monitoramento de performance (ex.: Grafana, Prometheus)  

### 🔹 Empresas  
- [ ] Criar painel de controle para empresas (estatísticas de vagas e avaliações)  
- [ ] Permitir edição e atualização de vagas publicadas  
- [ ] Adicionar tags de tecnologia nas vagas (ex.: React, Node.js, Python)  

### 🔹 Usuários  
- [ ] Criar perfil público de usuários (experiência, conquistas, avaliações feitas)  
- [ ] Adicionar histórico de candidaturas  
- [ ] Implementar recomendações de vagas baseadas em perfil  

### 🔹 Infra local com Docker  
- [ ] Ajustar `docker-compose.yml` para suportar cache (Redis)  
- [ ] Configurar serviço de monitoramento (Grafana/Prometheus)  
- [ ] Documentar instruções de uso no Wiki para ambiente local  

---
### 🧪 Testes e Garantia de Qualidade
- **End-to-End (E2E):** simular usuário navegando (login → candidatura → feedback).
- **Performance:** medir tempo de resposta em buscas de vagas.
- **Ferramentas:** Cypress/Playwright, k6.
- **Checklist:**
  - Testar sistema de notificações.
  - Testar mensagens diretas entre usuários e empresas.
  - Validar cache e otimização de consultas.

---

## 📊 Progresso  
**Sub-issues concluídos:** 0/12  
**Status atual:** Backlog  

---

## 🛠️ Notas Técnicas  
• Frontend: React + Tailwind  
• Backend: Node.js + Express  
• Banco de dados: PostgreSQL + Redis (cache)  
• Infra: Monitoramento com Grafana/Prometheus  
• Autenticação: JWT + OAuth (Google)  
• **Dev local:** Docker + Docker Compose  

---

## 📌 Resultado esperado  
Até 31/01/2026, o HireSphere deve oferecer:  
• Notificações e mensagens diretas  
• Perfis públicos de usuários e painéis para empresas  
• Busca otimizada e escalável  
• Engajamento maior via feed interativo  
• Infra local expandida com Redis e monitoramento  
