## Context

Workspace Nx com `api/` (NestJS 12, Jest), `frontend/` (Angular 22.2, runner `@angular/build:unit-test` com Vitest) e `shared-types/` (alias `@cfp-platform/shared-types`). `SpeakerDTO` já existe e é exportado:

```
SpeakerDTO { id: string; name: string; email: string; talkTitle: string; isGDE: boolean }
```

## Goals / Non-Goals

**Goals**
- Submissão ponta a ponta usando o mesmo contrato `SpeakerDTO` nos dois lados.
- Validação no servidor via `class-validator`; bloqueio de envio inválido no cliente.
- Acessibilidade WAI-ARIA e testes unitários obrigatórios.

**Non-Goals**
- Persistência real, autenticação, e-mail, moderação (ver proposal).

## Desvios em relação ao pedido original

| Pedido | Realidade / decisão | Motivo |
|---|---|---|
| `apps/frontend`, `apps/backend` | `frontend/` e `api/` na raiz | Estrutura atual do workspace |
| Angular 21 | Angular 22.2 (já instalado) | Não rebaixar a versão |
| `@nestjs/class-validator` | `class-validator` + `class-transformer` | Pacote oficial e mantido; o `@nestjs/*` é um fork antigo (0.13.x) |
| Testes de front com Jest | Vitest nativo do Angular | Já configurado; Jest ficaria só no `api`. Evita `jest-preset-angular` |

## Decisões

### 1. Contrato compartilhado
`SpeakerDTO` é uma interface (sem decorators). O backend cria `CreateSpeakerDto` (classe) que `implements Omit<SpeakerDTO, 'id'>`, garantindo o contrato em compile-time. O `id` é gerado no servidor (`crypto.randomUUID()`), portanto não faz parte do corpo do request. A resposta é um `SpeakerDTO` completo. O frontend envia `Omit<SpeakerDTO,'id'>` e tipa a resposta como `SpeakerDTO`.

### 2. Backend
- `POST /api/cfp/submissions` → `201` com `SpeakerDTO`; `400` com lista de erros quando inválido.
- `CreateSpeakerDto`: `@IsString() @IsNotEmpty() name`, `@IsEmail() email`, `@IsString() @IsNotEmpty() @MaxLength(120) talkTitle`, `@IsBoolean() isGDE`.
- `ValidationPipe` global em `main.ts` com `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`.
- `CfpService` guarda submissões em um array em memória. `CfpController` delega ao serviço. `CfpModule` importado em `AppModule`.

### 3. Frontend
- Somente Standalone Components (sem NgModules), `ChangeDetectionStrategy.OnPush`, rota lazy `/cfp` com `loadComponent`.
- `CfpFormComponent` com estado em Signals: `name`, `email`, `talkTitle`, `isGDE`, `submitting`, `status` (`'idle' | 'success' | 'error'`).
- `computed`: `errors` (por campo) e `canSubmit = !submitting() && sem erros`. O botão usa `[disabled]="!canSubmit()"`.
- `CfpService` (`providedIn: 'root'`) usa `HttpClient` (`provideHttpClient()` em `app.config.ts`) e o `proxy.conf.json` existente para `/api`.

### 4. Acessibilidade (WAI-ARIA)
- `<label for>` em todo campo; `aria-required="true"`; `aria-invalid` ligado aos erros; `aria-describedby` apontando para a mensagem de erro; `role="alert"` nas mensagens.
- Região de status com `role="status"` / `aria-live="polite"` para sucesso/erro de envio.
- Botão com `aria-busy` durante o envio; grupo do formulário com `aria-labelledby` no título. Foco move para o primeiro campo inválido ao tentar enviar.

### 5. Estratégia de testes
- **api (Jest + `@nestjs/testing`)**: DTO validado com `validate(plainToInstance(...))` usando **payloads válidos** (e variações válidas, ex.: `isGDE` true/false) e inválidos (e-mail malformado, campos vazios, campo extra); `CfpService` retorna `SpeakerDTO` com `id`; `CfpController` com payload válido retorna o DTO esperado.
- **frontend (Vitest + TestBed)**: estado inicial dos Signals (strings vazias, `isGDE=false`, `submitting=false`, `status='idle'`, `canSubmit()=false`); botão de envio `disabled` com formulário vazio/inválido e habilitado com dados válidos; atributos ARIA presentes; serviço HTTP mockado (`provideHttpClientTesting`).

## Riscos / Trade-offs
- Armazenamento em memória perde dados ao reiniciar: aceitável nesta fase.
- Validação duplicada (cliente e servidor): o servidor é a fonte de verdade; o cliente é conveniência/UX.
- Nova dependência `class-validator` exige compatibilidade com Nest 12 (verificar na instalação).
