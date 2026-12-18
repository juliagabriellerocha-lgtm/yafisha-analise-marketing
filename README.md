# Y.Afisha: análise de marketing (jun/2017 a mai/2018)

Projeto do bootcamp de Análise de Dados da TripleTen (Sprint 8).

**Objetivo:** ajudar o time de marketing a otimizar as despesas, respondendo como as pessoas usam o produto, quando começam a comprar, quanto cada cliente traz e quando o investimento se paga.

**O que fiz:** métricas de produto (DAU, WAU, MAU e duração das sessões), análise de coorte (retenção, LTV, CAC e ROMI) por fonte de tráfego e sugestão de testar a redistribuição do orçamento entre as fontes.

## 📊 Principais resultados

- A fonte que recebia 42,9% do orçamento teve relação receita/gasto de 0,39, contra 1,49 da melhor fonte. A métrica é o ROMI com margem de 100%: 1,49 significa 1,49 de receita para cada 1 gasto, não lucro líquido.
- Recomendação: testar a redistribuição do orçamento para as fontes com melhor relação receita/gasto, em pequena escala e medindo o resultado antes de ampliar.

## 🚀 Tecnologias

- Python: pandas, NumPy, Matplotlib, Seaborn
- Análise de coorte e unit economics (LTV, CAC, ROMI)
- Jupyter Notebook
- Ambiente usado: Python 3.9 (plataforma da TripleTen)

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

Os dados originais (`visits_log_us.csv`, `orders_log_us.csv` e `costs_us.csv`) foram fornecidos pela TripleTen e não estão neste repositório. O notebook lê esses arquivos na pasta `/datasets/`; para rodar localmente, coloque os CSVs nessa pasta ou ajuste os caminhos nas células de carregamento.

## ⚠️ Limitações e próximos passos

- O ROMI foi calculado com margem de 100%: considera receita, não lucro.
- Coortes mais novas têm menos meses de observação. A comparação de retorno entre fontes e coortes só é justa no mesmo horizonte de tempo (por exemplo, todas com 6 meses).
- Próximo passo: comparar as fontes no mesmo horizonte e testar a nova distribuição do orçamento antes de ampliar.

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/juliarocha-comercial) | juliagabriellerocha@outlook.com
