# Backend, IA e autenticação

Ideias de backend da plataforma. Ainda é documentação de produto e arquitetura, sem código.

## Visão geral

O backend tem três responsabilidades principais:

1. **Autenticação fechada pelo Discord**: só entra quem faz parte da comunidade AceleraDev.
2. **IA com RAG sobre o conteúdo da plataforma**: responde dúvidas das pessoas usando o material que a comunidade publicar, com referência às fontes.
3. **Perguntas personalizadas pelo objetivo da pessoa**: a partir do objetivo selecionado, a IA gera um conjunto de perguntas de preparação sob medida.

Não é treinar um modelo próprio do zero. A ideia é usar um modelo de linguagem existente com RAG (Retrieval-Augmented Generation): o conteúdo aprovado da plataforma é indexado, os trechos relevantes são recuperados a cada pergunta e o modelo responde a partir deles. Quando o conteúdo muda, o índice é atualizado, sem precisar retreinar nada.

## Autenticação pelo Discord

A comunidade é fechada, então a porta de entrada é o Discord, no mesmo padrão que já funciona no AceleraPages.

Fluxo:

1. A pessoa clica em entrar com Discord.
2. O backend faz o fluxo OAuth2 do Discord e recebe a identidade dela.
3. O backend confere se ela é membro do servidor (guild) do AceleraDev.
4. Se não for membro, o acesso é negado com uma mensagem clara explicando que a plataforma é da comunidade.
5. Se for membro, o backend cria ou atualiza o usuário local e abre a sessão.

Regras e cuidados:

- Guardar o mínimo: id do Discord, nome de usuário e avatar. Sem senha própria na plataforma.
- Sessão com expiração e cookie seguro. A associação com a comunidade é reconferida a cada login, para quem sair do servidor perder o acesso.
- Cargos do Discord podem virar papéis na plataforma depois, por exemplo quem pode publicar conteúdo ou revisar material. Isso é decisão futura, não entra no primeiro corte.
- Decisão aberta: a página inicial pode ser pública, com o conteúdo completo e a IA só para membros, ou a plataforma inteira fica fechada. A recomendação inicial é landing pública e o resto só para membros.

## Objetivo da pessoa

Depois de entrar, a pessoa seleciona o objetivo dela. É esse objetivo que personaliza a experiência, sem precisar subir currículo.

Opções iniciais:

1. **Europa presencial**: morar na Europa e trabalhar presencial ou híbrido. Envolve visa sponsorship e relocation.
2. **Europa remoto do Brasil**: trabalhar para empresa europeia ou internacional morando no Brasil. Envolve remoto internacional, EOR e fuso.
3. **Europa morando lá, remoto**: morar na Europa e trabalhar remoto. Envolve residência no país e trabalho distribuído.

A lista final de objetivos é uma decisão aberta. Outras informações, como nível, stack principal e nível de inglês, podem entrar depois como campos opcionais para refinar ainda mais as perguntas.

## IA com RAG: tirando dúvidas

A pessoa pergunta em linguagem natural e a IA responde a partir do conteúdo da plataforma: artigos, perguntas frequentes, desafios, guias de carreira e material de mercado internacional.

Como funciona:

1. O conteúdo aprovado é dividido em trechos e indexado com metadados: categoria, nível, objetivo relacionado e fonte.
2. Ao receber uma dúvida, o backend recupera os trechos mais relevantes.
3. O modelo responde usando esses trechos e cita as seções de origem, para a pessoa poder ler o material completo.
4. Se o conteúdo não cobre a dúvida, a IA diz que não sabe e sugere onde perguntar na comunidade, em vez de inventar resposta.

Guardrails:

- Responder só com base no conteúdo indexado e no conhecimento geral seguro, deixando claro o que veio de onde.
- Nada de promessa de emprego, visto ou relocation.
- Nada de informação confidencial de empresa no índice. Só entra conteúdo revisado e aprovado.
- Limite de uso por pessoa, para controlar custo e abuso.
- Registro de perguntas sem resposta boa, para virar pauta de conteúdo novo. Esse é um dos maiores valores do RAG aqui: ele mostra o que a comunidade quer saber e ainda não tem material.

## IA gerando perguntas pelo objetivo

Fluxo:

1. A pessoa seleciona o objetivo e confirma o envio.
2. O backend recebe o objetivo e recupera do índice o conteúdo mais relevante para ele.
3. A IA gera um conjunto de perguntas de preparação para aquela pessoa, misturando as frentes da plataforma: técnicas, comportamentais, de carreira, desafios técnicos e system design.
4. Cada pergunta vem com o porquê dela, o nível de dificuldade e a referência ao conteúdo de apoio.

O objetivo muda o foco das perguntas. Exemplos:

- **Europa presencial**: mais peso em visa sponsorship, relocation, apresentação pessoal, perguntas comportamentais e preparação para processo seletivo europeu.
- **Europa remoto do Brasil**: mais peso em comunicação assíncrona, inglês escrito e falado, trabalho com fuso diferente, EOR e como se vender para empresa que nunca vai te ver pessoalmente.
- **Europa morando lá, remoto**: mistura dos dois, com residência no país, trabalho distribuído e presença na comunidade local.

Evolução natural, para uma fase seguinte: a pessoa responde às perguntas geradas, a IA avalia a resposta com base no conteúdo e aponta os gaps, fechando o ciclo de mock interview. O primeiro corte é só gerar as perguntas.

## Componentes do backend

- **API**: autenticação, perfil e objetivo, chat de dúvidas, geração de perguntas.
- **Ingestão de conteúdo**: pipeline que lê o conteúdo aprovado, divide em trechos, gera os embeddings e atualiza o índice a cada publicação.
- **Índice vetorial**: onde os trechos e embeddings ficam para busca por relevância.
- **Provedor de modelo de linguagem**: atrás de uma interface própria, para poder trocar de provedor sem reescrever a plataforma.
- **Banco de dados**: usuários, objetivos, conversas, conjuntos de perguntas gerados e feedback.
- **Observabilidade e custo**: logs das chamadas de IA, custo por pessoa, perguntas sem resposta e avaliação de qualidade das respostas.

Esboço de rotas, só para dar forma à ideia:

- `GET /auth/discord` e callback do OAuth2
- `GET /me`
- `PUT /me/objective`
- `POST /ai/chat` para tirar dúvidas
- `POST /ai/questions/generate` para gerar perguntas pelo objetivo
- `GET /ai/questions` para ver os conjuntos já gerados

## Privacidade e segurança

- Dados pessoais mínimos e só para operar a plataforma.
- Objetivo e conversas da pessoa não são compartilhados com outros membros.
- Conteúdo enviado por usuários não entra no índice automaticamente. Só material revisado.
- Proteção contra prompt injection: instrução do sistema separada do conteúdo recuperado e da pergunta da pessoa.
- Segredos do Discord e do provedor de IA só em variáveis de ambiente, nunca no repositório.

## Decisões abertas

1. Provedor do modelo de linguagem e do modelo de embeddings.
2. Onde fica o índice vetorial e qual banco usar.
3. Linguagem e hospedagem do backend.
4. Lista final de objetivos e se nível, stack e inglês entram já no cadastro.
5. Landing pública com conteúdo fechado, ou plataforma inteira fechada?
6. A geração de perguntas já nasce com resposta e avaliação da IA, ou isso fica para a fase seguinte?
7. Limites de uso da IA por pessoa e orçamento mensal aceitável.
