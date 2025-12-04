# 📖 Manual Oficial de Branches e Commits – HireSphere

Este documento é o manual oficial de convenções de branches e commits do projeto HireSphere.  
Ele deve ser seguido por todos os colaboradores para garantir organização, previsibilidade e estabilidade no fluxo de desenvolvimento.

⚠️ Importante: Este manual não é apenas uma sugestão, mas uma regra de trabalho para manter o projeto consistente e auditável.

## 🌿 Estrutura de Branches

### Branches principais
- **main** → versão estável, sempre pronta para produção.
- **develop** → branch de integração, recebe merges de `feature/`, `bugfix/` e `review/`.

### Branches de trabalho
- **feature/** → novas funcionalidades
- **bugfix/** → correções de bugs em desenvolvimento
- **review/** → revisão de código antes de integrar
- **release/** → preparação de versão estável
- **hotfix/** → correções urgentes em produção
- **error-tests/** → simulação de erros controlados para testes

## 📝 Convenção de Commits

### Estrutura
```
<tipo>(escopo): descrição curta
[corpo opcional]
[rodapé opcional]
```

### Tipos principais
- **feat:** nova funcionalidade
- **fix:** correção de bug
- **docs:** mudanças na documentação
- **style:** ajustes de formatação
- **refactor:** refatoração sem alterar comportamento
- **test:** inclusão ou ajuste de testes
- **chore:** manutenção (configs, dependências, etc)
- **release:** preparação de versão estável
- **hotfix:** correção crítica em produção
- **error:** commits de branches de erro proposital

## 🔄 Fluxo de Integração

1. Criar `feature/` ou `bugfix/` a partir de `develop`.
2. Após finalizar, abrir `review/` para validação.
3. Merge em `develop` após aprovação.
4. Criar `release/x.y.z` a partir de `develop`.
5. Merge em `main` e `develop`. Criar tag: `v1.0.0`.
6. Para emergências, criar `hotfix/` a partir de `main`. Merge em `main` e `develop`.
7. Para testes de falhas, usar `error-tests/` sem merge em branches principais.

## ✅ Regras de estabilidade
- `main`: nunca recebe commits diretos.
- `develop`: recebe merges de `feature/`, `bugfix/` e `review/`.
- `release`: estabiliza antes de produção.
- `hotfix`: corrige emergências em produção.
- `review`: garante qualidade antes de integrar.
- `error-tests`: usado apenas para simulação de falhas.

## 📌 Exemplos

### Branches
```
feature/authentication-jwt
feature/user-profile
feature/job-posting
feature/job-search-filter
feature/application-tracking
feature/admin-dashboard
feature/payment-integration
feature/email-notifications
feature/social-login-google
feature/resume-upload

bugfix/login-error
bugfix/job-filter-broken
bugfix/profile-picture-upload
bugfix/email-not-sending
bugfix/dashboard-crash
bugfix/payment-validation
bugfix/api-timeout
bugfix/resume-parser-error
bugfix/missing-translations
bugfix/notification-duplicates

review/authentication-jwt
review/user-profile
review/job-posting
review/job-search-filter
review/application-tracking
review/admin-dashboard
review/payment-integration
review/email-notifications
review/social-login-google
review/resume-upload

release/0.1.0
release/0.2.0
release/0.3.0
release/0.4.0
release/0.5.0
release/1.0.0
release/1.1.0
release/1.2.0
release/2.0.0
release/2.1.0

hotfix/login-crash
hotfix/payment-timeout
hotfix/email-service-down
hotfix/job-posting-error
hotfix/api-security-bug
hotfix/dashboard-broken
hotfix/resume-upload-failure
hotfix/translation-missing
hotfix/notification-loop
hotfix/database-connection

error-tests/api-timeout
error-tests/db-connection-failure
error-tests/invalid-input
error-tests/memory-leak
error-tests/slow-query
error-tests/email-failure
error-tests/cache-miss
error-tests/file-upload-error
error-tests/authentication-failure
error-tests/payment-error
```

### Commits
```
feat(auth): adicionar login com JWT
feat(profile): criar página de perfil
feat(job): cadastro de vagas
feat(search): filtros avançados
feat(application): rastrear candidaturas
feat(admin): painel administrativo
feat(payment): integração com gateway
feat(email): envio de notificações
feat(social): login com Google
feat(resume): upload de currículos

fix(auth): corrigir erro de login
fix(api): corrigir timeout
fix(profile): corrigir upload de foto
fix(email): corrigir envio duplicado
fix(dashboard): corrigir crash
fix(payment): corrigir validação
fix(job): corrigir filtro
fix(resume): corrigir parser
fix(translations): corrigir idioma
fix(notification): corrigir duplicação

docs(readme): atualizar instruções de setup
docs(wiki): incluir roadmap fase 3
docs(api): documentar endpoints de vagas
docs(auth): adicionar guia de login
docs(db): atualizar modelo ER
docs(docker): instruções de containers
docs(changelog): versão 1.0.0
docs(conventions): adicionar regras de commits
docs(layout): atualizar guia de UI
docs(test): documentar casos de teste

style(css): ajustar espaçamento
style(js): remover console.log
style(html): corrigir indentação
style(api): padronizar nomes
style(code): aplicar lint
style(ui): ajustar cores
style(form): alinhar labels
style(navbar): corrigir padding
style(button): ajustar hover
style(grid): corrigir layout

refactor(auth): simplificar lógica de login
refactor(api): melhorar performance
refactor(profile): reorganizar componentes
refactor(job): modularizar filtros
refactor(application): otimizar queries
refactor(admin): separar serviços
refactor(payment): melhorar integração
refactor(email): simplificar envio
refactor(social): melhorar fluxo
refactor(resume): otimizar parser

test(auth): adicionar testes de login
test(api): validar endpoints
test(profile): criar testes de upload
test(job): testar cadastro de vagas
test(search): validar filtros
test(application): rastrear candidaturas
test(admin): testar painel
test(payment): validar integração
test(email): testar notificações
test(resume): validar upload

chore(deps): atualizar dependências
chore(config): ajustar eslint
chore(ci): configurar pipeline
chore(docker): atualizar imagem base
chore(env): adicionar variáveis
chore(build): otimizar processo
chore(test): configurar jest
chore(lint): aplicar regras
chore(prettier): padronizar código
chore(security): atualizar pacotes críticos

release: preparar versão 1.0.0
release: preparar versão 1.1.0
release: preparar versão 2.0.0
release: atualizar changelog
release: marcar milestone concluído
release: gerar tag v1.0.0
release: gerar tag v1.1.0
release: gerar tag v2.0.0
release: atualizar documentação
release: publicar release notes

hotfix(auth): corrigir crash em produção
hotfix(payment): corrigir timeout em produção
hotfix(email): corrigir falha de envio
hotfix(api): corrigir bug crítico
hotfix(job): corrigir erro em produção
hotfix(dashboard): corrigir falha grave
hotfix(resume): corrigir upload em produção
hotfix(notification): corrigir loop infinito
hotfix(db): corrigir conexão em produção
hotfix(cache): corrigir falha crítica

error(api): simular falha de autenticação
error(db): forçar falha de conexão
error(input): enviar dados inválidos
error(memory): simular memory leak
error(query): criar consulta lenta
error(email): simular falha de envio
error(cache): simular cache miss
error(file): simular erro de upload
error(auth): simular login inválido
error(payment): simular erro de pagamento
```
