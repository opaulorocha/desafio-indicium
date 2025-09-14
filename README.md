# Desafio Indicium - Análise de Dados e Machine Learning

### Autor: Paulo Rocha

---

## **Visão Geral do Projeto**

Este projeto é uma resolução para o desafio de Análise de Dados e Machine Learning proposto pela Indicium. O objetivo principal foi analisar um conjunto de dados de filmes do IMDB para prever a nota de um filme específico, além de extrair insights e responder a perguntas de negócio.

A análise foi dividida em três etapas principais:
1.  **Limpeza e Pré-processamento dos Dados:** As colunas foram tratadas para garantir a qualidade dos dados, corrigindo tipos, preenchendo valores ausentes e criando uma nova variável (log_Gross) para melhorar a performance do modelo.
2.  **Análise Exploratória de Dados (EDA):** A distribuição das variáveis e as relações entre elas foram visualizadas através de gráficos, revelando padrões importantes sobre a bilheteria, nota do IMDB, gêneros e diretores.
3.  **Modelagem de Machine Learning:** Foi construído um modelo de regressão para prever a nota dos filmes com base em seus atributos. A performance do modelo foi validada com a métrica RMSE.

---

## **Resultados e Conclusões**

As principais descobertas e respostas às perguntas do desafio estão documentadas no notebook `eda_model.ipynb`. Em resumo, as conclusões mais relevantes incluem:

* **Recomendação de Filme:** O Poderoso Chefão (nota 9.2).
* **Fatores de Faturamento:** O número de votos é o principal indicador de faturamento, superando a nota do IMDB.
* **Análise da Coluna Overview:** É possível inferir o gênero do filme a partir da sua descrição usando técnicas de **processamento **.
* **Previsão para 'The Shawshank Redemption':** A nota prevista pelo modelo para o filme é **8.74**.

---

## **Como Executar o Projeto**

Para replicar a análise e os resultados, siga os passos abaixo:

1.  **Clone o Repositório:**
    ```bash
    git clone https://github.com/opaulorocha/desafio-indicium
    ```


2.  **Instale as Dependências:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Execute o Notebook:**
    Abra o arquivo `eda_model.ipynb` em um ambiente como o Jupyter Notebook e execute todas as células.

---

### **Arquivos do Repositório**

* `eda_model.ipynb`: Notebook principal com todas as análises, códigos e conclusões.
* `desafio_indicium_imdb.csv`: O dataset original.
* `imdb_model.pkl`: O modelo de Machine Learning treinado.
* `ohe_encoder.pkl`: O codificador OneHotEncoder treinado para as variáveis categóricas.
* `requirements.txt`: Lista de pacotes e suas versões.

* `README.md`: Este arquivo.
