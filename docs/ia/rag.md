# IA com RAG sobre o conteúdo

A IA da plataforma responde dúvidas a partir do conteúdo aprovado da comunidade. Não é treinar um modelo próprio: é um modelo de linguagem existente com RAG, recuperação de trechos relevantes antes de responder.

## Como o conteúdo entra

1. Artigo, guia ou material é revisado e aprovado.
2. O texto é dividido em trechos com sentido próprio, sem cortar ideia no meio.
3. Cada trecho ganha metadados: categoria, nível, objetivo relacionado, fonte e versão.
4. Os trechos são indexados para busca por relevância.
5. Quando o conteúdo muda, o índice é atualizado. Conteúdo removido sai do índice.

Só entra material revisado. Pergunta de usuário, rascunho e texto sem revisão não viram fonte.

## Como a resposta é gerada

1. A pessoa faz a pergunta em linguagem natural.
2. O backend recupera os trechos mais relevantes do índice.
3. O modelo responde usando esses trechos e cita as seções de origem.
4. A pessoa pode abrir o material completo a partir da citação.

Se nenhum trecho relevante aparece, a IA diz que o conteúdo ainda não cobre aquilo e sugere perguntar na comunidade. Inventar resposta é o pior comportamento possível aqui.

## Guardrails

- Separar instrução do sistema, conteúdo recuperado e pergunta da pessoa, para reduzir prompt injection.
- Nada de promessa de emprego, visto ou relocation.
- Nada de informação confidencial de empresa no índice.
- Limite de uso por pessoa e controle de custo por chamada.
- Feedback simples em cada resposta, útil ou não útil, para medir qualidade.

## O valor escondido: perguntas sem resposta

Toda dúvida que o conteúdo não cobre é registrada de forma agregada. Essa lista vira a pauta de conteúdo novo da comunidade, porque mostra exatamente o que as pessoas querem saber.

## Avaliação de qualidade

- Conjunto de perguntas de teste com resposta esperada, rodado a cada mudança de modelo ou de índice.
- Checagem de citação: a resposta aponta para trecho que realmente sustenta o que ela afirma?
- Taxa de "não sei" saudável: nem responder tudo inventando, nem recusar o que o conteúdo cobre.

## Decisões abertas

Provedor do modelo de linguagem e de embeddings, onde fica o índice vetorial, tamanho dos trechos e orçamento mensal de uso.
