# Prova de Conceito (PoC) — Issue #1367 (`reopened_*` e notificação ao solicitante)

Este documento reúne o código de referência da intervenção experimental para a [Issue #1367](https://github.com/django-helpdesk/django-helpdesk/issues/1367), pronto para ser aplicado no fork da dupla na branch `fix/issue-1367-reopened-email-templates`, testado e revisado via Pull Request.

---

## 1. Alteração em `src/helpdesk/update_ticket.py`

### 1.1 Guarda de notificação ao solicitante (linhas 200–206)

```python
    if helpdesk_settings.HELPDESK_NOTIFY_SUBMITTER_FOR_ALL_TICKET_CHANGES or (
        public
        and (
            follow_up.comment
            or (
                follow_up.new_status
                in (
                    Ticket.RESOLVED_STATUS,
                    Ticket.CLOSED_STATUS,
                    Ticket.REOPENED_STATUS,
                )
            )
        )
    ):
```

### 1.2 Prefixo do template de e-mail (linhas 260–268)

```python
def get_email_template_prefix(reassigned, follow_up: FollowUp) -> str:
    if reassigned:
        return "assigned_"
    elif follow_up.new_status == Ticket.RESOLVED_STATUS:
        return "resolved_"
    elif follow_up.new_status == Ticket.CLOSED_STATUS:
        return "closed_"
    elif follow_up.new_status == Ticket.REOPENED_STATUS:
        return "reopened_"
    else:
        return "updated_"
```

---

## 2. Alteração em `src/helpdesk/fixtures/emailtemplate.json`

Adicionar os 3 registros fallback (`"locale": null`, com `pk` sequencial livre após o último item da fixture) para `reopened_submitter`, `reopened_cc` e `reopened_owner` — exemplo mínimo do `reopened_submitter`:

```json
    {
        "model": "helpdesk.emailtemplate",
        "pk": 161,
        "fields": {
            "template_name": "reopened_submitter",
            "subject": "(Reopened)",
            "heading": "Ticket Reopened",
            "plain_text": "Hi,\r\n\r\nYour ticket \"{{ ticket.title }}\" ({{ ticket.ticket }}) has been reopened.\r\n\r\nYou can view this ticket online at {{ ticket.ticket_url|safe }}",
            "html": "<p>Hi,</p><p>Your ticket <i>{{ ticket.title }}</i> (<b>{{ ticket.ticket }}</b>) has been reopened.</p><p>View online: <a href=\"{{ ticket.ticket_url|safe }}\">{{ ticket.ticket_url|safe }}</a>.</p>",
            "locale": null
        }
    }
```

*(Repetir estrutura análoga para `reopened_cc` e `reopened_owner`, seguindo os campos dos respectivos `updated_cc` e `updated_owner`.)*

---

## 3. Teste Automatizado Sugerido (`tests/test_reopened_email_notifications.py`)

```python
from django.contrib.auth import get_user_model
from django.core import mail
from django.test import TestCase

from helpdesk.models import EmailTemplate, Queue, Ticket
from helpdesk.update_ticket import update_ticket

User = get_user_model()


class ReopenedTicketNotificationTests(TestCase):
    def setUp(self):
        self.queue = Queue.objects.create(title="Support", slug="support")
        self.staff = User.objects.create_user(
            username="staff_reopen", email="staff@example.com", is_staff=True
        )
        EmailTemplate.objects.create(
            template_name="reopened_submitter",
            subject="(Reopened)",
            heading="Ticket Reopened",
            plain_text="Ticket {{ ticket.ticket }} reopened.",
            html="<p>Ticket {{ ticket.ticket }} reopened.</p>",
            locale=None,
        )
        self.ticket = Ticket.objects.create(
            title="Closed Ticket",
            queue=self.queue,
            submitter_email="client@example.com",
            status=Ticket.CLOSED_STATUS,
        )

    def test_reopen_without_comment_notifies_submitter_with_reopened_subject(self):
        mail.outbox.clear()
        update_ticket(
            self.staff,
            self.ticket,
            comment="",
            public=True,
            new_status=Ticket.REOPENED_STATUS,
        )
        self.assertEqual(len(mail.outbox), 1)
        self.assertIn("(Reopened)", mail.outbox[0].subject)
        self.assertIn("client@example.com", mail.outbox[0].to)
```

---

## 4. Como Executar no Fork

```bash
uv venv
uv sync --group test
uv run --no-sync quicktest.py tests/test_reopened_email_notifications.py tests/test_email_notifications.py -v 2
```
