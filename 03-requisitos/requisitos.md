# 03 — Requisitos do Software e Histórias de Usuário

Os requisitos abaixo foram reconstruídos diretamente a partir da investigação do código-fonte, configurações, testes e documentação do `django-helpdesk` (`v2.6.2`).

---

## 1. Requisitos Funcionais (RF)

| ID | Requisito Funcional | Evidência no Projeto |
| :--- | :--- | :--- |
| **RF-01** | **Abertura pública de tickets com fila e chave secreta:** O sistema deve permitir que usuários não-staff submetam chamados por formulário público em filas habilitadas (`allow_public_submission=True`), gerando automaticamente uma `secret_key` para consulta posterior sem login. | `src/helpdesk/views/public.py` (`BaseCreateTicketView`, linhas 51–105; `get_ticket_for_submitter`, linha 344) e `src/helpdesk/models.py` (`Queue.allow_public_submission`, linha 142; `Ticket.secret_key`, linhas 609–613). |
| **RF-02** | **Registro de interações (*FollowUp*) públicas ou internas:** O sistema deve permitir que membros da equipe registrem comentários e mudanças de status/atribuição/prioridade em um ticket, diferenciando interações públicas (visíveis ao solicitante) de internas (restritas ao staff). | `src/helpdesk/models.py` (`FollowUp`, linhas 975–1059, campo `public`, linha 1009) e `src/helpdesk/views/staff.py` (`save_ticket_update`, linhas 779–845). |
| **RF-03** | **Mesclagem de tickets duplicados:** O sistema deve permitir que um agente mescle múltiplos tickets em um ticket principal (`merged_to`), consolidando o acompanhamento e evitando atendimento duplicado. | `src/helpdesk/models.py` (`Ticket.merged_to`, migração `0033_ticket_merged_to.py`), `src/helpdesk/views/staff.py` (`merge_tickets`, linha 1121; `merge_ticket_values`, linha 995) e `docs/index.rst` (linha 63). |
| **RF-04** | **Operações via API REST:** O sistema deve disponibilizar endpoints REST autenticados para listar, criar, consultar, atualizar e remover tickets, follow-ups e anexos, além de listar os tickets submetidos pelo próprio usuário autenticado. | `src/helpdesk/views/api.py` (`UserTicketViewSet`, linhas 59–85; `TicketViewSet`, linhas 88–100; `FollowUpViewSet`, linha 146; `FollowUpAttachmentViewSet`, linha 179) e `docs/api.rst`. |

---

## 2. Requisitos Não Funcionais (RNF)

| ID | Requisito Não Funcional | Evidência no Projeto |
| :--- | :--- | :--- |
| **RNF-01** | **Controle de acesso e isolamento por fila (Segurança):** Quando `HELPDESK_ENABLE_PER_QUEUE_STAFF_PERMISSION` estiver ativo, usuários staff não-superusuários só devem acessar tickets de filas para as quais possuam permissão explícita (ou que estejam atribuídos a eles), inclusive na API REST e nos feeds RSS. | `src/helpdesk/user.py` (`HelpdeskUser.accessible_tickets`, linhas 86–94; `accessible_tickets_q`, linhas 62–84), `src/helpdesk/views/api.py` (`restrict_relation`, linhas 28–51) e commit `649be7b0` (`v2.6.2`). |
| **RNF-02** | **Sanitização de HTML/Markdown e validação de anexos (Segurança):** Todo HTML oriundo de e-mails ou renderizado via Markdown deve ser sanitizado (*fail-closed* via `nh3`, restringindo esquemas de URL permitidos), e uploads de anexos devem validar extensões permitidas quando habilitado. | `src/helpdesk/sanitize.py` (`sanitize_email_html`, linhas 52–62; `sanitize_markdown_html`, linhas 65–83; `preview_csp`, linhas 86–100) e `src/helpdesk/validators.py` (`validate_file_extension`, linhas 13–30). |
| **RNF-03** | **Paginação conservadora na API REST (Desempenho):** As listagens de tickets na API devem aplicar paginação padrão de 25 itens por página, evitando sobrecarga de memória e resposta em bases com grande volume de chamados. | `src/helpdesk/views/api.py` (`ConservativePagination`, linhas 54–56, `page_size = 25`, aplicada em `UserTicketViewSet` e `TicketViewSet`). |
| **RNF-04** | **Portabilidade de versão e internacionalização (Compatibilidade / i18n):** O sistema deve operar em Python `>= 3.11` e Django `>= 5.2` (incluindo 6.0/6.1) e suportar tradução de interface para múltiplos idiomas. | `pyproject.toml` (linhas 8, 21, 41–52), `.github/workflows/test.yml` (matriz de testes linhas 56–65) e `src/helpdesk/locale/` (mais de 25 diretórios de idioma, incluindo `pt_BR`). |

---

## 3. Histórias de Usuário e Cenários de Teste (BDD)

### HU-01 — Abertura pública de chamado com acompanhamento por chave secreta
> **Como** solicitante externo (cliente), **quero** abrir um ticket pela página pública escolhendo uma fila disponível e recebendo uma chave secreta de acompanhamento, **para** acompanhar o atendimento sem precisar de conta de equipe.

- **Cenário 1 (Sucesso na criação pública):**
  - **Dado que** existe ao menos uma fila com `allow_public_submission=True` e o solicitante acessa o formulário público de criação de ticket;
  - **Quando** ele preenche título, descrição, e-mail válido e envia o formulário;
  - **Então** o sistema cria o `Ticket` com status inicial `OPEN` (`1`), gera automaticamente uma `secret_key` e permite consultar o chamado via `ticket_id`, `email` e `key`.
- **Cenário 2 (Fila não pública bloqueada):**
  - **Dado que** uma fila está configurada com `allow_public_submission=False`;
  - **Quando** um usuário não-staff acessa o formulário público de abertura de chamados;
  - **Então** essa fila não é listada como opção pública e não pode ser selecionada na abertura pública.

---

### HU-02 — Resposta pública vs. nota interna em ticket
> **Como** agente de suporte (staff), **quero** registrar um follow-up marcando se ele é público ou interno ao atualizar um ticket, **para** comunicar a solução ao cliente quando necessário sem expor anotações técnicas internas da equipe.

- **Cenário 1 (Follow-up público notifica solicitante):**
  - **Dado que** o agente autenticado possui acesso ao ticket e abre a tela de atualização (`update_ticket_view`);
  - **Quando** ele escreve um comentário, marca a opção `public=True` e salva a atualização;
  - **Então** o sistema cria um `FollowUp` com `public=True`, registra alterações de campos se houver e envia notificação por e-mail ao `submitter_email`.
- **Cenário 2 (Nota interna não é exibida ao solicitante):**
  - **Dado que** o agente registra um `FollowUp` com `public=False` em um ticket;
  - **Quando** o solicitante acessa a visualização pública do ticket (`ViewTicket`);
  - **Então** o comentário interno não é exibido ao solicitante nem enviado por e-mail para ele.

---

### HU-03 — Consulta de tickets próprios via API REST
> **Como** usuário autenticado (não-staff), **quero** listar meus próprios tickets através do endpoint REST correspondente, **para** acompanhar meus chamados a partir de outro sistema ou portal integrado.

- **Cenário 1 (Usuário com e-mail válido lista apenas seus tickets):**
  - **Dado que** o usuário está autenticado e possui um endereço de e-mail não vazio cadastrado em sua conta;
  - **Quando** ele envia uma requisição `GET` para o endpoint atendido por `UserTicketViewSet`;
  - **Então** o sistema retorna paginação de até 25 registros contendo exclusivamente os tickets cujo `submitter_email` corresponde ao e-mail do usuário.
- **Cenário 2 (Usuário sem e-mail cadastrado não recebe tickets órfãos):**
  - **Dado que** o usuário autenticado possui `user.email` vazio e existem tickets no banco com `submitter_email` vazio;
  - **Quando** ele consulta `UserTicketViewSet`;
  - **Então** o sistema retorna uma lista vazia (`Ticket.objects.none()`), impedindo vazamento de tickets sem e-mail.

---

### HU-04 — Validação de extensão de anexo no upload (relacionada à segurança e evolução)
> **Como** administrador do sistema, **quero** que o upload de anexos bloqueie arquivos sem extensão ou com extensões não autorizadas, **para** reduzir riscos de execução de arquivos maliciosos pelo navegador dos agentes ou clientes.

- **Cenário 1 (Extensão permitida aceita):**
  - **Dado que** `HELPDESK_VALIDATE_ATTACHMENT_TYPES` está habilitado e `.pdf` consta em `HELPDESK_VALID_EXTENSIONS`;
  - **Quando** um usuário envia um anexo chamado `relatorio.pdf`;
  - **Então** `validate_file_extension` aceita o arquivo sem lançar `ValidationError`.
- **Cenário 2 (Arquivo sem extensão ou com extensão perigosa bloqueado):**
  - **Dado que** `HELPDESK_VALIDATE_ATTACHMENT_TYPES` está habilitado e `.html` não consta em `HELPDESK_VALID_EXTENSIONS`;
  - **Quando** um usuário tenta enviar `payload.html.` (com ponto final) ou um arquivo sem extensão;
  - **Então** `validate_file_extension` remove pontos/espaços finais, identifica a extensão inválida ou ausente e lança `ValidationError`.
