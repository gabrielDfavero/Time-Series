# Previsão de Produção de Cereais — Brasil

**Autores:** Gabriel Duarte Fávero · Pedro Ernesto Pedreira Bitencourt · Rodrigo Delphino Cavicchioli  
**Data:** Outubro de 2025

---

## 📌 Descrição

Este projeto modela e prevê a **produção anual de cereais (em toneladas) do Brasil**, utilizando dados históricos do Banco Mundial (indicador `AG.PRD.CREL.MT`). Três abordagens de modelagem de séries temporais foram comparadas — Curve Fitting Exponencial, ARIMA e Suavização Exponencial de Holt (SEH) — com o objetivo de selecionar o modelo de melhor desempenho preditivo para a safra de 2024.

---

## 🗂️ Estrutura do Projeto

```
├── Cereais_BR.ipynb   
├── Cereais_BR.csv     
└── README.md
```

---

## 🔄 Fluxo da Análise

```
Coleta de Dados (World Bank API)
        ↓
Análise Exploratória (ACF, PACF, STL)
        ↓
Transformação Box-Cox (estacionariedade)
        ↓
┌────────────────────────┬──────────────────────────────┬───────────────────────────────┐
│  Curve Fitting Expo.   │          ARIMA               │             SEH               │
│  (scipy.optimize)      │  Grid-search (p,d,q 0–3)     │  Holt + BoxCox                │
│  Divisão única         │  TimeSeriesSplit (5 folds,   │  TimeSeriesSplit (5 folds,    │
│  treino/teste          │  treino crescente ~20%/fold) │  treino crescente ~20%/fold)  │
└────────────────────────┴──────────────────────────────┴───────────────────────────────┘
        ↓
Avaliação: MSE · RMSE · MAPE
        ↓
Modelo selecionado: SEH
        ↓
Forecast 2024 (série completa)
```

---

## ⚙️ Metodologia

### 1. Coleta de Dados
Os dados são baixados diretamente da API pública do Banco Mundial em formato CSV/ZIP, sem necessidade de chave de acesso.

### 2. Pré-processamento
- Transformação **Box-Cox** aplicada à série para reduzir heterocedasticidade e induzir estacionariedade.
- Teste **ADF (Augmented Dickey-Fuller)** utilizado para verificar estacionariedade antes e após diferenciação.
- Validação cruzada temporal com **TimeSeriesSplit (5 folds)**: o conjunto de treino cresce ~20% a cada iteração, preservando a ordem cronológica da série e evitando vazamento de dados futuros.

### 3. Modelos Avaliados

| Modelo | Descrição |
|---|---|
| **Curve Fitting Exponencial** | Ajuste de curva exponencial paramétrica via `scipy.optimize.curve_fit`; avaliado em divisão única treino/teste |
| **ARIMA** | Grid-search exaustivo sobre ordens (p, d, q) de 0 a 3 + validação cruzada com TimeSeriesSplit (5 folds, treino crescente) |
| **SEH (Holt)** | Suavização Exponencial de Holt com tendência exponencial + transformação Box-Cox + validação cruzada com TimeSeriesSplit (5 folds, treino crescente) |

### 4. Avaliação
Cada modelo foi avaliado com as métricas:
- **MSE** — Erro Quadrático Médio
- **RMSE** — Raiz do Erro Quadrático Médio
- **MAPE** — Erro Percentual Absoluto Médio

A análise de resíduos (ACF, PACF, ADF) foi conduzida para todos os modelos.

### 5. Modelo Selecionado
O modelo **SEH (Suavização Exponencial de Holt)** com transformação Box-Cox apresentou o melhor equilíbrio entre ajuste e capacidade preditiva, sendo selecionado para a previsão final da produção de 2024.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- `pandas` — manipulação e estruturação da série temporal
- `numpy` — operações numéricas
- `matplotlib` — visualizações
- `statsmodels` — modelos ARIMA, Holt, ACF/PACF, ADF, STL
- `scipy` — transformação Box-Cox e Curve Fitting
- `scikit-learn` — métricas de avaliação e TimeSeriesSplit

---

## ▶️ Como Executar

1. Abra o notebook no **Google Colab** ou em um ambiente Jupyter local.
2. Instale as dependências, se necessário:
   ```bash
   pip install pandas numpy matplotlib statsmodels scipy scikit-learn requests
   ```
3. Execute as células em ordem. A coleta de dados é feita automaticamente via API do Banco Mundial — nenhum arquivo externo precisa ser carregado manualmente.

---

## 📊 Fonte dos Dados

- **Banco Mundial** — [World Bank Open Data](https://data.worldbank.org)
- Indicador: `AG.PRD.CREL.MT` — Produção de cereais (toneladas métricas)
- País: Brasil (`BRA`)
- Cobertura histórica: 1961 em diante
