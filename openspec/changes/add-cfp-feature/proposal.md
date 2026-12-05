## Why

A plataforma ainda não permite que palestrantes submetam propostas de palestra (Call for Papers). O contrato `SpeakerDTO` já existe em `shared-types`, mas nenhum fluxo o utiliza. Este change entrega o primeiro fluxo ponta a ponta: formulário acessível no frontend e endpoint validado no backend.

## What Changes

- **Backend (`api/`, NestJS):** novo módulo CFP com endpoint de submissão, DTO de entrada validado com `class-validator` e `ValidationPipe` global.
- **Frontend (`frontend/`, Angular):** nova página `/cfp` com formulário, usando Standalone Components, Signals para estado e WAI-ARIA para acessibilidade.
- **Shared (`shared-types/`):** nenhuma mudança de contrato. `SpeakerDTO` é apenas consumido por api e frontend.
- **Qualidade:** testes unitários obrigatórios (Jest no api; runner nativo Vitest no frontend).
- **Dependências novas:** `class-validator` e `class-transformer`.

## Capabilities

### New Capabilities
- `cfp-submission`: submissão de uma proposta de palestra por um palestrante, com validação no servidor e formulário acessível no cliente.

### Modified Capabilities
Nenhuma.

## Impact

- `api/src/app/cfp/*` (novo), `api/src/main.ts` (ValidationPipe global), `api/src/app/app.module.ts` (importa o módulo).
- `frontend/src/app/cfp/*` (novo), `frontend/src/app/app.routes.ts` e `app.config.ts` (rota e `provideHttpClient`).
- `package.json`: novas dependências.
- Sem alteração em `shared-types`.

## Out of Scope

Persistência em banco de dados (armazenamento em memória), autenticação, envio de e-mail, moderação/avaliação de propostas, listagem de submissões, i18n.
