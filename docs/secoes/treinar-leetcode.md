# Treinar para LeetCode: o que estudar

LeetCode não se vence com maratona de fim de semana. Se vence com disciplina: praticar **todos os dias**, nem que seja pouco, até reconhecer padrão virar reflexo.

Esta seção junta o método de treino com os princípios que o [Augusto Galego](https://www.youtube.com/@GutoGalego), referência brasileira em algoritmos e LeetCode, defende no conteúdo dele: fundamentos primeiro, prática deliberada e compreensão em vez de memorização. A lista de exercícios nível entrevista fica em [desafios técnicos](desafios-tecnicos.md).

## A regra principal: todos os dias

Disciplina é o jeito. Não existe atalho, existe repetição.

- **Todo dia, sem exceção.** Um problema por dia todo dia ganha de dez problemas num domingo e nada no resto da semana. O cérebro consolida padrão com frequência, não com volume raro.
- **Dia ruim também conta.** Cansado, sem tempo, sem cabeça? Faça um easy, revise um problema antigo ou estude um conceito. O que não pode é quebrar a cadeia e deixar o hábito morrer.
- **Horário fixo.** Encaixe o treino num momento do dia que se repete, antes do trabalho, depois do almoço, onde for. Decisão tomada uma vez não precisa ser tomada todo dia.
- **Registre.** Anote problema, padrão, onde travou e a complexidade da solução. Registro transforma esforço em evolução visível, e evolução visível segura a disciplina nos dias difíceis.
- **Motivação acaba, sistema fica.** Você não vai estar animado todo dia. É para isso que serve a regra: nos dias sem vontade, o sistema decide por você.

## Fundamentos primeiro

Nas palavras do Galego: "Frameworks mudam, fundamentos permanecem." Entender profundamente estruturas de dados e algoritmos vale mais que decorar sintaxe de framework, porque fundamento é o que a entrevista cobra e o que fica quando a tecnologia da moda troca.

LeetCode é ferramenta, não fim. Use para fortalecer fundamento, não para decorar solução. Quem decora solução quebra no primeiro problema diferente; quem entende o padrão resolve problema que nunca viu.

## O que estudar, em ordem

Progressão gradual: cada bloco prepara o próximo. Não pule para programação dinâmica sem dominar recursão, nem para grafo sem dominar busca.

1. **Complexidade e Big O**: tempo e espaço, como estimar antes de codar e como otimizar depois.
2. **Arrays e strings**: percorrer, contar frequência, prefix sum.
3. **Hash table**: o truque de trocar tempo por memória, presença e contagem em O(1).
4. **Two pointers e sliding window**: os dois padrões que mais aparecem em entrevista.
5. **Stack e queue**: parênteses, monotonic stack, fila para busca em largura.
6. **Linked list**: ponteiro, inverter, detectar ciclo, dois ponteiros em velocidades diferentes.
7. **Binary search**: não só em array ordenado, também em espaço de resposta.
8. **Árvores**: DFS e BFS, recursão, BST, travessias.
9. **Heap**: top K, mediana em fluxo, merge de listas ordenadas.
10. **Grafos**: BFS para menor caminho sem peso, DFS para conectividade, ordenação topológica, Dijkstra.
11. **Backtracking**: escolher, explorar, desfazer. Subconjuntos, permutações, busca em grade.
12. **Programação dinâmica**: estado, transição e caso base. Comece top-down com memoização, depois bottom-up.
13. **Intervalos e greedy**: merge de intervalos, escolhas locais que levam ao ótimo.

Em cada bloco, resolva vários problemas do mesmo padrão em sequência até reconhecer o padrão só de ler o enunciado. Depois misture, porque a entrevista não avisa o tema.

## Como treinar cada problema

Prática deliberada é prática consistente e focada, com propósito. Não é abrir problema aleatório e torcer.

1. **Leia o enunciado em inglês** e reescreva o problema com suas palavras. Se não consegue explicar simples, não entendeu ainda.
2. **Desenhe.** Exemplo pequeno na mão ou na tela, passo a passo. Explicação visual destrava o que texto não destrava.
3. **Comece pela força bruta** e diga a complexidade dela. Solução lenta certa vale mais que solução ótima imaginada.
4. **Nomeie o padrão** antes de codar: isto é sliding window, isto é BFS, isto é hash map. Nomear é reconhecer, e reconhecer é metade da entrevista.
5. **Code falando em voz alta, em inglês.** Na entrevista você pensa em voz alta; treine do mesmo jeito, comunicando a estratégia enquanto escreve.
6. **Teste os casos de borda**: vazio, um elemento, duplicado, valor máximo.
7. **Feche com a complexidade** de tempo e espaço da sua solução, e o que faria para otimizar.
8. **Travou de verdade?** Depois de um tempo honesto tentando, estude a solução, entenda linha a linha, feche e refaça sozinho. Ler solução sem refazer é ilusão de aprendizado.
9. **Revise dias depois.** Refaça o problema sem olhar a solução. Se travou de novo, o padrão ainda não entrou, e é ele que volta para a fila de treino.

## Erros que atrasam

- Decorar solução em vez de entender padrão.
- Só fazer easy para inflar número de resolvidos. Número não passa em entrevista, padrão sim.
- Pular fundamento e ir direto para problema difícil, travando sem saber por quê.
- Copiar resposta de IA ou de editorial sem refazer sozinho depois.
- Treinar só quando dá vontade. Vontade é péssima treinadora; disciplina é o jeito.
- Esquecer o resto: LeetCode sozinho não contrata ninguém. Portfólio sólido, inglês e persistência fecham o pacote.

## Referências

- [Canal do Augusto Galego no YouTube](https://www.youtube.com/@GutoGalego): algoritmos, estruturas de dados, LeetCode e carreira internacional, com explicações visuais e desenho na tela.
- [augustogalego.com](https://www.augustogalego.com): cursos e artigos, incluindo o de estruturas de dados e algoritmos com LeetCode.
- [Desafios técnicos](desafios-tecnicos.md): a lista de exercícios nível entrevista deste playbook, para aplicar o método.
