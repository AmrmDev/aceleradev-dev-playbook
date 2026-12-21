# Desafios técnicos

Exercícios estilo LeetCode e estruturas de dados que mais aparecem em processos internacionais, organizados pelo padrão que cobram, não como lista solta de links.

## Estruturas de dados essenciais

- **Array e string**: dois ponteiros, janela deslizante, prefix sum.
- **Hash map e hash set**: contagem, busca em tempo constante, detectar duplicado.
- **Stack e queue**: parênteses válidos, monotonic stack, BFS com fila.
- **Linked list**: inverter, detectar ciclo, dois ponteiros rápido e lento.
- **Árvore binária**: DFS, BFS, altura, caminho, árvore de busca.
- **Heap**: top K elementos, mediana com dois heaps.
- **Grafo**: BFS, DFS, componentes conectados, ordenação topológica.
- **Trie**: prefixo e autocomplete, quando o processo cobra.

Para cada estrutura, saiba explicar quando usar, custo das operações e um exemplo de uso real fora do exercício.

## Padrões que mais caem

1. Two pointers e sliding window.
2. Hash map para trocar tempo por memória.
3. Busca binária, inclusive busca binária na resposta.
4. DFS e BFS em árvore e grafo.
5. Programação dinâmica básica: memoização, depois tabela.
6. Backtracking: gerar combinações e permutações.
7. Intervalos: merge, overlap, agenda.
8. Heap para top K.

## Exercícios que realmente caem

Lista enxuta de nível entrevista, montada a partir dos problemas mais relatados em processos de empresas europeias e americanas e das listas curadas clássicas, como Blind 75, NeetCode 150 e Top Interview 150. Exercício de tutorial e aquecimento, tipo Two Sum, fica de fora de propósito: o corte aqui é o que aparece como rodada de código de verdade, quase tudo medium com alguns hard de esticada.

Empresa muda pergunta o tempo todo e variação é a regra. O valor da lista é o padrão por trás de cada exercício, não decorar a solução.

### Arrays, strings e janela deslizante

- [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) (LeetCode 3): sliding window com hash map, o clássico que mais volta.
- [3Sum](https://leetcode.com/problems/3sum/) (LeetCode 15): ordenar e dois ponteiros, cuidando de duplicado.
- [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) (LeetCode 238): prefixo e sufixo sem divisão.
- [Merge Intervals](https://leetcode.com/problems/merge-intervals/) (LeetCode 56): ordenar e fundir intervalo, aparece disfarçado de agenda e calendário.

### Hash, stack e design de estrutura

- [Group Anagrams](https://leetcode.com/problems/group-anagrams/) (LeetCode 49): chave canônica no hash map.
- [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (LeetCode 347): heap ou bucket sort, e saber defender a escolha.
- [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) (LeetCode 739): monotonic stack, o padrão de "próximo maior elemento".
- [LRU Cache](https://leetcode.com/problems/lru-cache/) (LeetCode 146): hash map mais lista duplamente ligada, o exercício de design mais relatado em entrevista backend.

### Árvores e grafos

- [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) (LeetCode 98): recursão carregando limites, não só comparando com o pai.
- [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) (LeetCode 236): DFS que retorna o nó encontrado.
- [Number of Islands](https://leetcode.com/problems/number-of-islands/) (LeetCode 200): BFS ou DFS em grade, relatado em praticamente toda big tech.
- [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) (LeetCode 994): BFS de múltiplas fontes, variação favorita de entrevista.
- [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) (LeetCode 210): ordenação topológica com detecção de ciclo.
- [Clone Graph](https://leetcode.com/problems/clone-graph/) (LeetCode 133): BFS ou DFS com mapa de nós já copiados.

### Programação dinâmica e backtracking

- [Coin Change](https://leetcode.com/problems/coin-change/) (LeetCode 322): DP bottom-up clássica.
- [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) (LeetCode 300): DP e depois a otimização com busca binária.
- [Word Break](https://leetcode.com/problems/word-break/) (LeetCode 139): DP sobre prefixos com dicionário em hash set.
- [Word Search](https://leetcode.com/problems/word-search/) (LeetCode 79): backtracking em grade, desfazendo a marcação ao voltar.

### Heap, busca binária e listas

- [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LeetCode 215): heap de tamanho K contra quickselect, trade-off clássico.
- [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) (LeetCode 33): busca binária decidindo qual metade está ordenada.
- [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23): heap sobre as cabeças das listas.
- [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) (LeetCode 295): dois heaps balanceados, hard que cai como design de estrutura.

### Esticada hard

- [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (LeetCode 42): dois ponteiros guardando o máximo de cada lado.
- [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (LeetCode 76): sliding window com contagem de frequência.
- [Edit Distance](https://leetcode.com/problems/edit-distance/) (LeetCode 72): DP bidimensional de strings.
- [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) (LeetCode 297): desenhar o formato e reconstruir a árvore.

### No estilo HackerRank

Processo europeu e americano usa muito assessment cronometrado estilo HackerRank, com teste automatizado, caso de borda e qualidade de código contando junto. Exercícios desse formato que vale treinar:

- [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem): atualização de intervalo com difference array.
- [Fraudulent Activity Notifications](https://www.hackerrank.com/challenges/fraudulent-activity-notifications/problem): janela deslizante com mediana por contagem.
- [Frequency Queries](https://www.hackerrank.com/challenges/frequency-queries/problem): dois hash maps, frequência do valor e frequência da frequência.
- [Sherlock and Anagrams](https://www.hackerrank.com/challenges/sherlock-and-anagrams/problem): substring com assinatura ordenada e contagem de pares.
- [Roads and Libraries](https://www.hackerrank.com/challenges/torque-and-development/problem): componentes conectados e decisão de custo.
- [Breadth First Search: Shortest Reach](https://www.hackerrank.com/challenges/bfsshortreach/problem): BFS em grafo não ponderado.
- [Dijkstra: Shortest Reach 2](https://www.hackerrank.com/challenges/dijkstra-shortest-reach-2/problem): menor caminho com heap.
- [Common Child](https://www.hackerrank.com/challenges/common-child/problem): maior subsequência comum com DP.

Em processo backend europeu, principalmente fintech, assessment também cobra SQL e tarefa prática de API junto com algoritmo. Isso entra nas seções de perguntas técnicas e arquitetura, não aqui.

## Como treinar

- Entenda o padrão antes de decorar a solução. Entrevista cobra variação, não cópia.
- Fale o raciocínio em voz alta, em inglês, enquanto resolve. Entrevistador avalia o caminho, não só o resultado.
- Comece pela solução simples, diga a complexidade e só então otimize.
- Teste com casos de borda antes de dizer que terminou: vazio, um elemento, duplicados, valores grandes.
- Registre os gaps: padrão que você não reconheceu vira tema da próxima sessão.

O método completo, com a regra de praticar todos os dias, fica em [treinar para LeetCode](treinar-leetcode.md).

## Complexidade sem medo

Saiba dizer tempo e memória da sua solução e por quê. "É O(n) porque passo pelo array uma vez e o hash map guarda no máximo n itens" vale mais do que decorar tabela.
