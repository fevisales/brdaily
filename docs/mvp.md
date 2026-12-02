# Escopo do MVP

Layout de referência: opção C do canvas "BRDaily - Card vs Lista" (cards estilo Product Hunt com paleta Dracula).

## Funcionalidades

| Área | O que entra |
|---|---|
| Feed | Grade de cards: 3 colunas no desktop, 2 no tablet, 1 no celular |
| Card | Título, resumo, 2 tags de tópico, newsletter de origem, horário, relevância do Gemini, upvote e downvote com contadores separados |
| Filtro | 24h / 48h (padrão) / Semana |
| Paginação | Botão "Carregar mais 9" |
| Busca | Por artigos e tópicos |
| Login | Google e GitHub via Supabase Auth, obrigatório só para votar |
| Lateral | Rank de tópicos e último vídeo de cada canal do YouTube da lista curada |
| LGPD | Política de privacidade e pedido de exclusão de conta |

## Fora do MVP

- Personalização de canais por usuário
- "Upvoted" / "My Stuff"
- Menu lateral esquerdo
- Wilson score na ordenação

## Dados que o pipeline precisa gerar

- Por artigo, o Gemini devolve: nota de relevância, resumo de uma frase e 2 tópicos de uma lista fixa
- Votos: uma linha por voto (+1 / -1), único por usuário e artigo
- YouTube: lista curada de canais, último vídeo lido pelo RSS de cada canal

## Decisões em aberto

- Lista fixa de tópicos
- Ordenação do feed: só relevância ou relevância + votos + idade
