---
marp: true
theme: default
paginate: true
---

# Software Archaeology: `django-helpdesk`
**CSI412 – Engenharia de Software I (UFOP / ICEA / DECSI — 2026/2)**
Prof. Igor Muzetti Pereira

- **Integrantes:** Bernardo Martins da Costa Silva (`24.1.8110`) & Túlio de Paula Santos Dias (`25.2.8031`)
- **Repositório analisado:** `django-helpdesk/django-helpdesk` (`v2.6.2`, commit `649be7b0`)
- **Licença:** `BSD-3-Clause` | **Tempo estimado:** 8 a 10 minutos

---

## 1. Software e Problema (~45s)

- **O que é:** Sistema open source de rastreamento de tickets (*helpdesk*) construído em **Python (`>=3.11`) + Django (`>=5.2`) + DRF (`>=3.18`)**, criado em 2007 (*Jutda Helpdesk*, renomeado em 2011).
- **Problema resolvido:** Centralizar o recebimento, triagem, acompanhamento e resolução de chamados de suporte (web, e-mail e API REST) para pequenas/médias empresas sem depender de caixas de e-mail compartilhadas ou ferramentas proprietárias.
- **Principais recursos:** Filas (`Queue`), permissões por fila, `FollowUp` público/interno, anexos, FAQ/Base de Conhecimento (`KBItem`), mesclagem, checklists e API REST.

---

## 2. Usuários e Jobs to Be Done (~45s)

- **Público-alvo:** Pequenas empresas, equipes internas de TI e sistemas Django que precisam de suporte integrado.
- **Persona 1 — Clara (Solicitante Externa):**
  - *JTBD:* *"Quando enfrento um problema, quero consultar a FAQ ou abrir um chamado com detalhes e anexos usando chave secreta (`secret_key`), para acompanhar a solução sem precisar de conta de equipe."*
- **Persona 2 — Bruno (Agente de Suporte / Staff):**
  - *JTBD:* *"Quando recebo chamados em múltiplas filas, quero filtrar o que está no meu escopo (`HelpdeskUser`), usar checklists e registrar notas internas ou públicas, para resolver no prazo sem expor informações internas."*

---

## 3. Processo de Desenvolvimento (~50s)

- **Evolução observada (3.701 commits na `main`):**
  1. Origem em 2007 (`015a7dd1`) e consolidação de **API REST** com DRF (`81264812`).
  2. Modernização de empacotamento (`pyproject.toml` / `pdm-backend` / `uv`), remoção de `django-bootstrap4-form` para **Bootstrap 5** próprio (`7812f1f1`) e **testes E2E com Playwright** (`ab32e91f`).
  3. Endurecimento contínuo de **segurança por fila** (`1d01fbd2`, `25ccbe9d`, `649be7b0`) e política formal em `SECURITY.md` (`GHSA-q46c-8w98-fq2g`).
- **Relação crítica com modelos da disciplina:**
  - **Desenvolvimento Incremental:** 43 migrações e releases modulares (checklists, votação, tempo gasto).
  - **Reuso:** Consome `django`, `drf`, `nh3`, `email-reply-parser` e é empacotado como app plugável.
  - **XP / Manifesto Ágil:** CI multi-versão (`.github/workflows/test.yml`), testes automatizados, refatoração contínua e PRs revisados (sem cerimônias rígidas de Scrum/RUP).

---

## 4. Requisitos Reconstruídos (~50s)

- **Requisitos Funcionais (RF):**
  - **RF-01:** Abertura pública de tickets com fila habilitada e geração de `secret_key`.
  - **RF-02:** Registro de `FollowUp` diferenciando comentários públicos e internos.
  - **RF-03:** Mesclagem de tickets duplicados (`merged_to`).
  - **RF-04:** Operações CRUD e consulta de tickets próprios via API REST.
- **Requisitos Não Funcionais (RNF):**
  - **RNF-01:** Isolamento de acesso por fila (`HELPDESK_ENABLE_PER_QUEUE_STAFF_PERMISSION`).
  - **RNF-02:** Sanitização *fail-closed* de HTML/Markdown (`nh3`) e validação de extensões de anexos.
  - **RNF-03:** Paginação conservadora na API (`ConservativePagination`, 25 itens/página).
  - **RNF-04:** Portabilidade (Python 3.11–3.15 / Django 5.2–6.1) e i18n (25+ idiomas).
- **Histórias de Usuário:** 4 histórias com 2 cenários BDD (`Dado que / Quando / Então`) cada em `03-requisitos/requisitos.md`.

---

## 5. Evidências Reais do Projeto (~40s)

- **Código-fonte:** `src/helpdesk/models.py` (`Queue`, `Ticket`, `FollowUp`, `Attachment`), `src/helpdesk/user.py` (`HelpdeskUser.accessible_tickets()`), `src/helpdesk/sanitize.py` (`nh3`), `src/helpdesk/validators.py` (`validate_file_extension`).
- **Views & API:** `src/helpdesk/views/public.py`, `staff.py`, `api.py` (`restrict_relation`, `ConservativePagination`), `permissions.py` (`MustBeStaffMixin`).
- **Qualidade & Governança:** `.github/workflows/test.yml`, `.github/pull_request_template.md`, `CONTRIBUTING.rst`, `SECURITY.md`, `docs/upgrade.rst`.

---

## 6. Modelagem UML (~60s)

- Produzidos **5 diagramas UML** em Mermaid (`04-uml/uml.md`):
  1. **Contexto:** Atores (Cliente, Staff, Admin, Cliente API) e externos (SMTP/IMAP, Akismet, Celery, Webhooks).
  2. **Classes:** `Queue`, `Ticket`, `FollowUp`, `TicketChange`, `Attachment`/`FollowUpAttachment`, `Checklist`, `KBItem`, `HelpdeskUser`.
  3. **Pacotes:** `src/helpdesk` (`views/`, `models`, `forms`, `serializers`, `update_ticket`, `sanitize`, `validators`, `user`).
  4. **Atividades:** Fluxo real de `update_ticket_view()` e `save_ticket_update()`.
  5. **Sequência:** Interação entre Agente, `MustBeStaffMixin`, `save_ticket_update()`, `update_ticket()` e persistência/notificações.
- **Rastreabilidade:** 8 correspondências explícitas entre elementos dos diagramas e arquivos/linhas do código.

---

## 7. Evolução Identificada (~45s)

- **Issue real aberta:** `#1367` — *Reopened tickets use "updated" email templates and skip submitter notification*.
- **Evidência no código (`src/helpdesk/update_ticket.py`):**
  - `get_email_template_prefix()` (L260–268) só trata `RESOLVED_STATUS` e `CLOSED_STATUS`, caindo em `"updated_"` para `REOPENED_STATUS`.
  - A guarda de notificação ao solicitante (L204) também ignora `REOPENED_STATUS` quando não há comentário.
- **Solução proposta:** Retornar `"reopened_"`, incluir `REOPENED_STATUS` na notificação e adicionar fallback `reopened_*` em `emailtemplate.json`.
- **Prioridade:** Média-Alta.

---

## 8. MVP da Evolução (~40s)

- **Entra no MVP:**
  - Ajuste em `get_email_template_prefix()` e na guarda da linha 204 em `update_ticket.py`.
  - Templates fallback (`locale: null`) `reopened_submitter`, `reopened_cc` e `reopened_owner` em `emailtemplate.json`.
  - Teste automatizado validando envio de e-mail ao solicitante sem comentário com assunto `"(Reopened)"`.
- **Fica fora do MVP:**
  - Traduções para os demais idiomas (fluxo Transifex) e customizações legadas específicas (documentável em `docs/upgrade.rst`).
- **Evolução pós-review:** Após o *code review* do Túlio, a migration de dados `0044` e o ajuste em `email.py` foram incorporados ao PR.
- **Valor entregue:** Solicitante notificado automaticamente na reabertura com assunto e comentário corretos.

---

## 9. Análise de Impacto (~40s)

- **Módulos e Lógica:** `src/helpdesk/update_ticket.py` (L204, L260–268) e `src/helpdesk/email.py` (`send_info_email`, `reopened_now`).
- **Templates / Fixture:** `src/helpdesk/fixtures/emailtemplate.json` (`reopened_*` com `{{ comment }}`).
- **Modelos e Banco:** Sem alteração de schema; migration de dados `0044_create_email_template_for_reopened.py` (`RunPython` + `get_or_create`).
- **Testes e Docs:** `tests/test_reopened_email_notifications.py`, `test_email_notifications.py` e nota futura em `docs/upgrade.rst`.

---

## 10. Implementação Experimental (~45s)

- **Fork e PR:** `bernardomcma/django-helpdesk` — Branch `fix/issue-1367-reopened-email-templates`, **PR #1**.
- **Commits:** `41a489e9` (base), `0ef880ae` (migration `0044` + `email.py` + `{{ comment }}`) e `4e732bc2` (`reopened_now`).
- **Testes:** **17/17 aprovados** (`0,291s`) via `quicktest.py`.
- **Code Review:** Revisão realizada pelo Túlio (`1tuliodias`) diretamente no PR #1.

---

## 11. Questões Éticas e Responsabilidade (~45s)

1. **Privacidade e Dados Pessoais em Tickets:** Chamados contêm dados sensíveis e anexos; falhas de isolamento (`1d01fbd2`, `aedda361`) expõem clientes. Responsabilidade: *fail-closed*, menor privilégio e testes de regressão.
2. **Segurança e Divulgação Responsável:** Entradas externas (HTML/Markdown/anexos) exigem sanitização (`nh3`), bloqueio de extensões perigosas e processo transparente de resposta a vulnerabilidades (`SECURITY.md`, `GHSA-q46c-8w98-fq2g`).

---

## 12. Uso de Inteligência Artificial (~30s)

- **Ferramenta e registro:** **ChatGPT**, documentado em `08-ia/ia.md` (objetivos, prompts, descartes e verificações).
- **Como foi usada:** Revisão textual da documentação, conferência de checklist contra o enunciado e revisão técnica do código e do PR #1 (migration `0044` e casos de borda em `email.py`).
- **Regra cumprida:** Nenhuma resposta de IA foi usada como evidência; todo código, commit e comportamento foi conferido no repositório e validado por testes em SQLite (17/17 focada e 727/729 completa), alinhado à política de IA em `CONTRIBUTING.rst`.
