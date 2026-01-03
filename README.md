# IA Aumentada: Prevendo Atrasos de Voos ✈️

Este projeto tem como objetivo explorar e prever atrasos de voos a partir de dados históricos, passando por todo o ciclo de um problema de **Machine Learning aplicado**: desde a análise exploratória (EDA), seleção e preparo de variáveis, modelagem, avaliação e **comparação de modelos preditivos**.

> Este trabalho foi desenvolvido como parte de um curso da **Alura**, com foco em análise de dados e aprendizado de máquina aplicado ao contexto de aviação.

---

## 🧠 Ideia do Projeto

No dia a dia da aviação, atrasos geram impactos operacionais, financeiros e na experiência do passageiro. A proposta deste estudo é responder à pergunta:

> _“Com base em características de um voo, conseguimos estimar a probabilidade ou magnitude de atraso?”_

Para isso, seguimos um fluxo estruturado:

1. **EDA (Exploratory Data Analysis)** – entendimento do contexto e comportamento dos atrasos  
2. **Preparação dos dados** – tratamento de nulos, criação de variáveis e encoding  
3. **Modelagem** – treinamento de diferentes algoritmos supervisonados  
4. **Avaliação** – comparação de métricas e interpretação dos resultados

---

## EDA — Exploração e Entendimento dos Dados

Nesta etapa investigamos o conjunto de dados buscando padrões importantes. Entre os pontos analisados:

- Distribuição geral dos atrasos
- Diferenças por:
  - companhia aérea
  - aeroporto de origem / destino
  - horário e dia da semana
  - distância do voo
- Identificação de outliers e tendências sazonais

> Aqui o foco foi transformar curiosidade em hipóteses — por exemplo: “voos noturnos atrasam mais?”, “certas rotas são mais críticas?”.

Também revisamos conceitos importantes como:

- **Variáveis categóricas vs numéricas**
- **Leakage** (evitar usar informações que não estariam disponíveis antes do voo)
- **Correlação entre variáveis**
- **Distribuição assimétrica** e impacto nas métricas

---

## ⚙️ Preparação e Engenharia de Atributos

Algumas etapas chave do pré‑processamento:

- Padronização de colunas e tratamento de valores ausentes
- Criação de features derivadas, como:
  - período do dia (manhã/tarde/noite)
  - rotas resumidas
  - indicadores binários
- Codificação de variáveis categóricas (**One‑Hot Encoding**)
- Separação entre **dados de treino e teste**

---

## 🤖 Modelagem e Avaliação

Treinamos e avaliamos diferentes modelos, por exemplo:

- **Dummy Regressor / Classifier** (baseline)
- **Random Forest**
- Outros modelos supervisionados para comparação

As métricas principais utilizadas incluem:

- **MAE (Mean Absolute Error)** – erro médio absoluto  
- **RMSE (Root Mean Squared Error)** – penaliza mais grandes erros  
- **R² / Acurácia (dependendo do tipo de tarefa)**  

> O baseline teve papel didático importante: ele mostra se o modelo “de verdade” realmente melhora o resultado.

---

## 🆚 Comparação de Modelos

Na etapa final, consolidamos os resultados para responder:

> _“Qual modelo apresenta melhor equilíbrio entre desempenho e interpretabilidade?”_

Foram comparados:

- desempenho médio nas métricas
- variação via validação cruzada
- overfitting vs generalização
- importância das variáveis (quando aplicável)

Essa visão ajuda a entender **por que um modelo é mais adequado**, e não apenas “qual tem o maior score”.

---

## Estrutura do Projeto

Os principais notebooks estão organizados por etapa do fluxo analítico:

```
/eda.ipynb          → análise exploratória
/modelo.ipynb       → preparação e modelagem
/comparacao.ipynb   → comparação das métricas entre modelos
/main.ipynb         → pipeline geral / experimento completo
```

## 📚 Créditos

Projeto desenvolvido como parte de um curso da **Alura** sobre inteligência artificial aplicada e previsão de atrasos de voos.


