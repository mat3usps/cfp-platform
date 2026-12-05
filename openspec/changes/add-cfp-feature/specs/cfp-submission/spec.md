## ADDED Requirements

### Requirement: Submissão de proposta de palestra
O sistema SHALL aceitar a submissão de uma proposta contendo `name`, `email`, `talkTitle` e `isGDE`, e SHALL responder com um `SpeakerDTO` completo, incluindo um `id` gerado pelo servidor.

#### Scenario: Payload válido
- **WHEN** um cliente envia `POST /api/cfp/submissions` com todos os campos válidos
- **THEN** o servidor responde `201` com um `SpeakerDTO` contendo `id` e os dados enviados

#### Scenario: Payload inválido
- **WHEN** o corpo tem e-mail malformado, campo obrigatório vazio ou campo desconhecido
- **THEN** o servidor responde `400` com as mensagens de validação

### Requirement: Bloqueio de envio inválido no formulário
O formulário SHALL manter o botão de envio desabilitado enquanto houver campos inválidos ou um envio em andamento.

#### Scenario: Estado inicial
- **WHEN** o formulário é aberto
- **THEN** os campos de texto estão vazios, `isGDE` é falso e o botão de envio está desabilitado

#### Scenario: Formulário válido
- **WHEN** todos os campos são preenchidos corretamente
- **THEN** o botão de envio fica habilitado

### Requirement: Acessibilidade do formulário
O formulário SHALL expor rótulos, estados de erro e status de envio a tecnologias assistivas conforme WAI-ARIA.

#### Scenario: Erro de campo
- **WHEN** um campo está inválido
- **THEN** ele possui `aria-invalid="true"` e `aria-describedby` apontando para uma mensagem com `role="alert"`
