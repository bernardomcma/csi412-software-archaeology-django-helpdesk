# 06 — Implementação Experimental

> **Issue alvo:** [Issue #1367 — *Reopened tickets use "updated" email templates and skip submitter notification*](https://github.com/django-helpdesk/django-helpdesk/issues/1367)

## Evidências da Intervenção Prática

- **Fork no GitHub:** https://github.com/bernardomcma/django-helpdesk
- **Branch dedicada:** `fix/issue-1367-reopened-email-templates`
- **Commits:**
  - `41a489e9` — *fix: use reopened_* email templates and notify submitter on reopen (#1367)*
  - `0ef880ae` — *fix: add migration 0044, email reopen templates, and comment variable (#1367)* (após Code Review)
  - `4e732bc2` — *fix: only set FollowUp.new_status=REOPENED_STATUS on actual status transition (#1367)* (caso de borda em `email.py`)
- **Pull Request:** https://github.com/bernardomcma/django-helpdesk/pull/1

## Alterações Realizadas
1. `src/helpdesk/update_ticket.py`:
   - `get_email_template_prefix()` passa a retornar `"reopened_"` para `Ticket.REOPENED_STATUS`.
   - Guarda de notificação ao solicitante passa a incluir `Ticket.REOPENED_STATUS` mesmo sem comentário adicional.
2. `src/helpdesk/email.py`:
   - `send_info_email()` passa a selecionar o prefixo `"reopened_"` quando `f.new_status == Ticket.REOPENED_STATUS` na reabertura por resposta de e-mail.
3. `src/helpdesk/fixtures/emailtemplate.json` e `src/helpdesk/migrations/0044_create_email_template_for_reopened.py`:
   - Adicionados os templates fallback (`locale: null`) `reopened_cc`, `reopened_owner` e `reopened_submitter` (incluindo `{{ comment }}`).
   - Criada migration de dados com `RunPython` + `get_or_create()` para instalações existentes.
4. `tests/test_reopened_email_notifications.py` e `tests/test_email_notifications.py`:
   - Testes validando a migration `0044`, reabertura sem comentário, reabertura com `{{ comment }}`, reabertura por e-mail (`send_info_email`) e comportamento padrão.

## Execução dos Testes
Executado localmente com Django `5.2.20`:
```text
python quicktest.py tests.test_reopened_email_notifications tests.test_email_notifications -v 2
Ran 17 tests in 0.291s — OK
```

## Checklist (Seção 7)
- [x] Fork próprio no GitHub (`bernardomcma/django-helpdesk`)
- [x] Branch dedicada (`fix/issue-1367-reopened-email-templates`)
- [x] Commits claros (`41a489e9`, `0ef880ae`, `4e732bc2`)
- [x] Pull Request com descrição da alteração (`#1`)
- [x] Testes executados e passando (17/17)
- [x] Revisão realizada pelo outro integrante da dupla (Túlio) e ajustes aplicados no PR #1
