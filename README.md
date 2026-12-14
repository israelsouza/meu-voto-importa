# Meu Voto Importa

Plataforma que traduz projetos de lei em linguagem simples, mostra argumentos a favor e contra com base em dados oficiais e deixa o cidadão votar.

> Em desenvolvimento. O planejamento completo está em [`docs/PLANEJAMENTO.md`](docs/PLANEJAMENTO.md), e o andamento é acompanhado pelas issues do repositório.

## Estrutura

```
apps/
  web/        # front-end (Next.js)
  api/        # API (NestJS)
  collector/  # coletores de dados abertos (Câmara, Senado) + pipeline de IA
packages/
  shared/     # tipos e utilitários compartilhados
docs/         # planejamento e decisões
```

## Stack

Next.js · NestJS · PostgreSQL (Supabase) · Supabase Auth · Claude API · Cloudflare · GitHub Actions · Turborepo + pnpm

## Requisitos

- Node.js 24 (ver `.nvmrc`)
- pnpm 11
