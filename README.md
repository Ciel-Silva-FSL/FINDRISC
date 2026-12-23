# Análise Epidemiológica do Risco de Diabetes Tipo 2 (Escore FINDRISC)

## 📋 Sobre o Projeto
Este repositório contém o código-fonte em R Markdown e o relatório analítico referentes a um estudo transversal para avaliação do risco de desenvolvimento de Diabetes Mellitus tipo 2 (DM2) a partir do escore **FINDRISC** (*Finnish Diabetes Risk Score*), em uma amostra de **169 participantes**.

## 📋 Sobre o dados
Os dados para as análises seguintes foram gerado usando inteligência artificial para aplicação de fins didáticos, não deve ser interpretados como verdadeiros a não ser para fins de treinamentos. 

* **Desfecho Principal (`FINDRISC_elevado`):** Escore FINDRISC dicotomizado em **Baixo/Moderado** (`< 15 pontos`, n = 64) e **Alto/Muito alto** (`≥ 15 pontos`, n = 105).

## 🔬 Fluxo de Análise Estatística
O script (`FINDRISC.Rmd`) executa todas as etapas da análise epidemiológica de forma reprodutível:
1. **Tratamento e Categorização:** Conversão de variáveis clínicas e sociodemográficas para fatores e criação do desfecho binário de risco elevado (`≥ 15 pontos`).
2. **Análise Descritiva e Bivariada:** Tabela de caracterização da amostra estratificada pelo desfecho (`gtsummary`), aplicando testes de soma de postos de Wilcoxon (variáveis contínuas) e Qui-quadrado de Pearson (variáveis categóricas).
3. **Modelagem Multivariada:** Ajuste de **Regressão de Poisson com variância robusta** (`sandwich::vcovHC` tipo `HC0` e `lmtest::coeftest`) para estimar diretamente as **Razões de Prevalência (RP)** e seus respectivos Intervalos de Confiança de 95% (IC 95%).
4. **Visualização de Dados:** Geração de boxplots, gráficos de barras proporcionais e **Forest Plot** em escala logarítmica para apresentação das Razões de Prevalência ajustadas.

## 📁 Arquivos do Repositório
* `FINDRISC.Rmd`: Código-fonte completo com rotinas de manipulação, modelagem estatística e geração de gráficos.
* `FINDRISC.html`: Relatório compilado com todas as saídas, tabelas formatadas e visualizações prontas para leitura.

## 🛠️ Ferramentas e Pacotes Utilizados
* **Linguagem:** R
* **Pacotes:** `readr`, `dplyr`, `forcats`, `janitor`, `gtsummary`, `kableExtra`, `epiDisplay`, `sandwich`, `lmtest`, `broom`, `ggplot2`, `scales`.

## 📝 Como Citar este Trabalho
Se você utilizar este fluxo de análise ou adaptar os scripts em sua pesquisa, utilize a citação abaixo:

> LIMA, Franciel. **Análise Epidemiológica do Risco de Diabetes Tipo 2 (Escore FINDRISC)**. GitHub, 2026. Disponível em: > ** https://github.com/Ciel-Silva-FSL/Lima2023Franciel.

## 📊 **Relatório Visual Interativo:

> https://ciel-silva-fsl.github.io/Lima2023Franciel/FINDRISC.html

## 👤 Autor
* **Franciel Lima** — GitHub: [@Ciel-Silva-FSL](https://github.com)
