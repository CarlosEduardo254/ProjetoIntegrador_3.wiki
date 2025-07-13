# Casos de uso completos

### Visualizar Solução Teórica do PCV - CDU-01
* **Ator Principal:** Estudante (Usuário com fins educacionais).
* **Objetivo:** Compreender o funcionamento e as etapas do algoritmo de Christofides, aplicando-o a um grafo definido pelo usuário e visualizando cada passo da solução de forma clara.
* **Pré-condições:** O Estudante está na página principal da aplicação.
* **Pós condições:** O Estudante visualizou com sucesso todas as etapas do algoritmo e o ciclo Hamiltoniano resultante com seu custo.
* **Fluxo Principal (Cenário de Sucesso):**
* * O sistema exibe uma interface para inserção de uma matriz de adjacência.
* * O Estudante insere uma matriz de adjacência válida.
* * O sistema valida a matriz e exibe a primeira etapa: a Árvore Geradora Mínima (AGM).
* * O Estudante avança para a próxima etapa.
* * O sistema exibe o emparelhamento perfeito de peso mínimo dos vértices de grau ímpar.
* * O Estudante avança para a próxima etapa.
*O * sistema exibe o ciclo Euleriano resultante.
*O * Estudante avança para a etapa final.
*O * sistema exibe o ciclo Hamiltoniano (rota final) e o custo total da rota.
* **Fluxos alternativo:**
* **1-Entrada Inválida:** 
* * * Se o Estudante inserir uma matriz mal formatada (ex: não simétrica, caracteres inválidos), o sistema exibe uma mensagem de erro clara e não prossegue com o cálculo.


### Calcular Rota Otimizada com Endereços Reais - CDU-02
* **Ator Principal:** Planejador de Rota (Usuário prático: transportadora, turista).
* **Objetivo:** Obter a rota mais curta e econômica para visitar múltiplos endereços, visualizando o trajeto em um mapa interativo com o custo associado.
* **Pré-condições:** O Planejador está na página principal da aplicação.
* **Pós-condições:** A rota otimizada, com a sequência de paradas, o trajeto e a distância é exibida corretamente no mapa.
* **Fluxo Principal (Cenário de Sucesso):**
* * O sistema exibe uma interface para adicionar uma lista de endereços.
* * O Planejador de Rota insere três ou mais endereços válidos e reconhecíveis.
* * O Planejador de Rota aciona a função "Calcular Rota".
* * O sistema utiliza APIs externas (Photon, OSRM) para obter as coordenadas e a matriz de distâncias entre os endereços.
* * O sistema executa o algoritmo de Christofides para encontrar a ordem de visitação otimizada.
* * O sistema exibe o trajeto otimizado e as paradas numeradas em um mapa interativo.
* * O sistema exibe a distância total da rota.
* **Fluxos Alternativos:**
* **1-Endereço Não Reconhecido:** 
* * *Se um endereço inserido não for encontrado pela API de geocodificação, o sistema notifica o Planejador, destacando o endereço problemático para correção.
* **2-Falha na API Externa:** 
* * *Se a comunicação com as APIs externas falhar, o sistema exibe uma mensagem de erro informando que o serviço está temporariamente indisponível.

# Casos de uso informais
* ### Visualizar Solução Teórica do PCV - CDU-03
Um estudante de Ciência da Computação precisa entender como o algoritmo de Christofides funciona na prática. Ele acessa a ferramenta e insere a matriz de adjacência de um grafo que está estudando. A aplicação então exibe, passo a passo, a construção da Árvore Geradora Mínima, o emparelhamento dos vértices de grau ímpar, a formação do ciclo Euleriano e, por fim, o ciclo Hamiltoniano resultante, mostrando o caminho e o custo total. Isso permite que ele visualize e compreenda o processo de forma interativa.

* ### Planejar uma Rota de Entregas - CDU-04
Um gerente de logística de uma pequena transportadora precisa definir a rota mais eficiente para um motorista que deve visitar 10 endereços diferentes em um dia. Ele acessa a ferramenta e insere todos os 10 endereços na lista. Ao clicar em "Calcular Rota", o sistema exibe em um mapa a sequência otimizada de paradas, o trajeto exato a ser percorrido e a distância total em quilômetros ajudando a empresa a economizar tempo.

# Casos de uso resumidos
* ### Visualizar Solução Teórica do PCV - CDU-05
1. Estudante entra na interface do sistema.
1. Estudante insere uma matriz de adjacência representando o grafo.
1. Estudante solicita a resolução do problema.
1. Sistema exibe a visualização passo a passo do algoritmo de Christofides (AGM, emparelhamento, etc.).
1. Sistema exibe o ciclo Hamiltoniano final e o custo total da rota.

* ### Planejar Rota Prática - CDU06
1. Planejador de Rota (transportadora/turista) entra na interface do sistema.
1. Planejador insere uma lista de endereços a serem visitados.
1. Planejador solicita o cálculo da rota.
1. Sistema calcula a rota otimizada entre os endereços.
1. Sistema exibe o trajeto final e a sequência de paradas em um mapa interativo.
1. Sistema exibe a distância total.

