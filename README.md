# BRDaily

Agregador de newsletters de tecnologia para a comunidade brasileira. Os e-mails chegam no Gmail, o n8n processa, o Gemini classifica por relevância e o resultado aparece em brdaily.com.br.

## Stack

- Automação: n8n self-hosted (Docker) em VPS Locaweb
- IA: Gemini 2.5 Flash
- Banco: Supabase (PostgreSQL, região São Paulo)
- Frontend: Next.js + Tailwind CSS + shadcn/ui
- Deploy: Vercel

## Estrutura

| Pasta | O que guarda |
|---|---|
| `infra/` | docker-compose do n8n e variáveis de ambiente da VPS |
| `supabase/` | scripts SQL do schema (tabelas, trigger, RLS) |
| `n8n/` | export JSON dos workflows |
| `web/` | app Next.js |
| `docs/` | decisões, diagramas e anotações |

## Fases

- [x] 1. Objetivo e escopo do MVP
- [x] 2. Infra: VPS + Docker + n8n
- [ ] 3. Banco: schema no Supabase
- [ ] 4. Pipeline: Gmail - Gemini - Supabase
- [ ] 5. Frontend: lista estilo HackerNews
- [ ] 6. Deploy: Vercel + brdaily.com.br
