# Requisitos do Projeto MoodUp

## 1. Cronograma de Entregas

### Funcionalidades obrigatórias do sistema
- Tela de login com recuperação de senha :contentReference[oaicite:0]{index=0}
- Telas cadastrais com CRUID e validações (CPF, CEP, campos obrigatórios) :contentReference[oaicite:1]{index=1}
- Processos de movimentação com validação e navegação entre telas :contentReference[oaicite:2]{index=2}
- Relatórios e gráficos de gestão :contentReference[oaicite:3]{index=3}
- Logs de auditoria e conformidade com LGPD :contentReference[oaicite:4]{index=4}

### Requisitos técnicos
- Organização do código e auditoria :contentReference[oaicite:5]{index=5}
- Banco de dados estruturado com tabelas e relacionamentos :contentReference[oaicite:6]{index=6}
- Sistema funcional completo para apresentação final :contentReference[oaicite:7]{index=7}

---

## 2. Requisitos de Machine Learning

### Arquitetura obrigatória
- Camada de Machine Learning em Python :contentReference[oaicite:8]{index=8}
- API REST (Flask ou FastAPI) para servir o modelo :contentReference[oaicite:9]{index=9}
- Separação de responsabilidades entre ML e backend :contentReference[oaicite:10]{index=10}

---

### Pipeline de dados
O sistema deve conter:

- Coleta e carregamento de dados (CSV ou externos) :contentReference[oaicite:11]{index=11}
- Pré-processamento:
  - limpeza de dados
  - tratamento de valores faltantes
  - transformação de variáveis
  - normalização/padronização :contentReference[oaicite:12]{index=12}

---

### Análise exploratória (EDA)
- Histogramas
- Boxplots
- Heatmap de correlação :contentReference[oaicite:13]{index=13}

---

### Treinamento do modelo
- Separação treino/teste (80/20) :contentReference[oaicite:14]{index=14}
- Treinamento de modelo (classificação/regressão/etc) :contentReference[oaicite:15]{index=15}
- Predição com dados novos :contentReference[oaicite:16]{index=16}

---

### Avaliação do modelo
- Métricas como:
  - Acurácia
  - Precisão
  - Recall
  - F1-score
  - MSE / RMSE :contentReference[oaicite:17]{index=17}

---

### Persistência
- Salvar modelo (.pkl)
- Salvar scaler
- Reutilizar modelo sem retreinamento :contentReference[oaicite:18]{index=18}

---

### API de integração
- Endpoint POST /predict :contentReference[oaicite:19]{index=19}
- Entrada JSON
- Saída com predição e probabilidade :contentReference[oaicite:20]{index=20}

---

### Entregáveis obrigatórios
- Código Python estruturado (ML)
- API funcional
- Dataset utilizado
- Modelo treinado salvo :contentReference[oaicite:21]{index=21}

---

### Apresentação
Deve conter:
- Problema
- Dataset
- Pipeline ML
- Métricas
- Arquitetura
- Demonstração prática :contentReference[oaicite:22]{index=22}