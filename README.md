Projeto: Análise Reviews do E-Commerce Olist

Este projeto realiza uma análise de sentimentos em reviews de clientes do dataset Olist. O objetivo é classificar reviews como positivas ou negativas, limpar os dados, testar vários modelos de Machine Learning e comparar métricas para escolher o mais adequado.

Principais Etapas

Carregamento dos dados de várias tabelas do Olist (clientes, pedidos, produtos, reviews, pagamentos).

Análise exploratória (EDA) para entender médias de avaliação por categoria, receita por estado e distribuição de notas.

Construção do dataset de reviews:
  • Filtrar reviews com texto, notas 1, 2, 4 e 5 (nota 3 descartada como neutra).
  • Criar coluna sentiment com 1 = positiva (4 ou 5) / 0 = negativa (1 ou 2).

Pré-processamento de texto: minúsculas, remoção de caracteres especiais, remoção de stopwords em português.

Vetorização com TF-IDF para converter o texto em formato numérico.

Treinamento de vários modelos: regressão logística, árvore de decisão, Random Forest e XGBoost.

Avaliação por métricas: acurácia, precisão, recall, f1-score; análise de matriz de confusão; curva ROC/AUC para comparar modelos.

Resultados

A regressão logística mostrou o melhor desempenho geral entre os modelos testados, considerando acurácia, precisão, F1, recall, etc.

O modelo simples foi suficiente para atingir resultados bons, com menor complexidade/tempo de execução.

Tecnologias usadas

Python
Pandas, Matplotlib, Seaborn
NLTK
Scikit-learn
XGBoost

Como executar

Certifique-se de ter os arquivos CSV do dataset Olist na pasta do projeto.

Instale as dependências:

pip install pandas matplotlib seaborn nltk scikit-learn xgboost


Execute o script ou notebook. Ele fará: carregamento dos dados, EDA, preparação do dataset, treinar modelos, e mostrar comparações e gráficos.

Possíveis melhorias

Tratar reviews neutras (nota 3) para fazer classificação com três classes.
Fazer validação cruzada (cross-validation) em vez de usar só split treino/teste.
Ajustar hiperparâmetros dos modelos mais complexos para alcançar desempenho melhor.

Gostei muito de fazer esse projeto, sofri bastante na parte do texto, pois não tinha usado o nltk ainda.
