# Diagnóstico do Projeto

Com base no que existe hoje no projeto e cruzando com `primeira_analise_cursor.md`, o cenário ficou assim:

## 🔎 Diagnóstico Atual (o que já está pronto vs. faltante)

- Base do produto está bem avançada:
  - Backend Laravel + frontend Expo integrados
  - Autenticação
  - Registro de humor
  - Resumo/insights
  - Persistência

  *(Coerente com `PROJECT_CONTEXT.md` e com a análise anterior)*

- **Gap principal:**  
  ML ainda não está integrado em produção ao backend  
  *(também alinhado com `primeira_analise_cursor.md`)*

- **Nova evidência importante:**  
  Existe sim um documento de requisitos no repositório:
  - `REQUISITOS_RESUMIDOS.md`
  - Inclui cronograma, requisitos técnicos e bloco de ML

- **Possível divergência da análise anterior:**
  - `primeira_analise_cursor.md` marca recuperação de senha como “não atendida”
  - Porém, backend aparenta ter fluxo OTP/SendGrid implementado
  - 👉 Necessita validação funcional ponta a ponta

- **Itens ausentes com nome exato:**
  - Não encontrados:
    - `Cronograma_Projeto_de_Sistemas`
    - `Especificação do Sistema`
  - Conteúdo equivalente parece consolidado em:
    - `REQUISITOS_RESUMIDOS.md`

---

## 🔁 Comparação com `primeira_analise_cursor.md`

### ✅ Confirma:
- Chat ainda mock
- Integração ML pendente
- Falta de testes automatizados robustos
- Necessidade de documentação e observabilidade

### 🔄 Atualiza:
- Validação com requisitos formais agora pode ser feita via:
  - `REQUISITOS_RESUMIDOS.md`

### 🎯 Refina prioridade:
- Além de integrar ML, precisa:
  - Fechar requisitos de cronograma acadêmico
  - CRUD completo com validações formais
  - Relatórios
  - Logs/auditoria/LGPD

---

## 📋 Plano detalhado do que falta (priorizado)

### 🚨 P0 — Entrega crítica (obrigatório)

- Integrar ML em produção:
  - Serviço Python (Flask/FastAPI)
  - Endpoint real consumido pelo Laravel

- Garantir contrato de API estável:
  - Front ↔ Back
  - Cadastro, auth, predict, tratamento de erros

- Validar checklist obrigatório de:
  - `REQUISITOS_RESUMIDOS.md`
  - Especialmente: *funcional completo para apresentação final*

⏱ **Estimativa:** 2 a 3 semanas

---

### ⚡ P1 — Alto impacto funcional

- Substituir chat mock por integração real:
  - LLM/API ou regra inteligente com dados reais

- Revisar:
  - Resumo mensal
  - Consistência de métricas

- Conectar sugestões do app a dados reais:
  - Evitar mocks locais no front

⏱ **Estimativa:** 1,5 a 2,5 semanas

---

### 🧪 P2 — Qualidade de entrega

- **Testes automatizados**
  - Backend:
    - Auth
    - Moods
    - Summaries
    - Predict/recomendações
  - Front:
    - Login
    - Registro de humor
    - Dashboard

- Logs estruturados + auditoria:
  - Aderência a requisitos técnicos/LGPD

- Documentação:
  - OpenAPI/Swagger
  - Guia de execução do ML

⏱ **Estimativa:** 1,5 a 2 semanas

---

### ✨ P3 — Polimento e evolução

- Melhorias de UX:
  - Estados de erro
  - Estados vazios
  - Loading
  - Mensagens consistentes

- Pipeline CI/CD:
  - Build
  - Testes
  - Deploy

- Versionamento do modelo ML:
  - Rotina de atualização controlada

⏱ **Estimativa:** 1 a 1,5 semana

---

## ⏳ Estimativa total de conclusão

- 🎓 **MVP acadêmico (requisitos obrigatórios):**
  - 3 a 5 semanas

- 💼 **Versão robusta para demonstração profissional:**
  - 6 a 9 semanas

> Assumindo 1 dev full-time + apoio pontual  
> Com equipe paralela, o prazo reduz

---

## 🚀 Melhorias recomendadas (já que muita coisa está pronta)

### 🔒 Priorizar confiabilidade (antes de novas features)

- Contrato de API versionado
- Testes de regressão
- Observabilidade
- Documentação executável

---

### 🤖 Evoluir o ML para nível de produto

- Transformar script em serviço real:
  - Módulo limpo
  - Endpoint previsível
  - Métricas de inferência
  - Fallback quando indisponível

---

### 🎤 Preparar modo apresentação

- Roteiro de demo com cenário real
- Métricas antes/depois
- Evidências de requisitos atendidos:
  - Matriz: **Requisito → Evidência no código**

---
