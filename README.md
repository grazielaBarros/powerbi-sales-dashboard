# 📊 Análise de Vendas - Superstore

<img width="1314" height="741" alt="image" src="https://github.com/user-attachments/assets/5f603710-ce58-444f-8ae3-31532a93ef2a" />

## 📌 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de analisar o desempenho de vendas da base de dados Superstore utilizando SQL e Power BI.

O trabalho envolveu desde a importação e tratamento dos dados no PostgreSQL até a construção de um dashboard interativo no Power BI para apoiar a tomada de decisões de negócio.

---

## 🎯 Objetivos da Análise

Responder perguntas importantes para o negócio:

* Qual o faturamento total da empresa?
* Quais categorias geram mais receita?
* Quais produtos possuem maior faturamento?
* Como as vendas evoluem ao longo do tempo?
* Quais regiões apresentam melhor desempenho?
* Qual o perfil dos clientes que mais geram receita?

---

## 🛠️ Ferramentas Utilizadas

* PostgreSQL
* SQL
* Power BI
* DAX
* CSV

---

## 🧹 Tratamento e Limpeza dos Dados

Antes da análise, foi realizado um processo de preparação dos dados utilizando SQL.

### Conversão de Datas

As colunas:

* order_date
* ship_date

foram convertidas para o tipo DATE.

### Conversão de Valores Numéricos

A coluna:

* sales

foi convertida para o tipo NUMERIC para permitir cálculos e agregações.

### Validação dos Tipos de Dados

Foi realizada a conferência dos tipos de dados da tabela para garantir a consistência das análises.

---

## 📋 Consultas SQL Desenvolvidas

### Faturamento Total

Cálculo do valor total vendido pela empresa.

### Vendas por Categoria

Identificação das categorias com maior faturamento.

### Top 10 Produtos

Levantamento dos produtos com maior receita.

### Evolução das Vendas por Mês

Análise temporal para identificação de sazonalidades.

---

## 📈 Dashboard Power BI

O dashboard foi construído para fornecer uma visão geral do desempenho comercial da empresa.

### KPIs

* Faturamento Total
* Total de Pedidos
* Clientes Únicos
* Ticket Médio

### Visualizações

* Vendas por Categoria
* Evolução das Vendas por Mês
* Vendas por Região
* Vendas por Segmento
* Top Produtos por Faturamento
* Distribuição Geográfica das Vendas

---

## 📊 Principais Métricas

* Faturamento Total: aproximadamente US$ 2,26 milhões
* Clientes Únicos: 793
* Pedidos Analisados: 4.922

---

## 💡 Principais Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos importantes de análise de dados:

* Limpeza e preparação de dados
* Conversão de tipos de dados
* Consultas SQL com agregações
* Agrupamentos e ordenações
* Construção de KPIs
* Criação de medidas DAX
* Desenvolvimento de dashboards interativos
* Storytelling com dados

---

## 🚀 Próximos Passos

* Expandir as análises utilizando Window Functions
* Criar dashboards com múltiplas páginas
* Desenvolver análises utilizando Python e Pandas
* Construir novos projetos utilizando datasets de diferentes áreas

---

## 👩‍💻 Autora

Graziela de Souza Barros

Analista de Suporte em transição para a área de Dados, desenvolvendo projetos práticos em SQL, Power BI e análise de dados para construção de portfólio profissional.
