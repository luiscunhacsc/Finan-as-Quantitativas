# Finanças Quantitativas para Informáticos

*Quantitative Finance for Computer Scientists*

**Dos fundamentos dos mercados financeiros ao Machine Learning**

Duas carteiras começam o ano com 100 000 € e terminam com 104 700 €. Em junho, uma vale 102 350 € e a outra apenas 65 000 €. Se precisasses de levantar 80 000 € nessa altura, de que te serviria conhecer apenas a rendibilidade anual?

Este manual em português parte de problemas como este para ensinar finanças a quem já sabe programar. Ao longo de dez capítulos, vais usar Python para avaliar investimentos, medir risco, simular mercados e testar se uma rede neuronal consegue prever melhor a volatilidade do que um modelo econométrico.

## Capítulos e laboratórios

Os capítulos **01 e 02** já estão disponíveis. O **PDF** contém o texto do capítulo e o **caderno Jupyter** permite executar os exemplos, alterar os dados e verificar os resultados. A exigência matemática vai de 1 (elementar) a 5 (avançada).

| N.º | Capítulo | Matemática | Laboratório em Python | Materiais |
|:---:|:---|:---:|:---|:---|
| 01 | Fundamentos de Finanças e Mercados Financeiros | 1/5 | Comparar pagamentos, avaliar um projeto de software e simular uma ordem de compra em bolsa. | [PDF](Financas_Quantitativas_01.pdf) · [Jupyter](Financas_Quantitativas_01.ipynb) |
| 02 | Rendibilidade, Risco e Decisão Financeira | 2/5 | Comparar dois investimentos ao longo de 30 anos, ambos com rendibilidade média de 6 % mas com volatilidades diferentes. | [PDF](Financas_Quantitativas_02.pdf) · [Jupyter](Financas_Quantitativas_02.ipynb) |
| 03 | Teoria e Otimização de Carteiras | 3/5 | Construir a fronteira eficiente e comparar estratégias de alocação com uma carteira equiponderada. | Previsto |
| 04 | Análise de Séries Temporais Financeiras | 4/5 | Testar a estacionariedade de séries do S&P 500 e comparar previsões de preços, rendibilidades e volatilidade. | Previsto |
| 05 | Processos Estocásticos e Cálculo de Itô | 5/5 | Simular milhares de trajetórias para o preço de um ativo e analisar a distribuição dos preços finais. | Previsto |
| 06 | Instrumentos Financeiros Derivados | 3/5 | Traçar os ganhos e as perdas de estratégias com opções, incluindo os prémios pagos e recebidos. | Previsto |
| 07 | Matemática Financeira e Avaliação de Derivados | 5/5 | Avaliar a mesma opção europeia por Black–Scholes, árvore binomial, Monte Carlo e diferenças finitas. | Previsto |
| 08 | Taxas de Juro, Obrigações e Risco de Crédito | 4/5 | Construir uma curva de taxas de juro e medir o efeito das taxas e do risco de incumprimento no preço das obrigações. | Previsto |
| 09 | Teoria do Risco e Gestão Quantitativa do Risco | 4/5 | Estimar perdas extremas numa carteira e a probabilidade de ruína de uma seguradora. | Previsto |
| 10 | Finanças Computacionais, Machine Learning e Investigação Científica | 4/5 | Conduzir um estudo reproduzível sobre a previsão da volatilidade financeira. | Previsto |

## Como estudar

Não precisas de conhecimentos prévios de economia, contabilidade ou finanças. O manual pressupõe bases de licenciatura em programação, algoritmos, estruturas de dados, álgebra linear, análise matemática, probabilidades, estatística e métodos numéricos. Os conceitos matemáticos são revistos à medida que surgem.

Cada capítulo parte de uma pergunta, introduz a terminologia em português e inglês e explica as equações com exemplos numéricos e gráficos. A implementação em Python permite explorar os pressupostos e as limitações dos modelos. Os exercícios resolvidos, a folha de consulta rápida e a bibliografia servem de apoio à revisão.

O caso prático que liga os capítulos é uma **carteira fictícia de 100 000 €**. Começas com 60 000 € num fundo cotado em bolsa (ETF), 30 000 € em obrigações e 10 000 € num depósito. À medida que o manual avança, vais usar matrizes de covariância para escolher os pesos dos ativos, árvores binomiais para calcular o custo de proteger a carteira e simulações de Monte Carlo para estimar perdas.

## Executar os cadernos

Os dois primeiros cadernos incluem os resultados de uma execução completa. Os cálculos usam apenas a biblioteca-padrão do **Python 3.9 ou posterior**. O **Matplotlib** é opcional e permite recriar os gráficos.

Se ainda não tens um editor de cadernos, podes instalar e iniciar o JupyterLab a partir da pasta do repositório, com o ambiente Python que pretendes usar já ativo.

```sh
python -m pip install jupyterlab matplotlib
python -m jupyterlab
```

1. Abre o ficheiro `.ipynb` no JupyterLab ou no VS Code com a extensão Jupyter.
2. Seleciona o ambiente Python e executa as células por ordem.
3. Confirma que a secção *Verificação dos resultados* termina com a mensagem `Todos os testes passaram.`

### Primeira experiência

Depois de executares o [caderno do capítulo 02](Financas_Quantitativas_02.ipynb), acrescenta uma célula para medir a queda máxima (*maximum drawdown*) da carteira B com duas frequências de observação.

```python
print(percentagem(max(quedas(mensal_b))))        # 35,00 %
print(percentagem(max(quedas(mensal_b[::12]))))  # 0,00 %
```

A série mensal mostra a queda de 100 000 € para 65 000 €. Ao selecionar apenas o início e o fim do ano com `[::12]`, a queda desaparece dos dados. Experimenta substituir `12` por `4`. Que parte da perda consegues observar?

## Projeto final de investigação

*Can Deep Learning Improve Financial Volatility Forecasting? A Comparative Study Against Classical Econometric Models*

O estudo previsto para o capítulo 10 vai comparar a persistência da volatilidade, a média móvel e a EWMA com modelos econométricos (GARCH e EGARCH), XGBoost e redes neuronais (MLP, LSTM, GRU e Transformer).

Em cada data de previsão, os modelos terão acesso apenas à informação disponível até esse momento. A validação por janelas sucessivas (*walk-forward*) permitirá comparar os erros nos mesmos períodos e avaliar se as diferenças têm significância estatística e relevância económica. Para as redes neuronais, está prevista a utilização de Keras 3 com PyTorch.

## Referência curricular

O manual toma como referência o [plano de estudos de 2026/2027 do Mestrado em Métodos Quantitativos em Finanças da Universidade de Coimbra](https://apps.uc.pt/courses/PT/programme/465/2026-2027?id_branch=20845). A sequência dos temas foi adaptada a leitores com formação em Informática.
