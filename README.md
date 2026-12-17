# Análise Exploratória de Jogos de Tabuleiro

MVP de Ciência de Dados e Analytics (PUC-Rio): análise exploratória e pré-processamento de dados do BoardGameGeek, com foco na relação entre complexidade e avaliação média e na concentração de avaliações entre jogos de tabuleiro.

Este repositório contém o notebook desenvolvido para a análise. O trabalho utiliza um recorte do catálogo disponibilizado no Kaggle e encerra-se na preparação dos dados, sem treinamento ou avaliação de modelos de aprendizado de máquina.

## Objetivo

Investigar duas questões principais:

- **Complexidade e avaliação média:** como a avaliação média varia entre jogos com diferentes níveis de complexidade.
- **Concentração de avaliações:** como a quantidade de avaliações se distribui entre os jogos do conjunto.

A análise também identifica ausências, duplicidades, possíveis inconsistências e valores extremos que possam afetar a interpretação dos dados.

## Tecnologias

- Python.
- Pandas e NumPy para manipulação e análise dos dados.
- Matplotlib e Seaborn para visualização.
- Google Colab como ambiente de execução.

As versões das bibliotecas são registradas no notebook.

## Dados

O projeto utiliza o arquivo `games.csv`, versão 4, do conjunto **Board Game Database from BoardGameGeek**, disponibilizado no Kaggle por Jen Wadkins.

- **Fonte original:** BoardGameGeek.
- **Distribuição:** Kaggle.
- **Unidade de observação:** jogo ou item catalogado, identificado por `BGGId`.
- **Dimensões da versão analisada:** 21.925 registros e 48 colunas.
- **Licença informada na ficha:** CC BY-SA 3.0.

A análise utiliza apenas `games.csv`. As demais tabelas do conjunto, incluindo avaliações individuais, não são utilizadas.

Fonte do conjunto:  
https://www.kaggle.com/datasets/threnjen/board-games-database-from-boardgamegeek

Licença:  
https://creativecommons.org/licenses/by-sa/3.0/

Termos de uso do BoardGameGeek:  
https://boardgamegeek.com/wiki/page/XML_API_Terms_of_Use

## Fluxo da análise

1. Carregamento dos dados e preservação da base original em `df_raw`.
2. Verificação de tipos, ausências, duplicidades e possíveis inconsistências.
3. Análise de estatísticas descritivas, distribuições e relações entre variáveis.
4. Comparação de recortes com diferentes quantidades mínimas de avaliações.
5. Registro e validação de três decisões de pré-processamento:
   - **D1:** criação de um recorte com complexidade e votos de complexidade válidos.
   - **D2:** criação de um recorte para análises de jogadores, sem os casos em que o mínimo é maior que o máximo.
   - **D3:** tratamento de durações iguais a zero como ausências em uma cópia dos dados.
6. Verificação das visões produzidas e resposta às perguntas da análise.

As visões são construídas de forma independente. A base original permanece disponível para comparação.

## Resultados observados

Na versão analisada:

- O recorte principal de complexidade e avaliação média contém **17.272 jogos**. A correlação de Pearson entre as duas variáveis foi de **0,532**.
- Os **2.193 jogos mais avaliados** concentram **76,96%** das avaliações registradas na base.
- Foram identificados **506 registros** sem votos de complexidade, **132 casos** em que o mínimo de jogadores é maior que o máximo e **780 durações** iguais a zero.

A associação entre complexidade e avaliação é descritiva e não demonstra causalidade. A base tem um mínimo observado de 30 avaliações por jogo; portanto, os resultados se referem a esse recorte e não necessariamente a todo o catálogo do BoardGameGeek.

## Como executar

1. Abra o notebook no Google Colab:

   https://colab.research.google.com/drive/1x646dyTwF29zZBsgG0uhcV8QrzJ3kbg4?usp=sharing

2. No menu do Colab, selecione **Ambiente de execução → Executar tudo**.
3. Aguarde o carregamento dos dados e a execução das células em ordem.

A execução requer acesso à internet. O endereço utilizado para obter os dados está indicado no notebook.

## Limitações

- As avaliações disponíveis são agregadas por jogo; a análise não utiliza avaliações individuais.
- A quantidade de avaliações não corresponde necessariamente à quantidade de usuários distintos.
- O conjunto representa um recorte do catálogo e não deve ser interpretado como uma descrição necessariamente atual da plataforma.
- Valores zero e extremos foram examinados conforme o contexto. Sua presença não foi tratada automaticamente como erro.
