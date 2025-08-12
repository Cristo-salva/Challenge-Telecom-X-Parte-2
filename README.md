# 📊 Análise e Previsão de Evasão de Clientes (Churn Prediction)

![Status do Projeto](https://img.shields.io/badge/status-concluído-green)
![Linguagem](https://img.shields.io/badge/python-3.9+-blue)
![Licença](https://img.shields.io/badge/licença-MIT-lightgrey)

## 📖 Índice

1.  [Visão Geral](#-visão-geral)
2.  [Tecnologias Utilizadas](#-tecnologias-utilizadas)
3.  [Metodologia](#-metodologia)
4.  [Resultados](#-resultados)
5.  [Estratégias de Retenção Sugeridas](#-estratégias-de-retenção-sugeridas)
6.  [Como Executar o Projeto](#-como-executar-o-projeto)
7.  [Estrutura do Projeto](#-estrutura-do-projeto)
8.  [Autor](#-autor)

## 🎯 Visão Geral

Este projeto foca na análise dos fatores que levam à evasão de clientes (*churn*) em uma empresa de telecomunicações. O objetivo principal é construir e avaliar modelos de *machine learning* capazes de prever clientes com alta probabilidade de cancelar seus serviços. A partir dessa previsão, a empresa pode implementar ações de retenção proativas e direcionadas, otimizando recursos e reduzindo a perda de receita.

O conjunto de dados utilizado contém informações demográficas, detalhes dos serviços contratados, dados de faturamento e o status de *churn* de cada cliente.

## 🛠️ Tecnologias Utilizadas

* **Python 3.9+**
* **Pandas:** Para manipulação e análise de dados.
* **Matplotlib & Seaborn:** Para visualização de dados.
* **Scikit-learn:** Para pré-processamento, modelagem e avaliação de métricas.
* **Imbalanced-learn:** Para tratamento de dados desbalanceados (SMOTE).
* **Jupyter Notebook:** Como ambiente de desenvolvimento e apresentação da análise.

## 🔬 Metodologia

O projeto foi estruturado nas seguintes etapas:

1.  **Análise Exploratória de Dados (EDA):**
    * Análise da proporção de *churn* para identificar o desbalanceamento de classes.
    * Visualização da matriz de correlação (`heatmap`) para entender a relação entre as variáveis.
    * Análise univariada e bivariada para investigar o impacto de variáveis-chave (como tempo de contrato, serviço de internet e gasto mensal) na taxa de evasão.

2.  **Pré-processamento de Dados:**
    * Remoção de colunas irrelevantes (`customerID`).
    * Codificação de variáveis categóricas para formato numérico (`One-Hot Encoding`).
    * Padronização das features numéricas (`StandardScaler`) para adequar os dados a modelos sensíveis à escala.
    * Aplicação da técnica **SMOTE** (*Synthetic Minority Over-sampling Technique*) no conjunto de treino para corrigir o desbalanceamento da variável alvo (`Churn`).

3.  **Modelagem Preditiva:**
    * Divisão dos dados em conjuntos de **treino (80%)** e **teste (20%)**.
    * Treinamento de dois modelos de classificação:
        * **Regressão Logística:** Um modelo linear robusto e interpretável.
        * **Random Forest:** Um modelo de conjunto (*ensemble*) baseado em árvores de decisão, conhecido por sua alta performance.

4.  **Avaliação dos Modelos:**
    * Análise de métricas como Acurácia, Precisão, Recall e F1-Score.
    * Visualização da Matriz de Confusão para avaliar os tipos de erro de cada modelo.
    * Análise da importância das features (*feature importance*) gerada pelo Random Forest para identificar os principais preditores de *churn*.

## 📈 Resultados

### Performance dos Modelos

Os modelos foram avaliados no conjunto de teste, e o Random Forest apresentou um desempenho superior em todas as métricas, sendo mais eficaz para identificar corretamente os clientes que irão evadir (maior Recall).

| Métrica             | Regressão Logística | Random Forest |
| :------------------ | :-----------------: | :-----------: |
| **Acurácia** | 0.845               |**0.864**|
| **Precisão** | 0.844               |**0.858**|
| **Recall**   | 0.845               |**0.871**|
| **F1-Score** | 0.845               |**0.865**|


### Principais Fatores de Churn

A análise de importância das variáveis indicou os seguintes fatores como os mais influentes na previsão de evasão:

* **Tipo de Contrato:** Contratos do tipo "Mês a Mês" têm uma taxa de *churn* significativamente maior.
* **Tempo de Contrato (Tenure):** Clientes com menor tempo de serviço são mais propensos a evadir.
* **Serviço de Internet:** Clientes com "Fibra Ótica" apresentam maior evasão, o que pode indicar problemas de qualidade, preço ou forte concorrência.
* **Método de Pagamento:** "Cheque Eletrônico" está associado a uma maior taxa de *churn*.

## 💡 Estratégias de Retenção Sugeridas

Com base nos resultados, as seguintes ações podem ser consideradas:

1.  **Incentivos para Contratos de Longo Prazo:** Oferecer descontos ou benefícios para clientes que migrarem de contratos mensais para anuais ou bianuais.
2.  **Programas de Fidelidade:** Criar programas que recompensem clientes com maior tempo de contrato.
3.  **Análise do Serviço de Fibra Ótica:** Investigar as causas da alta evasão neste segmento (qualidade, suporte, preço) e implementar melhorias.
4.  **Facilitar Métodos de Pagamento:** Incentivar a adesão a métodos de pagamento automáticos, como débito em conta ou cartão de crédito, que estão associados a menor *churn*.

👤 Autor:
Ediney Magalhães
