# Y.Afisha: análise de marketing (jun/2017 a mai/2018)

Projeto do bootcamp de Análise de Dados da TripleTen (Sprint 8).

**Objetivo:** ajudar o time de marketing a otimizar as despesas, respondendo como as pessoas usam o produto, quando começam a comprar, quanto cada cliente traz e quando o investimento se paga.

**O que fiz:** métricas de produto (DAU, WAU, MAU e duração das sessões), análise de coorte (retenção, LTV, CAC e ROMI) por fonte de tráfego e recomendação de redistribuir o orçamento para as fontes com melhor retorno.

## 📊 Principais resultados

- A fonte que recebia 42,9% do orçamento retornava ROMI de 0,39, enquanto a melhor fonte chegava a 1,49.
- Recomendação: tirar verba das fontes com ROMI baixo e reforçar as que se pagam.

## 🚀 Tecnologias

- Python: pandas, NumPy, Matplotlib, Seaborn
- Análise de coorte e unit economics (LTV, CAC, ROMI)
- Jupyter Notebook

## 📁 Estrutura

```
.
├── README.md
└── yafisha_analise.ipynb   # análise completa, com gráficos e resultados salvos
```

## ▶️ Como rodar

O notebook já está salvo com todos os resultados, então dá para ler a análise direto aqui no GitHub.

Para executar de novo na sua máquina:

```bash
git clone https://github.com/juliagabriellerocha-lgtm/yafisha-analise-marketing.git
cd yafisha-analise-marketing
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook yafisha_analise.ipynb
```

Os dados originais (`visits_log_us.csv`, `orders_log_us.csv` e `costs_us.csv`) foram fornecidos pela TripleTen e não estão neste repositório.

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/juliarocha-comercial) | juliagabriellerocha@outlook.com
