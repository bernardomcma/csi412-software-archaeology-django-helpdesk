# CSI412 — Engenharia de Software I: Software Archaeology (`django-helpdesk`)

Trabalho Prático da disciplina **CSI412 – Engenharia de Software I** (UFOP / ICEA / DECSI — Prof. Igor Muzetti Pereira, Semestre 2026/2).

## Integrantes da Dupla
- **Bernardo Martins da Costa Silva** — `24.1.8110`
- **Túlio de Paula Santos Dias** — `25.2.8031`

## Software Analisado
- **Nome:** `django-helpdesk` (versão/release analisada: `v2.6.2`, commit `649be7b0`)
- **Repositório original:** https://github.com/django-helpdesk/django-helpdesk
- **Licença:** BSD-3-Clause

## Objetivo do Trabalho
Investigar o funcionamento, a arquitetura, o processo de desenvolvimento, os requisitos e o histórico de evolução de um software livre existente com base em evidências reais do repositório, modelar o sistema em UML e propor/implementar experimentalmente uma evolução fundamentada.

## Resumo da Proposta de Evolução
Corrigir a **Issue #1367** (`django-helpdesk`): fazer com que tickets reabertos (`REOPENED_STATUS`) utilizem templates dedicados `reopened_*` (assunto `"(Reopened)"` em vez de `"(Updated)"`) e disparem notificação por e-mail ao solicitante mesmo quando reabertos sem comentário adicional (`src/helpdesk/update_ticket.py` e `src/helpdesk/fixtures/emailtemplate.json`).

## Estrutura do Repositório
- [`01-discovery/`](./01-discovery/discovery.md): Descrição do software, tecnologias, licença, personas e JTBDs.
- [`02-processo/`](./02-processo/processo_evolucao.md): Acontecimentos relevantes da evolução e análise crítica de processos de software.
- [`03-requisitos/`](./03-requisitos/requisitos.md): Requisitos funcionais, não funcionais (com evidências) e histórias de usuário com cenários BDD.
- [`04-uml/`](./04-uml/uml.md): 5 diagramas UML (contexto, classes, pacotes, atividades e sequência) e rastreabilidade com o código.
- [`05-evolucao/`](./05-evolucao/evolucao_mvp_impacto.md): Proposta de evolução fundamentada, definição de MVP e análise de impacto.
- [`06-implementacao/`](./06-implementacao/README.md): Planejamento e registro da intervenção experimental (branch, PR, testes e revisão).
- [`07-etica/`](./07-etica/etica.md): Discussão de questões éticas e responsabilidade do engenheiro de software.
- [`08-ia/`](./08-ia/ia.md): Registro transparente do uso de IA generativa e verificação das informações.

## Instruções para Executar a Intervenção Experimental
- **Fork:** https://github.com/bernardomcma/django-helpdesk (branch `fix/issue-1367-reopened-email-templates`, PR #1: https://github.com/bernardomcma/django-helpdesk/pull/1)
- Para rodar os testes da intervenção localmente:
```bash
git clone -b fix/issue-1367-reopened-email-templates https://github.com/bernardomcma/django-helpdesk.git
cd django-helpdesk
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe quicktest.py tests.test_reopened_email_notifications tests.test_email_notifications -v 2
```
