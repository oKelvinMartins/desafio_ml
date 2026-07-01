

# 🏥 Previsão de Custos de Seguro de Saúde (Medical Insurance Cost Prediction)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Model-lightgrey)

## 📖 Sobre o Projeto
Este projeto tem como objetivo realizar a **previsão de custos médicos de seguros de saúde** utilizando técnicas de Machine Learning. Através de um conjunto de dados contendo o perfil de vários beneficiários, foi desenvolvido um modelo de **Regressão Linear** capaz de estimar o valor individual faturado pelo plano de saúde (em dólares). 

O projeto faz parte do meu portfólio de Ciência de Dados, focando nas etapas práticas de manipulação de dados, Análise Exploratória (EDA), formulação de hipóteses e modelagem estatística.

---

## 📊 Dicionário de Dados
O conjunto de dados (`insurance.csv`) possui as seguintes variáveis:

* **`age`**: Idade do beneficiário principal.
* **`sex`**: Género do contratante de seguro (feminino / masculino).
* **`bmi`** (IMC): Índice de massa corporal, indicando a relação entre altura e peso do indivíduo (idealmente entre 18,5 e 24,9).
* **`children`**: Número de filhos cobertos pelo plano de saúde / Número de dependentes.
* **`smoker`**: Indica se o beneficiário é fumador (yes / no).
* **`region`**: Área residencial do beneficiário nos EUA (nordeste, sudeste, sudoeste, noroeste).
* **`charges`** *(Variável Alvo)*: Custos médicos individuais faturados pelo plano de saúde.

---

## 🛠️ Etapas do Projeto
O desenvolvimento da solução seguiu os seguintes passos:

1. **Importação e Exploração Inicial**: Carregamento dos dados e visualização das primeiras amostras.
2. **Análise de Valores Em Falta (NaN)**: Verificação da integridade da base de dados (não houve presença de valores nulos).
3. **Pré-Processamento**: Conversão das variáveis categóricas de texto (`sex`, `smoker`, `region`) em variáveis numéricas usando `LabelEncoder` do Scikit-Learn.
4. **Análise Exploratória de Dados (EDA)**: Geração de gráficos (como *Boxplots*) para entender a distribuição dos dados, formulação de hipóteses (ex: fumadores e pessoas com idade avançada geram custos maiores) e análise de *outliers*.
5. **Modelagem**: Aplicação do algoritmo de **XGBOOST** ,**Random Forest** e **CATBOOST**  para prever o custo (`charges`).
6. **Avaliação do Modelo**: Avaliação da performance através de métricas de erro como **MAE** (Erro Médio Absoluto), **MSE** (Erro Quadrático Médio) e **RMSE** (Raiz do Erro Quadrático Médio).

---

## 💻 Tecnologias Utilizadas
* **Linguagem**: Python
* **Bibliotecas**: 
  * `pandas`: Manipulação e análise de dados.
  * `seaborn` / `matplotlib`: Visualização de dados.
  * `scikit-learn`: Pré-processamento (LabelEncoder), construção do modelo (Linear Regression) e métricas de avaliação.

---

## 🚀 Como Executar o Projeto

1. Clona este repositório para a tua máquina local: 
```bash
   git clone https://github.com/oKelvinMartins/desafio_ml.git

2. Instala as dependências necessárias: 

Bash pip install pandas seaborn scikit-learn jupyter xgboost catboost  

3. Inicia o Jupyter Notebook: 
Bash jupyter notebook 

4. Abre o ficheiro desafio.ipynb e executa as células sequencialmente. 

👨‍💻 Autor
Desenvolvido Kelvin Martins.

Fica à vontade para te conectares comigo através das minhas redes profissionais:

LinkedIn https://www.linkedin.com/in/kelvinmartins/ 




