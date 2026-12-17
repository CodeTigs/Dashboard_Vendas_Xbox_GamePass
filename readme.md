# Dashboard de Vendas — Xbox Game Pass (2024)

Projeto desenvolvido como desafio de organização, análise e visualização de dados no Excel. O objetivo é transformar uma base bruta de assinaturas do **Xbox Game Pass** em um painel executivo claro, visual e dinâmico, permitindo uma análise eficaz do desempenho de vendas e apoiando a tomada de decisões baseadas em dados.

---

## 🎯 Objetivos do Projeto
- Organizar e padronizar os dados brutos de vendas de assinaturas de 2024.
- Estruturar cálculos automatizados utilizando fórmulas dinâmicas do Excel.
- Apresentar KPIs e gráficos executivos para facilitar a interpretação dos resultados.

---

## 📂 Estrutura do Repositório
```text
├── dashboard_vendas_xbox_gamepass.xlsx   # Planilha completa com Dashboard, Cálculos, Bases e Assets
└── README.md                             # Documentação do projeto
```

---

## 📊 Estrutura da Planilha (`dashboard_vendas_xbox_gamepass.xlsx`)

A pasta de trabalho está dividida em 4 abas organizadas e integradas:

1. **`Dashboard`** — Painel executivo pronto para apresentação (orientação paisagem, sem linhas de grade):
   - **4 KPI Cards dinâmicos:** Receita Líquida Total, Total de Assinantes, Ticket Médio e Taxa de Renovação Automática.
   - **4 Gráficos integrados:**
     - *Evolução Mensal da Receita Líquida (2024)* — gráfico de linhas.
     - *Receita Líquida por Plano* — gráfico de colunas (`Ultimate`, `Standard` e `Core`).
     - *Assinantes por Tipo de Assinatura* — gráfico de rosca (`Monthly`, `Quarterly` e `Annual`).
     - *Composição da Receita* — gráfico de barras (`Assinatura Base`, `EA Play Pass`, `Minecraft Pass` e `Cupons`).
   - **Resumo Executivo por Plano:** Tabela comparativa com formatação condicional (barra de dados) na coluna de receita.

2. **`Cálculos`** — Camada de processamento com tabelas alimentadas por fórmulas dinâmicas (`SUM`, `AVERAGE`, `COUNTA`, `COUNTIF`, `SUMIF`), garantindo atualização automática caso novos registros sejam adicionados.

3. **`Bases`** — Base original com os **295 registros** organizados, filtros ativos, congelamento de painel e 4 colunas auxiliares calculadas:
   - `Mês (Num)`
   - `Mês`
   - `EA Play (Num)`
   - `Receita Bruta`

4. **`Assets`** — Referência visual da paleta de cores inspirada na identidade visual do Xbox (`#22C55E`, `#9BC848`, `#2AE6B1`, `#5BF6A8`, `#E8E6E9` e `#101820`).

---

## 🗄️ Dados Utilizados
- **Período:** 01/01/2024 a 16/12/2024.
- **Volume:** 295 registros de assinaturas.
- **Principais campos:** `Subscriber ID`, `Name`, `Plan` (`Core`, `Standard`, `Ultimate`), `Start Date`, `Auto Renewal`, `Subscription Price`, `Subscription Type` (`Monthly`, `Quarterly`, `Annual`), `EA Play Season Pass`, `Minecraft Season Pass`, `Coupon Value` e `Total Value`.

---

## 📈 Principais Resultados e Insights

| Plano | Assinantes | Receita Líquida | Ticket Médio |
| :--- | :---: | :---: | :---: |
| **Ultimate** | 98 (33,2%) | $ 5.388,00 (70,6%) | $ 54,98 |
| **Standard** | 96 (32,5%) | $ 1.801,00 (23,6%) | $ 18,76 |
| **Core** | 101 (34,2%) | $ 444,00 (5,8%) | $ 4,40 |
| **Total** | **295** | **$ 7.633,00** | **$ 25,87** |

- **Receita Líquida Total:** $ 7.633,00 (Receita Bruta: $ 9.755,00 | Descontos em cupons: $ 2.122,00, equivalente a 21,8% da receita bruta).
- **Taxa de Renovação Automática:** 50,2% (148 assinantes).
- **Impacto dos Add-ons:** O **Minecraft Season Pass** foi o maior gerador de receita bruta ($ 3.880,00 | adoção de 65,8%), seguido pelo **EA Play Season Pass** ($ 2.940,00 | adoção de 33,2%) e pelas assinaturas base ($ 2.935,00).
- **Recorrência:** A modalidade **Monthly** lidera em volume (139 assinantes / 47,1%), seguida por **Quarterly** (85) e **Annual** (71).

---

## 🚀 Como Reproduzir
1. Faça o clone deste repositório ou baixe o arquivo `dashboard_vendas_xbox_gamepass.xlsx`.
2. Abra o arquivo no **Microsoft Excel** (recomendado), **LibreOffice Calc** ou **Google Sheets**.
3. Acesse a aba **`Dashboard`** para explorar os indicadores e gráficos.
4. Para adicionar novos dados, insira os registros na aba **`Bases`** mantendo o padrão das colunas existentes — as fórmulas da aba **`Cálculos`** e os visuais do **`Dashboard`** poderão ser expandidos conforme o novo intervalo.

---

## 🛠️ Ferramentas Utilizadas
- **Microsoft Excel** (Fórmulas dinâmicas, Formatação Condicional e Gráficos)
- **Git & GitHub** (Versionamento e documentação do projeto)