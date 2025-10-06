# README - Análise de Vendas 2023

Este projeto simula e analisa um conjunto de dados de vendas realizadas no ano de 2023. Ele está dividido em três partes principais:

## Parte 1: Preparação e Limpeza dos Dados

* Geração de um dataset fictício (`vendas.csv`) com colunas: **ID, Data, Produto, Categoria, Quantidade e Preço**.
* Limpeza do dataset (`data_clean.csv`), incluindo:

  * Tratamento de valores faltantes.
  * Remoção de duplicatas.
  * Conversão de tipos de dados.

## Parte 2: Análise Exploratória

* Criação de métricas de vendas: **Total de Vendas (Quantidade * Preço)** por produto.
* Identificação do produto mais vendido em faturamento (**Tênis**, R$ 126.735,06).
* Tendência mensal de faturamento: maior receita em **abril de 2023** (R$ 115.657,19).
* Criação de visualizações para análise de sazonalidade.

## Parte 3: Consultas SQL

* Consultas para calcular faturamento total por produto.
* Identificação dos produtos com menor volume de vendas em determinado período (exemplo: junho/2024).
* Arquivo com consultas: `consultas_sql.sql`.

## Parte 4: Relatório de Insights

* Documento final (`relatorio_insights.md` ou `.pdf`) com principais achados e recomendações:

  * **Marketing direcionado** para produtos de maior sucesso.
  * **Análise de sazonalidade** para repetir boas práticas em meses de baixa.
  * **Gestão de estoque** mais precisa, priorizando produtos de alta saída.

---

### Estrutura dos Arquivos

* `vendas.csv` → Dataset original.
* `data_clean.csv` → Dataset limpo.
* `Teste.ipynb` → Código em Python usado na simulação, limpeza e análise.
* `consultas_sql.sql` → Consultas SQL.
* `relatorio_insights.md` → Relatório interpretativo.

---

### Tecnologias Utilizadas

* **Python (Pandas, NumPy, Matplotlib, Seaborn)**
* **SQL**
* **Jupyter Notebook**
