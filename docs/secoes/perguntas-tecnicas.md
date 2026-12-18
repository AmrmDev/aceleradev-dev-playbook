# Perguntas técnicas

As perguntas técnicas que mais aparecem em entrevistas para vagas internacionais e as que mais travaram quem já passou pelo processo. Cada pergunta do banco segue o mesmo formato: contexto, o que o entrevistador está avaliando, como estruturar a resposta e follow-ups prováveis.

## Como responder bem

Framework simples: **Context, Problem, Solution, Trade-offs, Example**.

Não basta decorar a definição. O entrevistador quer ver se você entende o problema, avalia alternativas e justifica a decisão. Resposta boa tem exemplo concreto da sua experiência, sem inventar nada.

## Temas que mais caem para backend

- **Idempotência e concorrência**: duas requisições simultâneas, retry depois de timeout, como evitar efeito duplicado. Idempotency key, unique constraint, transação, optimistic locking.
- **Filas e tópicos**: diferença entre fila e pub/sub, quando usar cada um, o que acontece com mensagem duplicada ou fora de ordem.
- **Banco de dados**: índice, transação, isolamento, quando SQL e quando NoSQL, como investigar query lenta.
- **Cache**: onde colocar, invalidação, o que acontece quando o cache cai ou fica desatualizado.
- **APIs**: versionamento, paginação, tratamento de erro, timeout, retry com backoff.
- **Observabilidade**: log, métrica e trace, como você investiga um incidente em produção.
- **Testes**: o que testar, pirâmide de testes, teste de integração contra teste unitário.

## Perguntas para praticar em inglês

1. What is idempotency, and where have you used it?
2. What happens when two requests update the same resource at the same time?
3. How would you prevent duplicate payment processing?
4. What is the difference between a queue and a topic?
5. How do you debug a slow endpoint in production?
6. When would you add a cache, and what can go wrong with it?
7. How do you decide between SQL and NoSQL for a new service?

## Exercício da seção

Escolha uma pergunta, responda em voz alta em inglês por até dois minutos, grave e ouça. Depois responda de novo cortando tudo que não ajuda a explicar o problema, a solução e o trade-off.

## Materiais relacionados

- Banco de perguntas técnicas com respostas comentadas.
- Checklist pré-entrevista.
- Simulações de entrevista técnica na seção de mock interview.
