# 05 — Proposta de Evolução, MVP e Análise de Impacto

## 1. Proposta de Evolução (Seção 6.1)

- **Issue de referência:** [Issue #1367 — *Reopened tickets use "updated" email templates and skip submitter notification*](https://github.com/django-helpdesk/django-helpdesk/issues/1367) (aberta em `2026-08-04`, status: *open*).
- **Problema:** Quando um ticket fechado ou resolvido é reaberto (`Ticket.REOPENED_STATUS`) por um agente sem adicionar um comentário, o sistema utiliza os templates genéricos `updated_*` (com assunto `"(Updated)"` em vez de `"(Reopened)"`) e, com as configurações padrão (`HELPDESK_NOTIFY_SUBMITTER_FOR_ALL_TICKET_CHANGES = False`), **não envia nenhuma notificação por e-mail ao solicitante** informando que o chamado foi reaberto.
- **Usuário afetado:**
  - **Solicitantes (Clientes):** Ficam sem aviso de que seu ticket voltou a ficar ativo quando não há comentário adicional na reabertura, ou recebem assunto genérico de atualização.
  - **Agentes (Staff) e CCs:** Recebem e-mails com assunto `"(Updated)"` em vez de `"(Reopened)"`, dificultando a triagem de reaberturas na caixa de entrada.
- **Evidência no projeto:**
  - `src/helpdesk/update_ticket.py` (linhas 260–268): `get_email_template_prefix()` trata apenas `Ticket.RESOLVED_STATUS` (`"resolved_"`) e `Ticket.CLOSED_STATUS` (`"closed_"`), caindo no `else` (`"updated_"`) quando `follow_up.new_status == Ticket.REOPENED_STATUS`.
  - `src/helpdesk/update_ticket.py` (linhas 200–206): a condição de envio ao solicitante sem comentário exige `follow_up.new_status in (Ticket.RESOLVED_STATUS, Ticket.CLOSED_STATUS)`, ignorando silenciosamente `Ticket.REOPENED_STATUS`.
  - `src/helpdesk/fixtures/emailtemplate.json`: não possui registros para a família `reopened_*` (`reopened_submitter`, `reopened_cc`, `reopened_owner`).
- **Solução proposta:**
  1. Atualizar `get_email_template_prefix()` em `src/helpdesk/update_ticket.py` para retornar `"reopened_"` quando `follow_up.new_status == Ticket.REOPENED_STATUS`.
  2. Incluir `Ticket.REOPENED_STATUS` na tupla de verificação de notificação ao solicitante na linha 204 de `src/helpdesk/update_ticket.py`.
  3. Adicionar os templates padrão `reopened_submitter`, `reopened_cc` e `reopened_owner` (sem `locale`, como fallback global) em `src/helpdesk/fixtures/emailtemplate.json`.
- **Benefício esperado:** Comunicação consistente e imediata ao solicitante e à equipe sempre que um chamado for reaberto, alinhando o comportamento de `REOPENED` ao que já existe para `RESOLVED` e `CLOSED`.
- **Prioridade:** **Média-Alta** (impacta diretamente a confiabilidade das notificações e a experiência do cliente).

---

## 2. Produto Mínimo Viável — MVP (Seção 6.2)

- **O que será desenvolvido no MVP:**
  1. Ajuste em `get_email_template_prefix()` (`src/helpdesk/update_ticket.py`) para retornar `"reopened_"` para `Ticket.REOPENED_STATUS`.
  2. Inclusão de `Ticket.REOPENED_STATUS` na guarda de notificação ao solicitante (`src/helpdesk/update_ticket.py`, linha 204).
  3. Adição dos templates fallback (em inglês, `locale: null`) `reopened_submitter`, `reopened_cc` e `reopened_owner` na fixture `src/helpdesk/fixtures/emailtemplate.json`.
  4. Testes automatizados validando que a reabertura pública sem comentário dispara e-mail ao solicitante usando o prefixo `"reopened_"` e assunto `"(Reopened)"`.
- **Qual valor será entregue:** Solicitantes passam a ser notificados automaticamente na reabertura de chamados (mesmo sem comentário), com templates semânticos dedicados.
- **O que ficará fora do MVP:**
  - Traduções da família `reopened_*` para os demais idiomas de `emailtemplate.json` (ficam a cargo do fluxo de tradução do Transifex).
  - Migração de dados automática (`RunPython`) para instalações já em produção que não recarregam a fixture inicial (documentável nas notas de upgrade).
- **Justificativa das escolhas:** As traduções e migrações de dados em bancos legados aumentam o escopo e o risco de conflito; o recorte no `update_ticket.py` + fallback sem `locale` na fixture + testes unitários resolve o bug central com risco mínimo e verificação imediata.

---

## 3. Análise de Impacto (Seção 6.3)

| Camada / Artefato | Impacto Previsto |
| :--- | :--- |
| **Módulos / Lógica de Negócio** | `src/helpdesk/update_ticket.py` (L204 e L260–268) e `src/helpdesk/email.py` (`send_info_email`, L749–765). |
| **Classes / Modelos** | `Ticket` e `EmailTemplate` (`src/helpdesk/models.py`): nenhuma alteração de campo necessária. |
| **Pacotes** | Pacote `helpdesk` (`update_ticket.py`, `email.py`, `migrations/` e `fixtures/`). |
| **Componentes / E-mail** | `ticket.send()` (`models.py`) passa a buscar `reopened_submitter`, `reopened_cc` e `reopened_owner` em `EmailTemplate`. |
| **Banco de dados** | Migration de dados `0044_create_email_template_for_reopened.py` (`RunPython` + `get_or_create`) para popular instalações existentes sem alterar schema de tabelas. |
| **APIs** | Endpoints que chamam `update_ticket()` ou alteram status para `REOPENED_STATUS` passam a disparar a nova notificação automaticamente. |
| **Interfaces (Templates)** | Templates de e-mail em `src/helpdesk/fixtures/emailtemplate.json` (adicionando os 3 templates `reopened_*`). |
| **Testes** | Novos testes em `tests/` (complementando `tests/test_email_notifications.py`). |
| **Documentação** | Possível nota em `docs/upgrade.rst` orientando operadores existentes a cadastrar ou carregar os templates `reopened_*`. |
