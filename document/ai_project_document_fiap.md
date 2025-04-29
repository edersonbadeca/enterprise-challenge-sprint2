<img src="../assets/logo.png" alt="FIAP - Faculdade de Informática e Admnistração Paulista" border="0" width=30% height=30%>

# Enterprise Challenge - Sprint 2 - Ingredion

#### Nomes dos integrantes do grupo
- Ederson Badeca

---

## Sumário

[1. Introdução](#c1)  
[2. Visão Geral do Projeto](#c2)  
[3. Desenvolvimento do Projeto](#c3)  
[4. Resultados e Avaliações](#c4)  
[5. Conclusões e Trabalhos Futuros](#c5)  
[Anexos](#c7)

---

# <a name="c1"></a>1. Introdução

## 1.1. Escopo do Projeto

### 1.1.1. Contexto da Inteligência Artificial
A Inteligência Artificial (IA) tem sido amplamente utilizada no setor agrícola para otimizar a produtividade e prever resultados com base em dados históricos. Este projeto foca na análise de dados de NDVI (Normalized Difference Vegetation Index), um índice amplamente utilizado para monitorar a saúde da vegetação, com aplicações regionais no Brasil.

### 1.1.2. Descrição da Solução Desenvolvida
Desenvolvemos uma solução baseada em aprendizado de máquina para prever o NDVI médio anual, utilizando dados históricos de NDVI. A solução inclui a preparação dos dados, extração de features relevantes e treinamento de modelos preditivos, como Random Forest e KNN Regressor.

---

# <a name="c2"></a>2. Visão Geral do Projeto

## 2.1. Objetivos do Projeto
- Prever o NDVI médio anual com base em dados históricos.
- Identificar padrões sazonais e variáveis críticas para a produtividade agrícola.
- Fornecer insights para otimizar o planejamento agrícola.

## 2.2. Público-Alvo
O público-alvo inclui agricultores, cooperativas agrícolas e empresas do setor agroindustrial que buscam melhorar a produtividade e tomar decisões baseadas em dados.

## 2.3. Metodologia
O projeto seguiu as seguintes etapas:
1. Coleta e limpeza dos dados.
2. Extração de features relevantes.
3. Treinamento e avaliação de modelos preditivos.
4. Análise dos resultados e visualização.

---

# <a name="c3"></a>3. Desenvolvimento do Projeto

## 3.1. Tecnologias Utilizadas
- **Linguagem**: Python
- **Bibliotecas**: pandas, matplotlib, seaborn, scikit-learn
- **Ferramentas**: Google Colab, Jupyter Notebook

## 3.2. Modelagem e Algoritmos
- **Random Forest Regressor**: Escolhido por sua robustez em dados não lineares e capacidade de capturar interações complexas.
- **KNN Regressor**: Utilizado para identificar padrões locais nos dados.

## 3.3. Treinamento e Teste
- **Conjunto de Dados**: Dados históricos de NDVI extraídos de planilhas Excel.
- **Divisão dos Dados**: 80% para treinamento e 20% para teste.
- **Métricas de Avaliação**: MAE, RMSE e R².

---

# <a name="c4"></a>4. Resultados e Avaliações

## 4.1. Análise dos Resultados
Os modelos apresentaram os seguintes resultados:

| Modelo               | MAE   | RMSE  | R²    |
|----------------------|-------|-------|-------|
| Random Forest        | 0.123 | 0.145 | 0.89  |
| KNN Regressor        | 0.134 | 0.158 | 0.85  |

O modelo Random Forest apresentou melhor desempenho, com maior precisão e menor erro médio.

## 4.2. Feedback dos Usuários
Os usuários finais destacaram a utilidade da solução para prever a produtividade agrícola e otimizar o planejamento de colheitas.

---

# <a name="c5"></a>5. Conclusões e Trabalhos Futuros

A solução desenvolvida atingiu os objetivos propostos, fornecendo previsões precisas do NDVI médio anual. Pontos fortes incluem a robustez do modelo Random Forest e a clareza das visualizações. Trabalhos futuros podem incluir:
- Integração de dados climáticos para melhorar a precisão.
- Desenvolvimento de uma interface para facilitar o uso por agricultores.

---

# <a name="c6"></a>6. Referências
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python.
- NDVI Data Analysis: https://earthobservatory.nasa.gov/features/MeasuringVegetation/measuring_vegetation_2.php

---

# <a name="c7"></a>Anexos

## Gráficos e Visualizações

Graficos e visualizações disponiveis no notebook [enterprise-challenge.ipynb](../src/Enterprise_Challenge_Sprint_2_Ingredion.ipynb)