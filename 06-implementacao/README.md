# 06 — Implementação Experimental

> **Issue alvo:** [Issue #1367 — *Reopened tickets use "updated" email templates and skip submitter notification*](https://github.com/django-helpdesk/django-helpdesk/issues/1367)

## Evidências da Intervenção Prática

- **Fork no GitHub:** https://github.com/bernardomcma/django-helpdesk
- **Branch dedicada:** `fix/issue-1367-reopened-email-templates`
- **Commit principal:** `41a489e9` (*"fix: use reopened_* email templates and notify submitter on reopen (#1367)"*)
- **Pull Request:** https://github.com/bernardomcma/django-helpdesk/pull/1

## Alterações Realizadas
1. `src/helpdesk/update_ticket.py`:
   - `get_email_template_prefix()` passa a retornar `"reopened_"` para `Ticket.REOPENED_STATUS`.
   - Guarda de notificação ao solicitante passa a incluir `Ticket.REOPENED_STATUS` mesmo sem comentário adicional.
2. `src/helpdesk/fixtures/emailtemplate.json`:
   - Adicionados os templates fallback (`locale: null`) `reopened_cc`, `reopened_owner` e `reopened_submitter`.
3. `tests/test_reopened_email_notifications.py` e `tests/test_email_notifications.py`:
   - Criado teste específico validando o envio de e-mail ao solicitante sem comentário com assunto `"(Reopened)"`, e atualizado `test_update_ticket_default_behaviour` para o novo comportamento esperado.

## Execução dos Testes
Executado localmente com Django `5.2.20`:
```text
python quicktest.py tests.test_reopened_email_notifications tests.test_email_notifications -v 2
Ran 13 tests in 0.902s — OK
```

## Checklist (Seção 7)
- [x] Fork próprio no GitHub (`bernardomcma/django-helpdesk`)
- [x] Branch dedicada (`fix/issue-1367-reopened-email-templates`)
- [x] Commits claros (`41a489e9`)
- [x] Pull Request com descrição da alteração (`#1`)
- [x] Testes executados e passando (13/13)
- [ ] **Revisão (Code Review) realizada pelo outro integrante da dupla (Túlio) no PR #1**
