# Impact Lab Saúde — App ACS

Web app mobile-first que ajuda Agentes Comunitários de Saúde (ACS) da Prefeitura
do Rio a planejar visitas e capturar informações em campo.

Hackathon **Claude Impact Lab 2026** (Anthropic + Prefeitura do Rio).

## Visão de produto

- O ACS abre o app no celular e vê uma **lista priorizada da semana**.
- Cada paciente vem com **motivo** e cadência sugerida do manual SUS.
- Durante a visita, o ACS preenche um **form contextual** (varia por perfil:
  gestante, hipertenso, criança, pós-urgência).
- O form é gravado em `visitas_capturadas` no Supabase e, em produção, será
  empurrado de volta para o Vitacare.

> O sistema entrega **insumo para decisão**, não substitui o julgamento do ACS.
> Aprendizado de entrevista com ACS: "um sistema nunca vai dar a lista que eu
> realmente vou fazer".

## Stack

- **Frontend:** Next.js (App Router) mobile-first, deploy no Vercel (região
  São Paulo).
- **Backend:** Supabase (Postgres + Auth + REST/Realtime auto-gerado).
- **Dados:** dataset anonimizado da Prefeitura, já carregado no Supabase.
- **Heurísticas:** motor de priorização baseado nos manuais do MS/SUS (sem
  LLM em runtime — decisões clínicas precisam ser auditáveis).

## Para começar (frontend)

Veja **[`docs/SUPABASE.md`](docs/SUPABASE.md)** — explicação completa da
integração: URL, chaves, schema das tabelas, exemplos de queries e onde gravar
os forms preenchidos.

```bash
cp .env.example .env.local
# preencher NEXT_PUBLIC_SUPABASE_URL e NEXT_PUBLIC_SUPABASE_ANON_KEY
pnpm install
pnpm dev
```

## Status

MVP em construção durante o hackathon (24/05).
