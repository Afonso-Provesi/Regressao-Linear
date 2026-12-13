# Regressão Linear — Dados de Automóveis

Notebook de estudo de Ciência de Dados com análise exploratória e regressão linear simples aplicada ao conjunto de dados **Automobile Dataset**, disponibilizado pelo Kaggle.

## Objetivo

Explorar relações entre características de automóveis e aceleração, treinando modelos de regressão linear para estimar a aceleração a partir do peso e da potência (`horsepower`). O notebook calcula os coeficientes e o R² dos modelos e apresenta previsões para valores de exemplo.

## Tecnologias

- Python
- Pandas e NumPy
- Matplotlib
- scikit-learn
- KaggleHub

## Como executar

Abra `Regressao_Linear.ipynb` no Google Colab ou em um ambiente Jupyter com acesso à internet. Instale as dependências necessárias antes de executar as células:

```bash
pip install "kagglehub[pandas-datasets]" numpy matplotlib scikit-learn
```

O notebook carrega o dataset `tawfikelmetwally/automobile-dataset` pelo KaggleHub. A disponibilidade do dataset depende do acesso ao Kaggle.

## Observação

Este é um projeto de estudo introdutório: os modelos usam uma única variável de entrada por vez e servem para explorar relações lineares, não para oferecer previsões de produção.
