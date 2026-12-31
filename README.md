# Finanças Quantitativas para Informáticos

*Quantitative Finance for Computer Scientists*

**Dos fundamentos dos mercados financeiros ao Machine Learning**

Duas carteiras começam o ano com 100 000 € e terminam com 104 700 €. Em junho, uma vale 102 350 € e a outra apenas 65 000 €. Se precisasses de levantar 80 000 € nessa altura, de que te serviria conhecer apenas a rendibilidade anual?

Este manual em português parte de problemas como este para ensinar finanças a quem já sabe programar. Ao longo de dez capítulos, vais usar Python para avaliar investimentos, medir risco, simular mercados e testar se uma rede neuronal consegue prever melhor a volatilidade do que uma média móvel.

## Capítulos e laboratórios

Os **dez capítulos** estão disponíveis em **PDF** e cada um tem um **caderno Jupyter** com os resultados e gráficos já incluídos. Nos capítulos 05 a 10, podes também experimentar os [laboratórios interativos](#laboratórios-interativos) no navegador. A exigência matemática vai de 1 (elementar) a 5 (avançada).

| N.º | Capítulo | Matemática | Laboratório em Python | Materiais |
|:---:|:---|:---:|:---|:---|
| 01 | Fundamentos de Finanças e Mercados Financeiros | 1/5 | Comparar pagamentos, avaliar um projeto de software e simular uma ordem de compra em bolsa. | [PDF](Financas_Quantitativas_01.pdf) · [Jupyter](Financas_Quantitativas_01.ipynb) |
| 02 | Rendibilidade, Risco e Decisão Financeira | 2/5 | Comparar dois investimentos ao longo de 30 anos, ambos com rendibilidade média de 6 % mas com volatilidades diferentes. | [PDF](Financas_Quantitativas_02.pdf) · [Jupyter](Financas_Quantitativas_02.ipynb) |
| 03 | Teoria e Otimização de Carteiras | 3/5 | Construir a fronteira eficiente e comparar a repartição do capital com a repartição do risco. | [PDF](Financas_Quantitativas_03.pdf) · [Jupyter](Financas_Quantitativas_03.ipynb) |
| 04 | Análise de Séries Temporais Financeiras | 4/5 | Usar 5 031 fechos do S&P 500 para comparar previsões de preços, rendibilidades e volatilidade. | [PDF](Financas_Quantitativas_04.pdf) · [Jupyter](Financas_Quantitativas_04.ipynb) |
| 05 | Processos Estocásticos e Cálculo de Itô | 5/5 | Simular 50 000 trajetórias e comparar a probabilidade de atingir os 80 € com a de terminar o ano abaixo desse valor. | [PDF](Financas_Quantitativas_05.pdf) · [Jupyter](Financas_Quantitativas_05.ipynb) |
| 06 | Instrumentos Financeiros Derivados | 3/5 | Combinar opções em sete estratégias e testar duas formas de proteger a carteira de 100 000 €. | [PDF](Financas_Quantitativas_06.pdf) · [Jupyter](Financas_Quantitativas_06.ipynb) |
| 07 | Matemática Financeira e Avaliação de Derivados | 5/5 | Avaliar a mesma opção europeia por Black–Scholes–Merton, árvore binomial, Monte Carlo e diferenças finitas. | [PDF](Financas_Quantitativas_07.pdf) · [Jupyter](Financas_Quantitativas_07.ipynb) |
| 08 | Taxas de Juro, Obrigações e Risco de Crédito | 4/5 | Construir uma curva de taxas a partir de cinco cotações e simular perdas por incumprimento. | [PDF](Financas_Quantitativas_08.pdf) · [Jupyter](Financas_Quantitativas_08.ipynb) |
| 09 | Teoria do Risco e Gestão Quantitativa do Risco | 4/5 | Estimar perdas extremas numa carteira e a probabilidade de ruína de uma seguradora em cinco anos. | [PDF](Financas_Quantitativas_09.pdf) · [Jupyter](Financas_Quantitativas_09.ipynb) |
| 10 | Finanças Computacionais, Machine Learning e Investigação Científica | 4/5 | Comparar dez modelos de previsão da volatilidade e medir o efeito das comissões no capital final. | [PDF](Financas_Quantitativas_10.pdf) · [Jupyter](Financas_Quantitativas_10.ipynb) |

## Laboratórios interativos

No GitHub, segue a ligação do laboratório e usa o botão *Download raw file* para guardar o ficheiro HTML. Abre-o no navegador. Os seis laboratórios funcionam sem ligação à Internet, sem Python e sem servidor local.

| Capítulo | Laboratório HTML | Experiência |
|:---:|:---|:---|
| 05 | [Laboratório de Itô](Explorador_Ito_05.html) | Aumenta o número de passos na mesma trajetória e observa a soma dos quadrados dos incrementos. |
| 06 | [Simulador de opções](Simulador_Derivados_06.html) | Compara os resultados com e sem opção de venda quando a ação termina a 65 € e a 116 €. |
| 07 | [Avaliação de opções](Avaliacao_Opcoes_07.html) | Altera a volatilidade e compara os preços e os erros dos quatro métodos. |
| 08 | [Obrigações e risco de crédito](Obrigacoes_08.html) | Simula uma subida de dois pontos percentuais nas taxas de juro e mede a perda nas 30 obrigações. |
| 09 | [Teoria e gestão do risco](Risco_09.html) | Altera a correlação entre ações e obrigações e compara as perdas nos piores anos. |
| 10 | [Previsão da volatilidade](Investigacao_10.html) | Compara a LSTM com a EWMA no separador *Carteira* e seleciona *Testar sem custos*. |

## Como estudar

Não precisas de conhecimentos prévios de economia, contabilidade ou finanças. O manual pressupõe bases de licenciatura em programação, algoritmos, estruturas de dados, álgebra linear, análise matemática, probabilidades, estatística e métodos numéricos. Os conceitos matemáticos são revistos à medida que surgem.

Cada capítulo parte de uma pergunta, introduz a terminologia em português e inglês e explica as equações com exemplos numéricos e gráficos. A implementação em Python permite explorar os pressupostos e as limitações dos modelos. Os exercícios resolvidos, a folha de consulta rápida e a bibliografia servem de apoio à revisão.

O caso prático que liga os capítulos é uma **carteira fictícia de 100 000 €**. Começas com 60 000 € num fundo cotado em bolsa (ETF), 30 000 € em obrigações e 10 000 € num depósito. À medida que o manual avança, vais usar matrizes de covariância para escolher os pesos dos ativos, árvores binomiais para calcular o custo de proteger a carteira e simulações de Monte Carlo para estimar perdas.

## Executar os cadernos

Nos capítulos **01 e 02**, os cálculos usam apenas a biblioteca-padrão do **Python 3.9 ou posterior**. O Matplotlib é opcional para recriar os gráficos.

Para executar os **dez cadernos**, ativa um ambiente com **Python 3.12** e corre os comandos seguintes na pasta do repositório. As versões das bibliotecas de cálculo correspondem às usadas nos laboratórios.

```sh
python -m pip install jupyterlab numpy==2.3.5 scipy==1.17.0 matplotlib==3.10.8
python -m pip install pandas==2.2.3 statsmodels==0.14.6 arch==8.0.0
python -m jupyterlab
```

1. Abre o ficheiro `.ipynb` no JupyterLab ou no VS Code com a extensão Jupyter.
2. Seleciona o núcleo do ambiente onde instalaste as bibliotecas e executa as células por ordem.
3. Confirma que os testes do caderno passam antes de alterares os parâmetros.

Depois da instalação, podes executar os dez cadernos sem Internet e sem GPU. Os capítulos 04 e 10 incluem os dados históricos do S&P 500 de 2006 a 2025. O capítulo 10 inclui também as previsões dos dez modelos.

### Primeira experiência

Na *Experiência 1* do [caderno do capítulo 02](Financas_Quantitativas_02.ipynb), executa a célula com `passo = 12`. Depois muda o valor para `4` e, por fim, para `1`. O passo indica quantos meses separam duas observações da carteira B.

A rendibilidade anual mantém-se em 4,70 %. A queda máxima observada passa de **0 %** para **22 %** e depois para **35 %**. Só a série mensal mostra que, em junho, tinhas 65 000 € disponíveis para o levantamento de 80 000 €.

## Projeto final de investigação

*Can Deep Learning Improve Financial Volatility Forecasting? A Comparative Study Against Classical Econometric Models*

O [estudo do capítulo 10](Financas_Quantitativas_10.ipynb) compara dez modelos de previsão da variância do S&P 500. A cada cinco sessões, os modelos usam a informação disponível até ao fecho desse dia. A carteira é ajustada no fecho seguinte. A avaliação cobre 301 blocos de cinco sessões entre 2020 e 2025.

A comparação principal é entre uma rede neuronal LSTM e uma média móvel exponencialmente ponderada (EWMA). As restantes previsões usam persistência, média móvel de 20 sessões, GARCH, EGARCH, XGBoost, MLP, GRU e Transformer.

**Uma previsão mais precisa deixa mais dinheiro na carteira?** Nesta amostra, a rede LSTM teve uma perda média QLIKE 12,2 % inferior à da EWMA. A diferença não foi estatisticamente significativa ao nível de 5 %. Na simulação sem comissões, a estratégia com LSTM terminou com mais 640,48 € do que a estratégia com EWMA. Com uma comissão de 10 pontos base sobre o montante negociado, terminou com menos 408,48 €.

**Treino opcional.** Com `RETREINAR = False`, podes verificar os resultados sem voltar a treinar os modelos. Para repetir o treino, segue as instruções da secção 9 do caderno para instalar o XGBoost, o Keras 3 e o PyTorch. Depois, define `RETREINAR = True`. O caderno guarda os novos resultados numa pasta `fq10_…` e preserva as previsões originais.

## Referência curricular

O manual toma como referência o [plano de estudos de 2026/2027 do Mestrado em Métodos Quantitativos em Finanças da Universidade de Coimbra](https://apps.uc.pt/courses/PT/programme/465/2026-2027?id_branch=20845). A sequência dos temas foi adaptada a leitores com formação em Informática.
