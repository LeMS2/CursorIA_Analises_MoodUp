# 📊 Planejamento do Projeto MoodUp

## 👥 Organização da Equipe (3 pessoas)

### 🧩 Pessoa 1 — Backend / API & Segurança
- Corrigir `AuthController::register` para contrato final  
- Implementar rotas de recuperação de senha no backend  
- Adicionar auditoria/logs (auth, moods, termos, exclusões)  
- Garantir padronização de respostas/erros de API  

---

### 📱 Pessoa 2 — Frontend Mobile
- Ajustar fluxo de cadastro conforme contrato backend final  
- Finalizar UX de recuperação de senha (solicitar link + confirmação)  
- Refinar dashboard/histórico mensal e estados de erro/carregamento  
- Integrar consumo de predição ML (quando API estiver pronta)  

---

### 🤖 Pessoa 3 — Machine Learning & Integração
- Refatorar `ml_project_final.py` para pipeline reprodutível (treino/inferência)  
- Publicar API de predição estável (`POST /predict`)  
- Retornar classe + probabilidade + metadados  
- Versionar modelo/scaler/features e definir estratégia de atualização  

---

# 🗓️ Cronograma em Sprints

## 🚀 Sprint 1 (Semana 1) — Base Crítica (P0)

### Backend
- Implementar recuperação de senha completa  
- Padronizar contrato do `register`  
- Definir contrato da integração ML (`POST /predict`)  

### Frontend
- Ajustar fluxo de cadastro  
- Finalizar fluxo “esqueci senha”  
- Validar navegação completa de autenticação  

### Machine Learning
- Criar pipeline reprodutível (pré-processamento → treino → avaliação → inferência)  
- Publicar API mínima (`POST /predict`)  
- Retornar predição + probabilidade  

📦 **Entregável:**  
Auth consistente + recuperação de senha funcional + API ML mínima

---

## 🔗 Sprint 2 (Semana 2) — Integração e Funcionalidades (P1)

### Backend
- Integrar Laravel com serviço de ML (HTTP + fallback)  
- Criar endpoint intermediário para predição  
- Ajustar resumo mensal (30 dias reais)  

### Frontend
- Consumir endpoint de predição  
- Melhorar tratamento de erros e estados vazios  
- Ajustar dashboard (semanal vs mensal)  

### Machine Learning
- Melhorar avaliação (métricas)  
- Versionar artefatos (`.pkl`)  
- Documentar API ML  

📦 **Entregável:**  
ML integrado + dashboards corretos + arquitetura estável  

---

## 🛡️ Sprint 3 (Semana 3) — Qualidade e Apresentação (P2/P3)

### Backend
- Implementar logs de auditoria  
- Garantir conformidade com LGPD  
- Criar testes automatizados  

### Frontend
- Polir UX (loading, erros, estados vazios)  
- Garantir fluxo de termos e privacidade  
- Preparar demonstração ponta a ponta  

### Machine Learning
- Consolidar relatório técnico  
- Preparar exemplos para demo  
- Apoiar narrativa da apresentação  

📦 **Entregável:**  
Sistema completo, auditável e pronto para apresentação  

---

# ✅ Checklist de Execução

## 🔴 P0 — Crítico
- [ ] Recuperação de senha completa  
- [ ] Contrato `register` alinhado  
- [ ] API ML (`POST /predict`) com probabilidade  

## 🟡 P1 — Alto Impacto
- [ ] Integração Laravel ↔ ML  
- [ ] Dashboard mensal correto (30 dias)  
- [ ] Predição consumida no frontend  

## 🔵 P2 — Qualidade
- [ ] Logs de auditoria + LGPD  
- [ ] Testes automatizados  
- [ ] Documentação técnica  

## ⚪ P3 — Evolução
- [ ] Polimento UX  
- [ ] Observabilidade (logs/erros)  
- [ ] Roteiro de apresentação  

---

# 🎯 Definição de Pronto (DoD)

### Backend
- Endpoints testados  
- Contratos estáveis  
- Tratamento de erro padronizado  

### Frontend
- Fluxos completos  
- Sem rotas quebradas  
- Feedback claro ao usuário  

### Machine Learning
- Modelo versionado  
- Inferência reproduzível  
- Métricas documentadas  
- API funcional  