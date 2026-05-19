# Análise e Agrupamento do Censo Imobiliário

Este projeto aplica técnicas de Ciência de Dados para analisar, limpar e agrupar dados do censo imobiliário. O objetivo principal é identificar padrões socioeconômicos e demográficos regionais utilizando o algoritmo de Machine Learning **K-Means**.

---

## Funcionalidades do Projeto

* **Limpeza de Dados:** Tratamento de valores nulos por meio de inputação pela mediana.
* **Engenharia de Recursos (Feature Engineering):** Aplicação de transformação logarítmica (`np.log1p`) para mitigar o efeito de outliers e assimetria de cauda longa.
* **Padronização:** Ajuste de escala das variáveis utilizando `StandardScaler` para garantir um cálculo justo da Distância Euclidiana.
* **Clustering (Agrupamento):** Divisão dos blocos de bairros em clusters lógicos e interpretáveis usando o algoritmo **K-Means**.

---

## Tecnologias Utilizadas

* **Python 3.x**
* **Pandas** e **NumPy** (Manipulação e tratamento dos dados)
* **Scikit-Learn** (Pré-processamento e Machine Learning)
* **Matplotlib** e **Seaborn** (Visualização de dados e gráficos)

---

## Principais Insights Obtidos

A análise dividiu o estado da Califórnia em perfis bem definidos:
1. **Zonas de Elite / Litoral:** Regiões com altíssimo valor imobiliário e forte concentração de renda.
2. **Polos de Expansão / Classe Média:** Bairros mais novos, com grande densidade populacional e número de cômodos elevado.
3. **Interior Agrícola / Vulnerabilidade:** Áreas afastadas da costa com menor renda média e menor valor.

---
