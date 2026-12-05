## 1. Setup

- [ ] 1.1 Instalar `class-validator` e `class-transformer` (verificar compatibilidade com Nest 12)
- [ ] 1.2 Habilitar `ValidationPipe` global em `api/src/main.ts` (`whitelist`, `forbidNonWhitelisted`, `transform`)
- [ ] 1.3 Confirmar que `SpeakerDTO` é importável de `@cfp-platform/shared-types` em `api` e `frontend` (sem alterar o contrato)

## 2. Backend (`api/`)

- [ ] 2.1 Criar `CreateSpeakerDto` (`implements Omit<SpeakerDTO,'id'>`) com decorators do `class-validator`
- [ ] 2.2 Criar `CfpService` (armazenamento em memória, `id` via `crypto.randomUUID()`, retorna `SpeakerDTO`)
- [ ] 2.3 Criar `CfpController` (`POST /api/cfp/submissions`, `201`) e `CfpModule`; importar em `AppModule`
- [ ] 2.4 Testes Jest do DTO: payloads **válidos** (incluindo `isGDE` true e false) passam; e-mail inválido, campos vazios e campo extra falham
- [ ] 2.5 Testes Jest do `CfpService`: payload válido retorna `SpeakerDTO` com `id` único e dados preservados
- [ ] 2.6 Testes Jest do `CfpController` (`Test.createTestingModule`): payload válido retorna o `SpeakerDTO` esperado

## 3. Frontend (`frontend/`)

- [ ] 3.1 Adicionar `provideHttpClient()` em `app.config.ts` e rota lazy `/cfp` em `app.routes.ts`
- [ ] 3.2 Criar `CfpService` (`HttpClient`, tipos `Omit<SpeakerDTO,'id'>` / `SpeakerDTO`)
- [ ] 3.3 Criar `CfpFormComponent` standalone, OnPush, com Signals (`name`, `email`, `talkTitle`, `isGDE`, `submitting`, `status`) e `computed` (`errors`, `canSubmit`)
- [ ] 3.4 Template com WAI-ARIA: `label for`, `aria-required`, `aria-invalid`, `aria-describedby`, `role="alert"`, `role="status"`/`aria-live`, `aria-busy`, foco no primeiro campo inválido
- [ ] 3.5 Teste do estado inicial dos Signals (campos vazios, `isGDE=false`, `submitting=false`, `status='idle'`, `canSubmit()=false`)
- [ ] 3.6 Teste do bloqueio do botão: `disabled` com formulário vazio/inválido, habilitado com dados válidos, desabilitado durante o envio
- [ ] 3.7 Teste de atributos ARIA em campo inválido e do `CfpService` com `provideHttpClientTesting`
- [ ] 3.8 Nota: usar o runner nativo (Vitest via `@angular/build:unit-test`), não Jest, conforme design.md

## 4. Verificação

- [ ] 4.1 `npx nx test api` e `npx nx test frontend` passando
- [ ] 4.2 `npx nx lint api frontend` e `npx nx build api frontend` sem erros
- [ ] 4.3 Teste manual ponta a ponta (`nx serve` de ambos): envio válido retorna 201 e mostra sucesso; inválido é bloqueado
- [ ] 4.4 Checagem manual de acessibilidade (teclado e leitor de tela)
