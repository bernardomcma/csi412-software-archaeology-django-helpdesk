# 04 — Modelagem UML e Compreensão do Sistema

Todos os diagramas abaixo representam a arquitetura e o comportamento reais do `django-helpdesk` (`v2.6.2`) e utilizam sintaxe **Mermaid**, compatível com renderização nativa no GitHub.

---

## 1. Diagrama de Contexto

```mermaid
flowchart LR
    Cliente["Cliente / Solicitante\n(Web Pública ou E-mail)"]
    Staff["Agente de Suporte (Staff)\n(Painel Web)"]
    Admin["Administrador\n(Django Admin)"]
    ApiClient["Aplicação Externa\n(Cliente API REST)"]

    Helpdesk["Sistema django-helpdesk\n(App Django + DRF)"]

    EmailSrv["Servidor de E-mail\n(SMTP / IMAP / POP3 / OAuth)"]
    Akismet["Serviço Akismet\n(Filtro Anti-Spam opcional)"]
    Celery["Celery / Cron\n(Agendamento de coleta/escalonamento)"]
    Webhooks["Endpoints Externos\n(Webhooks)"]

    Cliente -->|"Abre e acompanha tickets / consulta FAQ"| Helpdesk
    Staff -->|"Triagem, resposta, mesclagem, relatórios"| Helpdesk
    Admin -->|"Configura filas, permissões e templates"| Helpdesk
    ApiClient -->|"GET/POST/PATCH/DELETE /api/*"| Helpdesk

    Helpdesk <-->|"Recebe chamados e envia notificações"| EmailSrv
    Helpdesk -->|"Verifica spam (opcional)"| Akismet
    Celery -->|"Dispara get_email / tarefas"| Helpdesk
    Helpdesk -->|"Notifica eventos de ticket"| Webhooks
```

---

## 2. Diagrama de Classes (Domínio Principal)

Baseado diretamente em `src/helpdesk/models.py` e `src/helpdesk/user.py`:

```mermaid
classDiagram
    class Queue {
        +CharField title
        +SlugField slug
        +EmailField email_address
        +BooleanField allow_public_submission
        +BooleanField allow_email_submission
        +IntegerField escalate_days
    }

    class Ticket {
        +CharField title
        +IntegerField status
        +BooleanField on_hold
        +TextField description
        +TextField resolution
        +IntegerField priority
        +DateTimeField due_date
        +CharField secret_key
        +EmailField submitter_email
        +DateTimeField created
        +DateTimeField modified
    }

    class FollowUp {
        +DateTimeField date
        +CharField title
        +TextField comment
        +BooleanField public
        +IntegerField new_status
        +DurationField time_spent
        +JSONField email_recipients
    }

    class TicketChange {
        +CharField field
        +TextField old_value
        +TextField new_value
    }

    class Attachment {
        +FileField file
        +CharField filename
        +CharField mime_type
        +IntegerField size
    }

    class FollowUpAttachment {
    }

    class Checklist {
        +CharField name
    }

    class ChecklistTask {
        +CharField description
        +IntegerField position
        +DateTimeField completion_date
    }

    class KBCategory {
        +CharField name
        +SlugField slug
        +BooleanField public
    }

    class KBItem {
        +CharField title
        +TextField question
        +TextField answer
        +BooleanField enabled
    }

    class HelpdeskUser {
        +user
        +get_queues()
        +accessible_queues()
        +accessible_tickets()
        +has_full_access()
    }

    Queue "1" --> "0..*" Ticket : "agrupa (queue)"
    Ticket "1" --> "0..*" FollowUp : "possui (ticket)"
    Ticket "0..1" --> "0..*" Ticket : "merged_to"
    KBItem "0..1" <-- "0..*" Ticket : "kbitem"
    FollowUp "1" --> "0..*" TicketChange : "registra"
    Attachment <|-- FollowUpAttachment : "herda"
    FollowUp "1" --> "0..*" FollowUpAttachment : "anexa"
    Ticket "1" --> "0..*" Checklist : "checklists"
    Checklist "1" --> "0..*" ChecklistTask : "tasks"
    KBCategory "1" --> "0..*" KBItem : "contém"
    HelpdeskUser ..> Queue : "verifica acesso"
    HelpdeskUser ..> Ticket : "filtra accessible_tickets()"
```

---

## 3. Diagrama de Pacotes

Baseado na estrutura real em `src/helpdesk/`:

```mermaid
flowchart TB
    subgraph helpdesk["Pacote src/helpdesk"]
        direction TB
        urls["urls.py"]
        models["models.py"]
        forms["forms.py"]
        serializers["serializers.py"]
        user["user.py (HelpdeskUser)"]
        update["update_ticket.py"]
        sanitize["sanitize.py"]
        validators["validators.py"]
        email["email.py / templated_email.py"]
        tasks["tasks.py"]
        webhooks["webhooks.py"]
        settings["settings.py"]

        subgraph views["views/"]
            v_pub["public.py"]
            v_staff["staff.py"]
            v_api["api.py"]
            v_kb["kb.py"]
            v_perm["permissions.py"]
            v_feeds["feeds.py"]
            v_auth["auth.py"]
        end

        subgraph mgmt["management/commands/"]
            cmd["get_email.py / escalate_tickets.py"]
        end
    end

    urls --> views
    v_pub --> forms
    v_pub --> models
    v_staff --> forms
    v_staff --> update
    v_staff --> v_perm
    v_staff --> user
    v_api --> serializers
    v_api --> user
    serializers --> models
    update --> models
    update --> email
    update --> sanitize
    forms --> validators
    mgmt --> email
    tasks --> mgmt
```

---

## 4. Diagrama de Atividades (Atualização de Ticket)

Baseado em `update_ticket_view` e `save_ticket_update` (`src/helpdesk/views/staff.py`, linhas 765–845):

```mermaid
flowchart TD
    A(["Início: POST em update_ticket_view"]) --> B{"Usuário NÃO é staff\ne enviou 'mail'?"}
    B -- Sim --> C["Delega para update_ticket_from_public_view()"]
    C --> Z(["Fim"])
    B -- Não --> D["Executa UpdateTicketView (verifica MustBeStaffMixin e permissão na fila)"]
    D --> E["Valida formulário + EditTicketCustomFieldForm"]
    E --> F["Calcula due_date e diferenças em checklists"]
    F --> G{"Houve alguma alteração\n(comentário, status, fila,\nanexo, checklist, campos)?"}
    G -- Não --> H["Retorna ticket sem criar FollowUp"]
    H --> Z
    G -- Sim --> I["Chama update_ticket() em update_ticket.py"]
    I --> J["Cria FollowUp e TicketChange(s)"]
    J --> K["Processa anexos e valida extensões"]
    K --> L["Cria backlinks (#id) se habilitado"]
    L --> M["Dispara sinal update_ticket_done e notificações por e-mail"]
    M --> Z
```

---

## 5. Diagrama de Sequência (Atualização de Ticket por Agente Staff)

Baseado em `src/helpdesk/views/staff.py` (`update_ticket_view`, `save_ticket_update`), `src/helpdesk/views/permissions.py` (`MustBeStaffMixin`) e `src/helpdesk/update_ticket.py`:

```mermaid
sequenceDiagram
    actor Agente as Agente (Staff)
    participant View as update_ticket_view / UpdateTicketView
    participant Perm as MustBeStaffMixin & HelpdeskUser
    participant Save as save_ticket_update()
    participant Logic as update_ticket()
    participant DB as Models (Ticket / FollowUp / TicketChange)
    participant Sig as update_ticket_done / E-mail

    Agente->>View: POST /tickets/<id>/update/ (comentário, status, anexos)
    View->>Perm: dispatch() / verifica is_helpdesk_staff e acesso ao ticket
    Perm-->>View: Autorizado
    View->>Save: save_ticket_update(form, ticket, user)
    Save->>Save: Verifica mudanças (campos, checklists, anexos)
    alt Nenhuma alteração detectada
        Save-->>View: Retorna ticket inalterado
    else Alterações detectadas
        Save->>Logic: update_ticket(user, ticket, ...)
        Logic->>DB: Salva Ticket atualizado
        Logic->>DB: Cria FollowUp e TicketChange
        Logic->>DB: process_attachments() + validate_file_extension()
        Logic->>Sig: Envia sinal update_ticket_done e e-mails se público/CC
        Logic-->>Save: Atualização concluída
        Save-->>View: Retorna ticket
    end
    View-->>Agente: Redireciona para visualização do ticket
```

---

## 6. Correspondências entre Diagramas e Código Real

| # | Elemento no Diagrama | Elemento Concreto no Repositório |
| :---: | :--- | :--- |
| **1** | Classe `Queue` (Diagrama de Classes) | Classe `Queue` em `src/helpdesk/models.py` (linhas 95–180+) |
| **2** | Classe `Ticket` (Diagrama de Classes) | Classe `Ticket` em `src/helpdesk/models.py` (linhas 492–620+) |
| **3** | Classe `FollowUp` (Diagrama de Classes) | Classe `FollowUp` em `src/helpdesk/models.py` (linhas 975–1059) |
| **4** | Classe `HelpdeskUser` (Classes / Pacotes) | Classe `HelpdeskUser` em `src/helpdesk/user.py` (linhas 14–100+) |
| **5** | Pacote `views/api.py` (Diagrama de Pacotes) | `TicketViewSet`, `UserTicketViewSet`, `FollowUpViewSet` em `src/helpdesk/views/api.py` (linhas 59–200) |
| **6** | `MustBeStaffMixin` (Sequência / Pacotes) | Classe `MustBeStaffMixin` em `src/helpdesk/views/permissions.py` (linhas 16–22) |
| **7** | `update_ticket_view` e `save_ticket_update()` (Atividades / Sequência) | Funções em `src/helpdesk/views/staff.py` (linhas 765–845) |
| **8** | `sanitize.py` e `validators.py` (Pacotes) | `sanitize_email_html` / `sanitize_markdown_html` (`src/helpdesk/sanitize.py`, linhas 52–83) e `validate_file_extension` (`src/helpdesk/validators.py`, linhas 13–30) |
