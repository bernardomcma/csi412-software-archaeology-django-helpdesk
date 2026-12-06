# 02 — Processo de Desenvolvimento e Evolução do Software

## 1. Linha do Tempo e Acontecimentos Relevantes da Evolução

Com base na investigação direta do histórico Git (`_referencia/django-helpdesk`), das tags de release, das migrações (`src/helpdesk/migrations/`) e das notas de atualização (`docs/upgrade.rst`):

### Acontecimento 1 — Origem, Renomeação e Consolidação da API REST
- **Evidências:**
  - Commit inicial `015a7dd1` (`2007-12-27`): *"Initial import of Python files & templates"*.
  - `README.rst` (linhas 14–17): registra a mudança de nome de *Jutda Helpdesk* para `django-helpdesk` em janeiro de 2011, refletindo a transição de um projeto corporativo interno para um projeto comunitário de código aberto.
  - `src/helpdesk/views/api.py`, `src/helpdesk/serializers.py` e `docs/api.rst`: introdução e evolução da API REST com `djangorestframework` (atualmente exigindo `djangorestframework>=3.18` para compatibilidade com Django 6.1, conforme commit `81264812` de `2026-11-16`).
- **Impacto:** O sistema deixou de ser apenas uma interface HTML monolítica renderizada no servidor para atuar também como backend integrável por terceiros via HTTP/JSON (`/api/tickets/`, `/api/followups/`, `/api/users/`).

### Acontecimento 2 — Modernização de Empacotamento, Frontend Bootstrap 5 e Testes E2E
- **Evidências:**
  - `pyproject.toml` (linhas 1–130) e commits `22d73a88` (`2026-08-23`), `ba939743` (`2026-08-29`): adoção do padrão PEP 621 com `pdm-backend`, layout `src/helpdesk`, gerenciador `uv` e separação de dependências opcionais em extras (`[celery]`, `[spam]`, `[teams]`, conforme `docs/upgrade.rst`, linhas 69–100).
  - Commits `7812f1f1` (`2026-08-10`) e `3bfd439a` (`2026-08-12`), além de `docs/upgrade.rst` (linhas 49–66): remoção da dependência legada `django-bootstrap4-form` (que emitia HTML de Bootstrap 3 quebrado) e criação de template tag própria `{% bootstrap5_form %}` em `src/helpdesk/templatetags/bootstrap5_form.py`.
  - Commits `40abab30` (PR `#1547`) e `ab32e91f` (`2026-12-02`, PR `#1555`): introdução de suíte de testes E2E em navegador real com **Playwright** (`tests/e2e/`) executada no CI.
- **Impacto:** Redução de dívida técnica de UI/dependências e aumento da confiabilidade em fluxos completos de usuário (como respostas públicas da equipe).

### Acontecimento 3 — Endurecimento Contínuo de Segurança e Isolamento por Fila
- **Evidências:**
  - `SECURITY.md` (linhas 1–69): documentação detalhada de resposta a incidentes e referência explícita ao advisory `GHSA-q46c-8w98-fq2g` / `CVE-2026-73531`.
  - Commits de correção e regressão:
    - `1d01fbd2` (`2026-09-04`): *"fix: apply the queue boundary to every path that resolves an object by id"*
    - `25ccbe9d` (`2026-11-08`): *"fix: enforce queue and authorship limits on ticket and follow-up edits"*
    - `649be7b0` (`2026-11-22`, tag `v2.6.2`): *"fix: list only the queues the user can access in the RSS feed index"*
    - `ff0b160c` e `981f52c7`: sanitização e controle de esquemas de URL na renderização Markdown (complementado por `nh3` em `pyproject.toml`).
- **Impacto:** Evolução clara de maturidade em segurança defensiva, fechando brechas de controle de acesso horizontal entre filas e de injeção/XSS em comentários e e-mails.

---

## 2. Como o Projeto é Desenvolvido e Práticas Observadas

Analisando `.github/`, `CONTRIBUTING.rst`, `Makefile` e `pyproject.toml`, observam-se as seguintes práticas concretas de Engenharia de Software:

1. **Integração Contínua (CI) multi-versão e multi-camada:** `.github/workflows/test.yml` executa matriz de Python `3.11` a `3.15` com Django `5.2`, `6.0` e `6.1`, linters/formatadores (`ruff`, `djlint`, `make checkformat`), cobertura (`coverage` + Coveralls) e testes E2E com Playwright/Chromium.
2. **Revisão por Pull Request e Governança de Contribuições:** Uso de `.github/pull_request_template.md`, templates de issues (`bug_report.md`, `feature_request.md`), `dependabot.yml` para atualização automática de dependências e política explícita de uso de IA em `CONTRIBUTING.rst` (exigindo autoria humana, responsabilidade técnica/legal e proibindo PRs não supervisionados por bots).
3. **Entrega Contínua de Documentação, Demo e Pacotes:** Redeploy automático da demo (`README.rst`, linhas 30–34), publicação automatizada no PyPI (`.github/workflows/release_to_pypi.yml`) e sincronização de traduções (`.github/workflows/compile_translations.yml`).

---

## 3. Análise Crítica frente aos Modelos de Processo de Software

O `django-helpdesk` é um projeto open source mantido por voluntários ao longo de quase 19 anos (2007–2026), portanto **não segue integralmente** um único modelo prescritivo de processo. Contudo, suas práticas evidenciam forte relação crítica com os seguintes conceitos da disciplina:

### 1. Desenvolvimento Incremental (e Evolutivo)
- **Relação:** O sistema evoluiu por centenas de incrementos pequenos e entregáveis (3.701 commits, dezenas de releases como `v2.0.0` até `v2.6.2` e 43 migrações incrementais em `src/helpdesk/migrations/`). Funcionalidades como checklists (`0038`), votação (`0021`), registro de tempo (`0024`) e API REST foram adicionadas em incrementos independentes sem reescrever o núcleo.
- **Visão crítica:** Diferente de um incremental puramente planejado em escritório, os incrementos em open source são guiados por demanda da comunidade (issues/PRs) e necessidade de manter compatibilidade com novas versões do Django.

### 2. Reuso de Software
- **Relação:** O projeto aplica reuso em dois níveis:
  - *Como consumidor:* Reutiliza amplamente o ecossistema Django (`django`, `djangorestframework`, `nh3`, `django-cleanup`, `email-reply-parser`, `pinax-teams`) em vez de reimplementar ORM, autenticação, sanitização ou parsing de e-mail.
  - *Como componente reutilizável:* É empacotado via `pyproject.toml` como app Django plugável (`pip install django-helpdesk`), permitindo que terceiros o incorporem em sistemas maiores (`docs/install.rst`).
- **Visão crítica:** O reuso também traz risco de acoplamento a dependências externas; a remoção de `django-bootstrap4-form` (`7812f1f1`) mostra que, quando uma biblioteca externa quebra ou estagna, a equipe precisa internalizar a solução para manter controle.

### 3. Extreme Programming (XP) e Manifesto Ágil (em contraste com Cascata/RUP)
- **Relação:** Embora não haja sprints formais de **Scrum** nem papéis de **Modelo Spotify** (squads/tribes) — pois é uma comunidade distribuída de mantenedores voluntários —, observam-se práticas fortemente alinhadas ao **XP** e ao **Manifesto Ágil**:
  - *Testes automatizados e integração contínua* (`.github/workflows/test.yml`, `tests/e2e/`).
  - *Refatoração contínua e propriedade coletiva com revisão* (remoção de `bootstrap4form`, ajustes de `on_delete` na migração `0043`, PRs revisados).
  - *Software funcionando e colaboração com usuários* acima de documentação burocrática pesada (apesar de manter documentação prática em `docs/`).
- **Visão crítica:** A ausência de um *Product Owner* único ou cerimônias rígidas (Scrum/RUP) garante flexibilidade, mas pode gerar acúmulo de issues antigas e dependência da disponibilidade de poucos mantenedores ativos (`pyproject.toml`, linhas 12–16).
