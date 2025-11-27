# 📊 Projeto Final: Mineração de Dados Aplicada a Risco de Crédito (Mineral)

## Integrantes
Anna Beatriz de Oliveira 

Leticia Monteiro Feitosa

Luis Gustavo Oliveira

## Introdução

Este projeto de **Mineração de Dados (Data Mining)** foi desenvolvido no contexto do curso de Multiplatform Software Development da FATEC Praia Grande, no sexto semestre, e aborda o desafio real de risco de crédito da companhia Mineral. O modelo de crédito desatualizado da empresa está concedendo cartões a um alto número de maus pagadores (`ALVO_MAU = 1`), o que gera problemas financeiros.

O objetivo principal é mitigar esse risco através de uma análise e modelagem preditiva.

## Objetivos do Projeto

1.  Realizar uma **Análise de Dados Exploratória (EDA)** completa para identificar padrões que diferenciem bons (`ALVO_MAU = 0`) de maus pagadores (`ALVO_MAU = 1`).
2.  Construir e avaliar um **Algoritmo de Machine Learning de Classificação** que seja eficaz em **reduzir Falsos Negativos** (identificar corretamente maus pagadores).

## Análise de Dados Exploratória (EDA) - Resultados Chave

A EDA focou em responder às questões centrais do risco de crédito:

| Feature | Relação com o Risco (ALVO_MAU) | Detalhes |
| :--- | :--- | :--- |
| **Sexo** | Clientes **Masculinos (M)** apresentaram uma taxa de mau pagador ligeiramente superior (27.33%) em comparação com o Feminino (25.29%). | |
| **Estado de Residência** | Diferença geográfica clara. O **DF** (30.86%) e **AL** (30.47%) registraram o maior risco, enquanto **SC** (18.41%) registrou o menor. | |
| **Tipo de Residência** | Nos códigos **3.0** e **4.0**, a **mediana de renda dos Bons Pagadores é visivelmente mais alta** que a dos Maus Pagadores, sendo um fator diferenciador. | |
| **Renda Pessoal Mensal** | A renda, isoladamente, **não é um bom fator de separação visual** do risco, pois a distribuição de Bons e Maus Pagadores é similar. | No modelo ML, a Renda se mostrou a feature mais importante (39.96%), indicando que o algoritmo encontrou padrões complexos. |
| **Idade** | **Maus Pagadores (1)** possuem uma **mediana de idade ligeiramente inferior** à dos Bons Pagadores (0). | A Idade foi a segunda feature mais importante para o modelo ML (31.90%). |
| **Nível Educacional** | Considerada irrelevante, pois quase todos os registros estavam codificados com o mesmo valor (`0`). | |

## Modelagem e Conclusão de ML

### 1. Desafio de Modelagem

O principal desafio foi o **desbalanceamento de classes**, onde a classe de interesse (`ALVO_MAU = 1`) é minoritária. O modelo deve priorizar o **Recall** para a Classe 1, minimizando o risco de conceder crédito a um cliente que se tornará inadimplente (Falso Negativo).

### 2. Algoritmos e Performance

| Modelo | Métrica Prioritária (Recall - Classe 1) | Acurácia Geral | Falsos Negativos |
| :--- | :--- | :--- | :--- |
| **Random Forest (Base)** | 0.16 (16%) | 68.71% | 3305 |
| **Regressão Logística (Final)** | **0.57 (57%)** | 55.00% | 1682 |

### 3. Conclusão Final

O modelo mais adequado para a companhia Mineral é a **Regressão Logística com pesos balanceados (`class_weight='balanced'`)**.

* Embora a acurácia geral seja menor, o aumento do **Recall para 57%** representa uma melhoria substancial na capacidade de **identificar e rejeitar clientes de alto risco**, mitigando as perdas financeiras (o Falso Negativo foi reduzido de 3305 para 1682).
* As features **Renda Pessoal Mensal** e **Idade** foram as mais importantes para a classificação.

## Tecnologias Utilizadas

* Python
* Pandas (manipulação de dados)
* Numpy (suporte numérico)
* Matplotlib e Seaborn (visualização de dados)
* Scikit-learn (modelagem ML: Random Forest, Regressão Logística, `train_test_split`)
* Imbalanced-learn (`SMOTE` para balanceamento)
