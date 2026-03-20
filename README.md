# Trabalho-de-Machine-Learning-2024.2
Trabalho feito na disciplina de Machine Learning na UFRJ em 2024.2

Professor Hugo Tremonte de Carvalho

Grupo: Rhana Gomes de Santana Santos, Stefane Moraes Castoldi

Foram feitos 4 projetos ao longo do período:

- Projeto 1: 2 questões práticas e 3 questões teóricas
  
O exercício 1 pede para ajustar um modelo de regressão linear múltipla com os dados de carros, analisando a relação entre as variáveis, verificando quais são significativas, interpretando os coeficientes e avaliando a qualidade do modelo por meio de gráficos e diagnósticos, além de tentar melhorá-lo com transformações.

O exercício 2 pede para gerar dados simulados, separar em treino e teste e aplicar o método de seleção de variáveis chamado best subset selection, comparando os modelos com base no erro e identificando qual conjunto de variáveis é o melhor.

O exercício 3 pede para trabalhar a parte teórica da regularização, encontrando a solução analítica da regressão Ridge, discutindo o caso do Lasso e comparando esses métodos com a regressão linear tradicional, além de relacionar com as implementações do scikit-learn.

O exercício 4 pede para provar matematicamente um resultado sobre erro de predição, mostrando como ele pode ser decomposto e relacionado à função de regressão.

O exercício 5 pede para demonstrar o conceito de viés e variância, mostrando que o melhor preditor é a esperança condicional e chegando na decomposição do erro em viés, variância e erro irreduzível.
  
- Projeto 2: 1 problema prático e 2 questões teóricas

Na questão 1, o trabalho estuda a chamada maldição da dimensionalidade. Primeiro, pede para mostrar matematicamente que, conforme a dimensão aumenta, o volume de um hipercubo fica concentrado na sua “casca”, ou seja, o interior perde relevância. Depois, pede uma interpretação prática disso por meio de simulação, mostrando que a probabilidade de pontos estarem no interior do cubo diminui quando a dimensão cresce.

Na questão 2, o objetivo é analisar a distância entre pontos em alta dimensão. O exercício pede para calcular a esperança e a variância da distância entre dois vetores aleatórios e mostrar que o coeficiente de variação tende a zero quando a dimensão aumenta, indicando que as distâncias ficam cada vez mais parecidas entre si.

Na parte prática, o trabalho pede para prever o valor de corridas de Uber. Primeiro, é feita uma limpeza completa dos dados, removendo valores inválidos e inconsistentes. Depois, é realizada uma análise exploratória para entender padrões nos dados, como distribuição das tarifas e relação entre variáveis. Por fim, são treinados vários modelos de regressão (linear, Ridge, Lasso, KNN e modelos baseados em árvores), comparando o desempenho entre eles. O trabalho conclui que modelos mais flexíveis, como KNN e métodos baseados em árvores, conseguem capturar melhor os padrões dos dados e apresentam melhor desempenho na previsão das tarifas.
  
- Projeto 3: 1 problema prático e 1 questão teórica

Questão Teórica: Generalização de Classificadores e Métricas
A questão pede uma explicação detalhada sobre a transição de modelos binários para o cenário multiclasse, exigindo a descrição das estratégias OvO (One-vs-One) e OvA (One-vs-All), com suas respectivas vantagens e desvantagens. Além disso, solicita-se a descrição detalhada de como as métricas de avaliação, antes aplicadas apenas em problemas binários, são adaptadas para lidar com múltiplas classes.

Questão Prática: solicita que você realize uma análise exploratória da base de dados MNIST e utilize os modelos Bernoulli Naive Bayes, Gaussian Naive Bayes, LDA e QDA para classificar os dígitos manuscritos. Você deve treinar e validar esses quatro classificadores, comparando o desempenho de cada um através de métricas, matrizes de confusão e curvas ROC. Além da implementação, é necessário discutir se as hipóteses teóricas de cada algoritmo se ajustam bem aos dados de imagem e, ao final, eleger e justificar qual deles apresentou a melhor performance para este problema específico.
  
- Projeto 4: 1 questão prática
  
O projeto tem como foco o uso de aprendizado de máquina para analisar imagens de satélite da superfície de Vênus, buscando identificar e medir vulcões. O trabalho é dividido em dois grandes desafios práticos: o primeiro é um problema de classificação, onde o modelo deve decidir se uma imagem contém ou não um vulcão. O segundo é um problema de regressão, voltado apenas para as imagens que possuem vulcões, com o objetivo de prever o tamanho do raio do vulcão que aparece centralizado na foto.

Para resolver essas tarefas, o roteiro exige que você aplique e compare diversos algoritmos clássicos, como Regressão Linear (Lasso e Ridge), Naive Bayes, LDA, QDA, SVM, KNN e métodos baseados em árvores de decisão. É necessário realizar o tratamento dos dados, como a normalização dos pixels, e a otimização de hiperparâmetros por meio de validação cruzada para garantir que o modelo escolha as melhores configurações.

O professor sugere ainda o uso de técnicas de processamento de imagem para facilitar a análise, como o recorte da área central da foto (onde o vulcão costuma estar) ou o realce de contornos. Ao final, você deve produzir um relatório justificando tecnicamente qual modelo teve o melhor desempenho com base em métricas como o erro quadrático médio e a análise de falsos positivos e negativos.
