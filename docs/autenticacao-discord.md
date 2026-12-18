# Autenticação pelo Discord

A comunidade é fechada, então a porta de entrada da plataforma é o Discord. Só entra quem faz parte do AceleraDev. O padrão é o mesmo que já funciona no AceleraPages.

## Fluxo de entrada

1. A pessoa clica em entrar com Discord.
2. O backend faz o fluxo OAuth2 do Discord e recebe a identidade dela.
3. O backend confere se ela é membro do servidor do AceleraDev.
4. Não sendo membro, o acesso é negado com mensagem clara: a plataforma é da comunidade.
5. Sendo membro, o backend cria ou atualiza o usuário local e abre a sessão.

## Regras

- Guardar o mínimo: id do Discord, nome de usuário e avatar. Sem senha própria.
- Sessão com expiração e cookie seguro.
- Associação com a comunidade reconferida a cada login. Quem sair do servidor perde o acesso.
- Segredos do app do Discord só em variável de ambiente, nunca no repositório.
- Cargos do Discord podem virar papéis na plataforma depois, como quem publica ou revisa conteúdo. Decisão futura.

## O que fica público e o que fica fechado

Decisão aberta, com recomendação inicial: página inicial pública apresentando a plataforma, conteúdo completo e IA só para membros. A alternativa é fechar tudo, inclusive a apresentação.

O repositório de documentação é público por escolha do projeto. Isso não abre a plataforma: documentação de ideia é uma coisa, acesso ao produto e à IA é outra.

## Cuidados

- Mensagem de acesso negado precisa orientar, não só bloquear: explicar que é uma comunidade fechada e onde saber mais.
- Erro do Discord não pode virar tela quebrada. Falha de login tem caminho de volta.
- Nenhum dado do Discord além do necessário é coletado ou compartilhado.
