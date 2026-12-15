# Conteúdo

Mapa inicial de categorias, artigos e materiais. É um backlog vivo: artigo entra quando tem exemplo concreto e aplicação prática, não para preencher categoria.

## Interviews: The Interview Playbook

Prepare-se para entrevistas técnicas e comportamentais com perguntas reais, raciocínio estruturado e exemplos de respostas.

### As perguntas que mais me travaram em entrevistas

O maior desafio nem sempre é técnico. Perguntas abertas sobre a própria experiência podem ser mais difíceis do que parecem.

- Tell me a little bit about yourself.
- Walk me through your experience with [technology/project].
- Tell me about a challenging technical problem you solved.
- Why are you interested in this position?

Pontos: apresentação profissional de 60 a 90 segundos; experiência, responsabilidades, tecnologias e resultados; exemplos relevantes para a vaga; não listar tecnologias sem contexto; treinar em voz alta e em inglês.

Exercício: gravar uma apresentação de 90 segundos, assistir e avaliar clareza, objetividade e capacidade de comunicar valor.

### Idempotência: uma pergunta que todo backend developer deveria saber responder

Cenário: o servidor recebe duas requisições simultâneas para a mesma operação. Como evitar efeitos duplicados ou inconsistentes?

Conceitos: idempotência, race condition, atomicidade, idempotency key, transações, optimistic locking, unique constraints, retry e tratamento de falhas.

Exemplo: o cliente solicita um pagamento, dá timeout e tenta de novo. Sem proteção, a aplicação pode iniciar um segundo processamento.

Estratégias: gerar e validar uma chave de idempotência; persistir a chave com constraint de unicidade; associar a chave ao resultado da operação; controlar concorrência e transações; considerar duplicidade também no processamento assíncrono.

Perguntas para praticar:

1. What is idempotency?
2. What is a race condition?
3. What happens when two API requests update the same resource simultaneously?
4. How would you prevent duplicate payment processing?
5. How would you handle concurrent updates in a distributed system?

### Como estruturar respostas técnicas em entrevistas

Framework: Context, Problem, Solution, Trade-offs, Example.

Não basta decorar definições. É preciso mostrar que entende o problema, sabe avaliar alternativas e consegue justificar decisões.

Materiais complementares: banco de perguntas técnicas, roteiro de apresentação pessoal, checklist pré-entrevista, lista de perguntas comportamentais, framework de respostas e simulações de entrevistas.

## English: English for Engineers

Comunicar decisões técnicas, explicar código e participar de entrevistas internacionais.

### Como desenvolver confiança para entrevistas em inglês

Três pilares:

1. **Mock interviews**: simular entrevistas reais, responder em voz alta, não consultar respostas prontas, avaliar clareza, fluidez, vocabulário, organização e objetividade, repetir as perguntas difíceis.
2. **Active thinking explanation**: narrar em inglês o que está fazendo enquanto programa, por que escolheu a abordagem, hipóteses durante a investigação de bugs, explicação de algoritmos e decisões arquiteturais. Inglês como ferramenta de trabalho, não só matéria de estudo.
3. **Gap tracking**: registrar as dificuldades da prática, como respostas prolixas, vocabulário técnico limitado, dificuldade para explicar arquitetura, hesitação e respostas comportamentais desorganizadas, e acompanhar a evolução de cada uma.

Perguntas para praticar: Tell me about yourself; Describe a challenging technical problem you solved; How would you design a scalable API?; Tell me about a time you disagreed with a technical decision; How do you handle production incidents?

### Use IA para praticar inglês

Ideia: usar um assistente de IA como parceiro de prática, com perguntas ao longo do dia. Distribuição sugerida: manhã, pergunta comportamental; meio-dia, conceito técnico; tarde, system design; noite, pergunta de entrevista em inglês. A disponibilidade e as funcionalidades dependem da ferramenta e das configurações de cada pessoa.

Prompt sugerido:

```text
Act as my technical interviewer. I am a backend software engineer
preparing for international job interviews.

Send me one question at a time, covering:
- Behavioral interviews.
- Backend engineering.
- System Design.
- AWS and distributed systems.

Ask me to answer in English. After each response, evaluate my grammar,
technical vocabulary, clarity, conciseness and reasoning.

Identify my weaknesses, suggest a better answer and ask a follow-up
question.

Keep the difficulty progressively increasing.
```

Materiais complementares: English Interview Kit, glossário de backend em inglês, exercícios de comunicação técnica, banco de perguntas para mock interviews e expressões úteis para reuniões e code reviews.

## Learning: Learn With Purpose

Construir uma base técnica sólida e desenvolver pensamento de engenharia.

### Se eu começasse a programar hoje, estudaria assim

1. **Fundamentos**: lógica, estruturas de dados, algoritmos, complexidade de tempo e espaço, orientação a objetos, fundamentos de computação.
2. **Construção de software**: uma linguagem principal, APIs REST, SQL e NoSQL, autenticação e autorização, testes automatizados, Git, Linux, tratamento de erros.
3. **Pensamento de engenharia**: system design, escalabilidade, disponibilidade, consistência, cache, mensageria, observabilidade, resiliência.
4. **Aplicação prática**: projetos que conectam os conceitos, com autenticação, persistência, testes, deploy e decisões documentadas.

As etapas não são rígidas. O aprendizado é iterativo: fundamentos, construção, problemas reais e volta aos conceitos conforme a necessidade.

### Pare de colecionar cursos

Ciclo: estude um conceito, implemente algo com ele, encontre problemas, consulte a documentação, corrija a implementação e explique o que aprendeu. Curso concluído não é conhecimento adquirido. O aprendizado termina em aplicação.

Materiais complementares: roadmap de estudos, checklist de fundamentos, plano de evolução técnica, template de acompanhamento de estudos e sugestões de projetos por nível.

## Career: Own Your Career

Presença profissional, autonomia e capacidade de gerar valor dentro de uma equipe.

### Os primeiros 90 dias começam nos primeiros minutos

A percepção profissional começa antes de entrar na empresa. Antes da entrevista: pesquisar a empresa, o produto, a área, o time e quem vai entrevistar; identificar desafios do negócio; preparar perguntas relevantes. Depois de entrar: entender os objetivos do time, procurar onde contribuir, pedir feedback, compartilhar conhecimento e não esperar sempre receber instruções. Proatividade não é fazer tudo sem alinhamento: é identificar oportunidades, comunicar ideias e assumir responsabilidade.

### Seja alguém cuja ausência é percebida

Existe diferença entre executar uma tarefa e assumir responsabilidade por uma entrega: ajudar a resolver problemas, compartilhar conhecimento, cuidar da qualidade, identificar riscos antes de virarem incidentes e se interessar pelo negócio. Presença que agrega, sem centralizar conhecimento.

### Como se vender profissionalmente sem parecer arrogante

Comunicar impacto, não listar tecnologias.

- Fraco: "Trabalhei com AWS e Go."
- Melhor: "Developed an asynchronous payment processing solution using Go and AWS, improving the automation of refund operations."

Contextualizar o problema, explicar a contribuição individual, citar tecnologias como parte da solução e apresentar resultados quando houver dados verificáveis.

Materiais complementares: template de apresentação pessoal, roteiro STAR, checklist dos primeiros 90 dias, guia de networking, guia para conversar com recrutadores e exemplos de descrição de experiência no currículo.

## Engineering: Beyond The Code

Ir além da implementação e pensar em sistemas completos.

### Idempotência em sistemas financeiros

Em sistemas financeiros, não basta a API responder certo. É preciso pensar em falha e concorrência: timeout com retry do cliente, dois processos simultâneos, mensagem duplicada no consumidor e falha parcial da operação. Conceitos: idempotência, transações, concorrência, retries, deduplicação, consistência e processamento assíncrono.

### Escalabilidade global e system design

Uma plataforma atendendo vários países precisa considerar latência entre regiões, disponibilidade regional, replicação, load balancing, consistência dos dados, disaster recovery, segurança e observabilidade. Arquitetura distribuída não é automaticamente escalável: cada decisão tem trade-offs.

### Code review como ferramenta de evolução

Code review não é caçar erro de sintaxe. Pontos de análise: legibilidade, responsabilidade das funções, acoplamento, tratamento de erros, segurança, performance, testabilidade e manutenibilidade. Também: comentários construtivos, receber críticas, separar preferência pessoal de problema técnico e discutir alternativas sem pessoalizar a revisão.

### AWS na prática: construa seu próprio ambiente

Projeto sugerido: Serverless Payment API, com API Gateway, Lambda e DynamoDB. Desafios: idempotência, testes automatizados, infraestrutura com Terraform, logs e métricas, tratamento de falhas e documentação da arquitetura. Objetivo: aprender o que cada serviço resolve e o que aparece quando os componentes se integram.

### Aprenda com problemas reais de backend

Estudos de caso inspirados em experiências profissionais, sempre sem informação interna ou sensível de empresa:

1. Processamento assíncrono de reembolsos Pix: Go, goroutines, S3, DynamoDB, lote, retries e observabilidade.
2. Geração de QR Codes Pix: APIs, orquestração, integração entre serviços e confiabilidade.
3. Eventos de pagamento: SQS, SNS, consumidores assíncronos e processamento de mensagens.
4. Confirmação de pagamentos: Lambda, webhooks, integração e tratamento de falhas.
5. Contingência de pagamentos: resiliência, disponibilidade e recuperação.

Cada estudo de caso apresenta contexto, problema, arquitetura, decisões e aprendizados.

Materiais complementares: exercícios de system design, diagramas de arquitetura, checklist de code review, projeto serverless e estudos de caso.

## Global: Go Global

Trabalhar com empresas globais, processos seletivos internacionais e oportunidades remotas ou com relocation. O detalhamento está em [Preparação para a primeira vaga gringa](preparacao-vaga-gringa.md).

## Resources: The Developer Toolkit

Biblioteca de recursos para estudar, praticar e organizar a evolução profissional.

Recursos externos iniciais:

- [LeetCode](https://leetcode.com/): algoritmos, estruturas de dados e preparação para entrevistas técnicas.
- Template Produtivo do AceleraDev: organização de rotina, acompanhamento de estudos, Pomodoro e controle de evolução. Link entra quando estiver autorizado para publicação.
- [Curso em Vídeo](https://www.cursoemvideo.com/): indicação gratuita para iniciantes.
- [Alura](https://www.alura.com.br/): cursos e trilhas para quem tem orçamento. Qualquer cupom só é publicado depois de conferir as condições vigentes.

Materiais próprios para desenvolver, aos poucos, sem precisar de todos no lançamento:

1. Technical Interview Questions (PDF)
2. English Interview Kit (PDF)
3. Backend Engineering Roadmap (PDF)
4. First 90 Days Checklist (PDF)
5. International CV Template (DOCX)
6. Mock Interview Tracker (planilha)
7. Study Planner (template)
8. System Design Practice (exercícios)
