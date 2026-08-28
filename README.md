# 🏀 NBA Player Analysis

Análise exploratória de dados de jogadores da NBA utilizando Python e Pandas.

O objetivo do projeto é investigar possíveis relações entre diferentes características e estatísticas dos jogadores e sua média de pontos por partida.

## 📊 Análises realizadas

Durante a análise, foram investigadas as seguintes relações:

* **Idade × Pontos (PTS)**
* **USG% × Pontos (PTS)**
* **TS% × Pontos (PTS)**
* **Altura × Pontos (PTS)**
* **Assistências (AST) × Pontos (PTS)**

Também foram utilizadas medidas de correlação para avaliar a intensidade das relações entre as variáveis.

## 🔎 Principais resultados

### Uso ofensivo × Pontos

Foi encontrada uma correlação positiva de aproximadamente **0,60** entre USG% e PTS.

Isso indica que jogadores com maior participação ofensiva tendem a apresentar médias maiores de pontuação.

### Eficiência × Pontos

A correlação entre TS% e PTS foi de aproximadamente **0,37**, indicando uma relação positiva, porém relativamente fraca.

### Altura × Pontos

A correlação entre altura e pontuação foi de aproximadamente **-0,05**, indicando praticamente nenhuma relação linear entre as duas variáveis.

Apesar disso, a análise visual mostrou diferenças nas médias de pontuação entre algumas faixas de altura.

### Assistências × Pontos

Foi encontrada uma correlação positiva de aproximadamente **0,67** entre assistências e pontos.

Entre as relações analisadas, essa foi uma das mais fortes, indicando que jogadores com mais assistências tendem também a apresentar maiores médias de pontuação.

## 🛠️ Tecnologias utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Google Colab / Jupyter Notebook

## 📁 Arquivos

* `nba_analysis.ipynb` — notebook contendo todo o processo de análise.
* `all_seasons.csv` — conjunto de dados utilizado no projeto.

## 🎯 Objetivo do projeto

Este projeto foi desenvolvido como prática de análise exploratória de dados, utilizando uma base relacionada à NBA para aplicar conceitos de manipulação, análise, visualização e interpretação de dados.

## 👤 Autor

**Bruno Marques**

Projeto desenvolvido como parte do meu processo de aprendizado em análise de dados e preparação para a área de BI.
