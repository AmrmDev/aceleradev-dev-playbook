# Arquitetura e system design

Desafios de desenho de sistemas do jeito que caem em entrevista: problema aberto, pouco tempo e avaliação do raciocínio, não de uma resposta única certa.

## Roteiro para responder

1. **Clarifique**: usuários, volume, leitura contra escrita, o que é essencial na primeira versão.
2. **Estime**: ordem de grandeza de requisições, dados e crescimento. Conta simples, sem precisão falsa.
3. **Desenhe o caminho principal**: cliente, API, serviço, banco, fila quando fizer sentido.
4. **Aprofunde um ponto**: o gargalo mais provável do desenho.
5. **Trade-offs**: o que sua escolha ganha, o que ela custa e quando você mudaria.

## Temas que mais caem

- API escalável: load balancer, instância sem estado, cache, paginação.
- Fila e processamento assíncrono: pico de tráfego, retry, mensagem duplicada, idempotência.
- Banco de dados: índice, replicação, leitura contra escrita, particionamento quando o volume pede.
- Cache: onde entra, invalidação, consistência eventual.
- Sistema global: latência entre regiões, replicação, disponibilidade regional, disaster recovery.
- Observabilidade e resiliência: log, métrica, trace, timeout, circuit breaker, degradação graciosa.

## Conceitos para saber explicar

Escalabilidade, disponibilidade, consistência, latência, throughput, cache, mensageria, idempotência, race condition e trade-off. Cada conceito com um exemplo concreto vale mais do que a definição decorada.

## Erros comuns

- Desenhar a arquitetura final sem perguntar o tamanho do problema.
- Colocar fila, cache e microsserviço em tudo, sem dizer que problema cada um resolve.
- Ignorar falha: o que acontece quando o banco cai, a fila atrasa ou a requisição repete.
- Não falar de custo. Arquitetura distribuída não é automaticamente escalável nem barata.

## Exercício da seção

Pegue um sistema que você já construiu e explique em inglês, em cinco minutos: problema, desenho, gargalo, trade-off principal e o que você faria diferente com dez vezes mais usuários.
