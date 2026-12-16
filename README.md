# 📊 Análise Exploratória de Dados — Vendas

Projeto de análise exploratória de dados desenvolvido com **Python, Pandas e Matplotlib**, com o objetivo de investigar o desempenho comercial, identificar padrões de vendas e compreender o comportamento de clientes e produtos.

## 🎯 Objetivo

Analisar os dados históricos de vendas para identificar oportunidades de negócio, padrões temporais, desempenho de produtos, mercados relevantes e concentração de faturamento por cliente.

## 📁 Base de dados

- **Arquivo:** `sales_data_sample.csv`
- **Registros:** 2.823
- **Colunas:** 25
- **Período analisado:** janeiro de 2003 a maio de 2005
- **Moeda:** dólar americano (US$)

A base é carregada diretamente de um repositório público durante a execução do notebook.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## 🔎 Etapas da análise

1. Carregamento e inspeção dos dados.
2. Verificação de tipos de dados, valores ausentes e duplicidades.
3. Análise dos indicadores gerais de vendas.
4. Desempenho das linhas e dos produtos.
5. Análise geográfica do faturamento.
6. Evolução mensal das vendas e investigação de sazonalidade.
7. Comparação do desempenho dos produtos em novembro de 2003 e 2004.
8. Análise de frequência de compras e ticket médio dos clientes.
9. Segmentação de clientes.
10. Análise de concentração de faturamento e Pareto.

## 📈 Principais resultados

- **Faturamento total:** US$ 10.032.628,85.
- **Pedidos únicos:** 307.
- **Unidades vendidas:** 99.067.
- **Principal mercado:** Estados Unidos, com aproximadamente US$ 3,63 milhões em faturamento.
- **Principal linha de produtos:** Classic Cars, com aproximadamente US$ 3,92 milhões.
- **Destaque temporal:** novembro apresentou o maior faturamento nos anos completos de 2003 e 2004.
- **Clientes estratégicos:** 23 clientes classificados como de alto valor e frequência representam 47,24% do faturamento.
- **Análise de Pareto:** 57 dos 92 clientes concentram aproximadamente 80% da receita.

## 📊 Visualização dos resultados

### Evolução mensal do faturamento

O gráfico apresenta a evolução do faturamento ao longo do período analisado, destacando os picos observados em novembro de 2003 e novembro de 2004.

![Evolução mensal do faturamento](imagens/evolucao_mensal_faturamento.png)

### Faturamento por linha de produto

Classic Cars lidera o faturamento, seguida por Vintage Cars e Motorcycles.

![Faturamento por linha de produto](imagens/faturamento_por_linha_produto.png)

### Faturamento por país

Os Estados Unidos lideram o faturamento, seguidos por Espanha e França, indicando a relevância desses mercados para o resultado comercial.

![Faturamento por país](imagens/faturamento_por_pais.png)

### Comparação mensal do faturamento por ano

A comparação evidencia as variações mensais entre 2003, 2004 e 2005. Novembro se destaca nos dois anos completos, enquanto 2005 apresenta dados somente até maio.

![Comparação mensal do faturamento por ano](imagens/comparacao_mensal_faturamento.png)

### Faturamento por status dos pedidos

Os pedidos com status Shipped concentram a maior parte do faturamento registrado na base. Os demais status merecem acompanhamento para compreender o andamento das operações.

![Faturamento por status dos pedidos](imagens/faturamento_por_status.png)

### Concentração de faturamento por cliente

A análise de concentração revelou que os cinco maiores clientes representam 21,39% do faturamento total, enquanto os dez maiores concentram 29,45%. Ao ampliar a análise para os vinte principais clientes, a participação acumulada chega a 43,61%.

O Euro Shopping Channel é o principal cliente, responsável por 9,09% da receita. Apesar da relevância dos maiores compradores, os demais clientes representam 56,39% do faturamento, demonstrando que a receita está distribuída entre diferentes participantes da carteira.
### Segmentação de clientes e contribuição financeira

A segmentação identificou três perfis de clientes: regulares, de alto valor e frequência, e de alto ticket médio.

O grupo de alto valor e frequência reúne 23 clientes e representa 47,24% do faturamento total, sendo o segmento de maior contribuição financeira. Os clientes regulares correspondem a 59 participantes e geram 43,53% da receita, enquanto os 10 clientes de alto ticket médio representam 9,23%.

O maior ticket médio pertence ao grupo de alto ticket, com US$ 46.289,78 por pedido.

### Análise de Pareto e concentração de clientes

A análise de Pareto identificou que **57 dos 92 clientes (61,96%) são responsáveis por 80,07% do faturamento total**. Os outros 35 clientes representam os 19,93% restantes.

Além disso, os 20 maiores clientes concentram 43,61% da receita, e o Euro Shopping Channel lidera individualmente, com participação de 9,09%.

Esses resultados evidenciam a importância dos principais clientes para o desempenho comercial e reforçam a necessidade de estratégias de retenção, fidelização e acompanhamento da carteira.

**Insight de negócio:** a empresa deve priorizar a retenção dos clientes de alto valor e frequência, sem deixar de desenvolver estratégias para estimular a evolução dos clientes regulares e ampliar sua contribuição financeira.

**Insight de negócio:** manter o relacionamento com os clientes estratégicos e desenvolver ações de fidelização e crescimento para os demais clientes pode contribuir para a estabilidade e expansão do faturamento.
## 💡 Insights de negócio

A análise identificou oportunidades e pontos de atenção:

- Fortalecer o relacionamento com clientes de alto valor e frequência.
- Desenvolver estratégias para incentivar a recompra dos clientes regulares.
- Investigar o crescimento das linhas Planes, Motorcycles e Vintage Cars.
- Acompanhar as oscilações de faturamento dos produtos da linha Classic Cars.
- Considerar o desempenho de novembro no planejamento comercial, investigando a possível sazonalidade.

## ⚠️ Limitações da análise

- O ano de 2005 possui dados somente até maio.
- A comparação específica de crescimento e queda dos produtos considera novembro de 2003 e novembro de 2004.
- A segmentação utiliza critérios exploratórios baseados nos quartis da própria amostra.
- Os padrões temporais observados não comprovam sazonalidade de longo prazo, pois há apenas dois anos completos disponíveis.

## ▶️ Como executar o projeto

1. Acesse o notebook `analise_vendas_notebook_revisado.ipynb`.
2. Abra o arquivo no [Google Colab](https://colab.research.google.com/).
3. Execute as células em ordem, utilizando a opção **Ambiente de execução → Executar tudo**.

As bibliotecas utilizadas são:

```bash
pip install pandas matplotlib
```

A base de dados é carregada diretamente pelo código do notebook, portanto é necessário ter conexão com a internet durante a execução.

## 📂 Estrutura do repositório

```text
analise-exploratoria-de-vendas/
│
├── imagens/
│   ├── comparacao_mensal_faturamento.png
│   ├── evolucao_mensal_faturamento.png
│   ├── faturamento_por_linha_produto.png
│   ├── faturamento_por_pais.png
│   └── faturamento_por_status.png
│
├── analise_vendas_notebook_revisado.ipynb
└── README.md
```

## 👩‍💻 Autora

**KAroll08pm**

Projeto desenvolvido para estudo e construção de portfólio na área de Análise de Dados.

---

*Este projeto demonstra a aplicação de técnicas de análise exploratória de dados para transformar informações comerciais em insights que podem apoiar decisões de negócio.*
