# Análise dos ensaios

Os dois scripts em Python usam o mesmo [arquivo de ensaios (ZIP)](https://raw.githubusercontent.com/HelenBorgees/momo-tcc/main/aquisicao/dados/ensaios%285%29.zip). Mantenha o arquivo compactado.

- **[Mínimos quadrados (MMQ)](mmq/MMQ_Helen_Borges.py)** — classifica os materiais a partir de características dos nove ensaios temporais. Exibe os acertos, os erros e a matriz de confusão.
- **[Random Forest e 1-NN com DTW](rf_dtw/Random_Forest_1NN_DTW_Helen_Borges.py)** — detecta a primeira alteração do sinal e compara o trecho seguinte com as respostas de referência. Apresenta o progresso e os resultados da avaliação dos 15 ensaios de aplicação única. Os três ensaios com aplicações sucessivas de urina ficam de fora.

