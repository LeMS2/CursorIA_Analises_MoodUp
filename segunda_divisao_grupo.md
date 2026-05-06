# 📦 Divisão por Frentes (Back, Front, ML)

Divisão do trabalho em 3 frentes com foco no que ainda falta no projeto.

---

## 🖥️ Back-end (Pessoa 1)

### 📌 Responsabilidades
- Integrar o serviço de ML ao Laravel:
  - Consumo HTTP do `/predict`
  - Tratamento de erro, timeout e fallback

- Substituir endpoints mock:
  - Principalmente chat (em andamento)

- Revisar consistência dos endpoints:
  - Resumo semanal (`weekly`)
  - Resumo mensal (`monthly`)
  - Contratos usados pelo app

- Fechar requisitos técnicos:
  - Logs estruturados
  - Trilha mínima de auditoria
  - Documentação de API

- Criar testes automatizados:
  - Auth
  - Moods
  - Summaries
  - Predict/Chat

### ⚠️ Faltas principais hoje
- Integração ML produtiva
- Chat ainda mock
- Falta de testes de negócio
- Falta de observabilidade/auditoria

⏱ **Estimativa:** 2,5 a 4 semanas

---

## 📱 Front-end (Pessoa 2)

### 📌 Responsabilidades
- Remover mocks de sugestões:
  - Consumir endpoints reais (predição/recomendação) (em andamento)

- Ajustar contratos com backend:
  - Cadastro/Login
  - Tratamento de erros
  - Payloads
  - Estados:
    - Loading
    - Empty
    - Error

- Consolidar telas principais:
  - Especialmente dashboard/index
  - Usando dados reais da API

- Melhorar UX de fluxos críticos:
  - Recuperação de senha
  - Validações
  - Mensagens de erro

- Criar testes de interface:
  - Login
  - Registro de humor
  - Dashboard

### ⚠️ Faltas principais hoje
- Dependência de mocks em partes da experiência
- Inconsistências de contrato com backend
- Ausência de testes de UI

⏱ **Estimativa:** 2 a 3 semanas

---

## 🤖 Machine Learning (Pessoa 3)

### 📌 Responsabilidades
- Transformar `ml_project_final.py` (estilo notebook) em serviço de produção:
  - FastAPI ou Flask
  - Estrutura organizada

- Padronizar pipeline:
  - Pré-processamento
  - Carregamento de artefatos (`.pkl`)
  - Inferência
  - Validação de entrada

- Expor endpoint `/predict` estável:
  - Retorno com:
    - Classe
    - Probabilidade
    - Metadados úteis

- Versionar artefatos do modelo

- Documentar:
  - Processo de treino/re-treino

- Preparar métricas para apresentação:
  - Acurácia
  - Precisão
  - Recall
  - F1-score
  - Dataset
  - Arquitetura

### ⚠️ Faltas principais hoje
- Serviço ML ainda experimental
- Sem integração formal com backend
- Sem rotina de versionamento/operação

⏱ **Estimativa:** 2 a 3,5 semanas

---

## 🔗 Dependências entre as frentes

- **ML → Back**
  - Definição final do contrato `/predict`
  - JSON de entrada/saída

- **Back → Front**
  - Endpoints finais
  - Tratamento de erros padronizado

- **Front ↔ Back**
  - Homologação ponta a ponta:
    - Auth
    - Moods
    - Recomendações
    - Chat

---

## 🗓️ Sequência recomendada (paralelo inteligente)

### 🟢 Semana 1
- ML define API (`/predict`)
- Back cria integração base
- Front remove mocks e prepara consumo real

---

### 🟡 Semana 2
- Estabilização ponta a ponta:
  - Predict
  - Chat
  - Summaries

- Correções de contrato

---

### 🔵 Semana 3
- Testes
- Documentação
- Auditoria e logs
- Preparação da demo

---

### ⚪ Semana 4 (buffer)
- Polimento final
- Mitigação de riscos

---

Grande pendência estrutural: ML em produção + qualidade (testes/documentação/observabilidade).