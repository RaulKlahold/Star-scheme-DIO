# ⭐ Star Schema (Esquema Estrela)
📌 O que é?
O Star Schema é uma abordagem de modelagem de dados amplamente utilizada em Data Warehousing e Business Intelligence (BI). Seu principal objetivo é otimizar consultas analíticas (OLAP) e facilitar a leitura e interpretação dos dados.

## 🌟 Estrutura
A estrutura do Star Schema se assemelha a uma estrela, onde:

No centro está a tabela fato (fact table), que armazena os dados quantitativos (métricas, medidas).

Ao redor estão as tabelas dimensão (dimension tables), que armazenam os atributos descritivos relacionados às medidas (tempo, produto, cliente, etc).


## 📊 Componentes

Tabela Fato:

Contém chaves estrangeiras para cada dimensão.

Armazena medidas (ex: total de vendas, quantidade vendida).

Ex: fato_vendas(id_tempo, id_produto, id_cliente, total_vendas, qtd_itens)

Tabelas Dimensão:

Contêm atributos textuais e descritivos.

Ex: dim_tempo(id_tempo, data, mês, ano)

## ✅ Vantagens

Simples e fácil de entender.

Excelente desempenho em consultas analíticas.

Ideal para ferramentas de BI e OLAP.

## ⚠️ Limitações

Não é ideal para ambientes altamente normalizados.

Pode ter redundância de dados nas dimensões.

Menos eficiente para operações de escrita frequentes.

## 🧠 Quando usar?

Use o Star Schema quando seu foco for análise de dados, painéis de BI, ou relatórios gerenciais — especialmente quando a leitura e agregação de dados for mais importante que inserções ou atualizações frequentes.

<img width="840" height="595" alt="image" src="https://github.com/user-attachments/assets/9ce96bb9-282a-4f90-b7ed-cab0a8fab756" />
