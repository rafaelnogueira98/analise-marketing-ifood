# Análise de Marketing e Perfil de Consumo | iFood

![Dashboard iFood](imagens/dashboard.jpg)

## 📌 Sobre o Projeto
Este projeto tem como objetivo analisar o comportamento de consumo, perfil demográfico e eficiência das campanhas de marketing de uma base de clientes do iFood. 

A solução combina **Engenharia de Dados e Análise Exploratória (EDA) em Python** com a construção de um **Dashboard Executivo interativo no Power BI**, permitindo transformar dados brutos em insights claros para tomada de decisão de negócios.

---

## 🛠️ Ferramentas e Tecnologias Utilizadas
* **Python:** Pandas (limpeza, tratamento e engenharia de atributos) e Seaborn/Matplotlib (análise exploratória e correlações).
* **Power BI:** Power Query (criação de colunas condicionais), DAX (medidas de negócio) e Data Visualization (storytelling e design executivo).
* **Git/GitHub:** Versionamento e documentação do projeto.

---

## 🔄 Etapas do Projeto

### 1. Tratamento e Análise Exploratória (Python)
* Carga e inspeção da base original (`ifood_df.csv`, com 2.206 registros).
* Limpeza de inconsistências, verificação de valores nulos/outliers e criação de variáveis analíticas (como `Total_Gasto`).
* Análise de correlação entre **Renda Anual (`Income`)**, **Total Gasto (`Total_Gasto`)** e o impacto da presença de filhos no padrão de consumo.
* Exportação da base tratada (`ifood_tratado.csv`) pronta para consumo no BI.

### 2. Modelagem e Medidas (Power BI / DAX)
* Criação da coluna condicional **`Perfil_Filhos`** (*Com Filhos* / *Sem Filhos*) no Power Query para segmentação demográfica.
* Desenvolvimento das principais medidas em DAX:
  * `Total Clientes`: Contagem de clientes da base filtrada.
  * `Receita Total`: Soma consolidada dos gastos em todas as categorias.
  * `Ticket Medio Geral`: Relação entre receita total e volume de clientes/compras.
  * `Taxa Conversao Ultima Cmp`: Percentual de aceitação da última campanha (`Response`).

### 3. Design e Storytelling no Dashboard
O painel foi estruturado em uma única página (16:9) dividida em 3 faixas lógicas:
* **Topo:** KPIs principais e filtros interativos (`Perfil_Filhos` e `Idade`).
* **Meio:** *Receita por Categoria de Produto* e *Volume de Compras por Canal*.
* **Base:** *Relação: Renda Anual vs. Total Gasto* (dispersão) e *Taxa de Aceitação por Campanha (%)*.

---

## 💡 Principais Insights
* **Produtos Carro-Chefe:** **Vinhos** e **Carnes** concentram a maior fatia do faturamento, superando com folga categorias como frutas e doces.
* **Perfil de Consumo vs. Renda:** Há uma correlação positiva clara entre renda anual e total gasto. Clientes **sem filhos** apresentam tendência de maior ticket médio em faixas de renda equivalentes.
* **Canais de Venda:** A **Loja Física** lidera em volume de compras, seguida por **Web/Site** e **Catálogo**.
* **Eficiência de Campanhas:** A última campanha (`Response`) teve a maior taxa de conversão (**15,42%**), praticamente o dobro das campanhas anteriores (que variaram entre ~1,3% e ~7,5%).

---

## 📂 Estrutura do Repositório
* `/dados` — Bases de dados original (`ifood_df.csv`) e tratada (`ifood_tratado.csv`).
* `/notebooks` — Código Python com toda a limpeza e EDA.
* `/power_bi` — Arquivo `.pbix` do dashboard interativo.
* `/imagens` — Captura de tela do dashboard final.

---

## 📬 Contato
Projeto desenvolvido como parte do meu portfólio em **Análise de Dados / BI**. Fique à vontade para entrar em contato ou enviar feedbacks!

* **LinkedIn:** https://www.linkedin.com/in/rafaelnogueiradesantana/
