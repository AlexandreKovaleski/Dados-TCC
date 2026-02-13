Este repositório contém os notebooks e a lógica de desenvolvimento do meu Trabalho de Conclusão de Curso (TCC) em Ciência da Computação pela Atitus Educação. O objetivo principal do projeto é utilizar algoritmos de aprendizado de máquina para prever a produtividade de safras de trigo na região sul do Brasil, integrando dados históricos de colheita com variáveis meteorológicas.

📋 Sobre o Projeto

A agricultura de precisão depende cada vez mais de modelos preditivos para mitigar riscos climáticos e otimizar a tomada de decisão. Este trabalho explora diferentes técnicas de regressão e processamento de séries temporais para identificar padrões que influenciam o rendimento final da cultura.

🛠️ Tecnologias e Ferramentas

Linguagem: Python

Manipulação de Dados: Pandas, NumPy

Machine Learning: PyCaret, Scikit-learn, LightGBM

Visualização: Matplotlib, Seaborn

Engenharia de Features: Criação de lags temporais e Fourier Features para captura de sazonalidade.

🧬 Estrutura dos Notebooks

Os arquivos neste diretório seguem o pipeline padrão de Ciência de Dados:

Análise Exploratória (EDA): Investigação da correlação entre dados climáticos (precipitação, temperatura) e a produtividade histórica.

Pré-processamento: Limpeza de dados, tratamento de outliers e normalização das variáveis.

Feature Engineering: Transformação de variáveis temporais para melhorar o desempenho dos modelos de regressão.

Treinamento e Avaliação: Comparação de múltiplos algoritmos através da biblioteca PyCaret, com foco em métricas como RMSE, MAE e R².

🚀 Principais Resultados

Identificação do modelo LightGBM como um dos mais eficazes para este conjunto de dados específico.

Desenvolvimento de uma abordagem capaz de lidar com a variabilidade climática sazonal do sul do Brasil.

Projeto aprovado com sucesso em novembro de 2025, consolidando a trajetória acadêmica em Ciência da Computação.
