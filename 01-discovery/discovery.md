# 01 — Discovery: O que é o `django-helpdesk`?

## 1. Identificação Geral

| Item | Evidência verificada no repositório |
| :--- | :--- |
| **Nome do projeto** | `django-helpdesk` (originalmente *Jutda Helpdesk*, renomeado em janeiro de 2011) — `README.rst` (linhas 1, 14–17) |
| **Repositório oficial** | https://github.com/django-helpdesk/django-helpdesk |
| **Versão/Release analisada** | `v2.6.2` (tag `v2.6.2`, commit `649be7b0` de 2026-11-22; `pyproject.toml`, linha 3) |
| **Licença** | `BSD-3-Clause` (`LICENSE`, linhas 1–29; `pyproject.toml`, linha 10) |
| **Primeiro commit** | `015a7dd1` em `2007-12-27` (*"Initial import of Python files & templates"*) |
| **Volume histórico** | 3.701 commits na branch `main` |

---

## 2. Problema que o Software Resolve

Pequenas e médias organizações precisam receber, organizar, acompanhar e responder solicitações de suporte (tickets/chamados) vindas de clientes externos ou colaboradores internos sem depender de caixas de e-mail compartilhadas desestruturadas ou soluções proprietárias pagas. O `django-helpdesk` resolve esse problema fornecendo um rastreador de tickets integrável a projetos Django existentes ou executável de forma isolada (`demodesk/` e `dockerized/`), centralizando filas, históricos de atendimento (*follow-ups*), anexos, base de conhecimento (FAQ) e integrações por e-mail e API REST (`README.rst`, `docs/index.rst`).

---

## 3. Público-Alvo e Principais Usuários

De acordo com `docs/index.rst` (linhas 35–66) e `src/helpdesk/views/` (`public.py`, `staff.py`, `kb.py`, `api.py`):

- **Público-alvo:** Pequenas empresas, equipes de TI internas e organizações que já utilizam ou desejam adotar Django para gerenciar suporte a clientes externos ou usuários internos.
- **Principais perfis de usuário:**
  1. **Cliente / Solicitante (*Customer / Submitter*):** Usuário não-staff (autenticado ou anônimo via formulário público / e-mail) que abre chamados, acompanha o andamento e consulta a base de conhecimento.
  2. **Agente de Suporte (*Staff User*):** Membro da equipe (`is_staff=True`) que visualiza dashboards, filtra/salva buscas, assume tickets, responde pública ou privativamente, anexa arquivos, mescla chamados e atualiza status.
  3. **Administrador / Operador do Sistema:** Configura filas (`Queue`), permissões por fila (`HELPDESK_ENABLE_PER_QUEUE_STAFF_PERMISSION`), caixas de e-mail (POP3/IMAP/OAuth/diretório local), templates de e-mail, campos customizados (`CustomField`), webhooks e integrações.

---

## 4. Principais Funcionalidades

Verificadas em `docs/index.rst`, `src/helpdesk/models.py`, `src/helpdesk/views/` e `src/helpdesk/management/commands/`:

- **Abertura e acompanhamento de tickets** via interface web pública (`views/public.py`), painel de equipe (`views/staff.py`) ou ingestão automática de e-mails (`management/commands/get_email.py` / `tasks.py`).
- **Organização por Filas (*Queues*) e Permissões por Fila** (`Queue`, `HELPDESK_ENABLE_PER_QUEUE_STAFF_PERMISSION`), com suporte opcional a equipes via `pinax-teams`.
- **Histórico de Interações (*FollowUps*), Anexos e Checklists** (`FollowUp`, `FollowUpAttachment`, `Checklist`, `ChecklistTemplate`).
- **Mesclagem de Tickets** (`Ticket.merged_to`) e **Campos Customizados** (`CustomField`, `TicketCustomFieldValue`).
- **Base de Conhecimento / FAQ** (`KBCategory`, `KBItem`, `views/kb.py`) com itens públicos ou restritos.
- **Buscas Salvas, Relatórios e Visão Kanban** (`SavedSearch`, relatórios de atendimento e configurações de layout em `settings.py`).
- **API REST** baseada em Django REST Framework (`/api/tickets/`, `/api/followups/`, `/api/users/` — `views/api.py`, `serializers.py`, `docs/api.rst`) e **Webhooks** (`webhooks.py`, `docs/webhooks.rst`).
- **Internacionalização (i18n):** Mais de 25 idiomas em `src/helpdesk/locale/` (incluindo `pt_BR` e `pt_PT`).

---

## 5. Tecnologias Utilizadas

Conforme `pyproject.toml`, `package.json` e `.github/workflows/test.yml`:

- **Linguagem e Framework Backend:** Python `>= 3.11` (testado até 3.15 no CI), Django `>= 5.2` (suporte a 5.2, 6.0 e 6.1) e Django REST Framework `>= 3.18`.
- **Bibliotecas Backend principais:** `nh3` e `beautifulsoup4` (sanitização de HTML), `markdown`, `email-reply-parser`, `django-cleanup`, `django-model-utils`, `oauthlib` / `requests-oauthlib` / `requests`.
- **Extras opcionais:** `celery` + `django-celery-beat` (`[celery]`), `akismet` (`[spam]`), `pinax_teams` (`[teams]`).
- **Frontend:** HTML/Django Templates com Bootstrap 5, gerenciado com Node.js + Yarn (`package.json`, `yarn.lock`).
- **Empacotamento, Qualidade e Testes:** `pdm-backend`, `uv`, `ruff`, `djlint`, `isort`, `coverage`, `factory-boy`, `faker`, `freezegun`, `playwright` (testes E2E em `tests/e2e/`), GitHub Actions e Docker (`dockerized/`).

---

## 6. Personas e Jobs to Be Done (JTBD)

### Persona 1 — Clara, Solicitante Externa (Cliente)
- **Contexto:** Usuária final que precisa reportar um problema técnico ou dúvida sobre um serviço usando o portal público ou enviando um e-mail, sem conhecer a estrutura interna da equipe de suporte.
- **Evidências no projeto:** Fluxo público em `src/helpdesk/views/public.py`, consulta de ticket por chave secreta (`Ticket.secret_key`, migração `0018_ticket_secret_key.py`), FAQ pública em `src/helpdesk/views/kb.py` e usuário demo `sam` em `README.rst` (linha 49).
- **Job to Be Done (JTBD):**
  > *"Quando enfrento um problema ou dúvida que me impede de concluir meu trabalho, quero primeiro verificar rapidamente se já existe uma resposta na base de conhecimento ou abrir um chamado com os detalhes e anexos necessários, para que a equipe entenda meu caso sem idas e vindas e eu consiga acompanhar a solução até o encerramento."*

### Persona 2 — Bruno, Agente de Suporte (Staff)
- **Contexto:** Técnico/analista responsável por triar, responder e resolver tickets atribuídos às filas às quais possui acesso, registrando tempo gasto e mantendo histórico claro.
- **Evidências no projeto:** Fluxo de equipe em `src/helpdesk/views/staff.py`, restrição por fila (`HELPDESK_ENABLE_PER_QUEUE_STAFF_PERMISSION`), checklists (`0038_checklist_checklisttemplate_checklisttask.py`), registro de tempo (`0024_time_spent.py`), buscas salvas (`SavedSearch`) e usuários staff de demonstração (`alice`, `bruno`, `chloe`, `kenji` em `README.rst`, linha 48).
- **Job to Be Done (JTBD):**
  > *"Quando recebo dezenas de chamados em diferentes filas, quero visualizar rapidamente o que está pendente dentro do meu escopo de permissão, reutilizar checklists/respostas e registrar interações públicas ou internas, para resolver os problemas no prazo sem perder o histórico ou expor informações internas ao cliente."*
