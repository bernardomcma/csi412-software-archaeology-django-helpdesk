# 07 — Ética e Responsabilidade Profissional

## Questão Ética 1 — Privacidade, Dados Pessoais e Exposição Indevida em Tickets

- **Problema no contexto do software:** Um sistema de helpdesk armazena continuamente dados pessoais e potencialmente sensíveis em títulos, descrições, `submitter_email`, comentários (`FollowUp`) e anexos enviados por clientes (como documentos, capturas de tela e logs). No `django-helpdesk`, a existência de acesso público por `secret_key` (`Ticket.secret_key`), correspondência por e-mail (`UserTicketViewSet`) e diferenciação entre comentários públicos e internos (`FollowUp.public`) cria riscos reais de vazamento caso o controle de acesso ou a separação entre filas falhem — como evidenciado pelas correções recentes no próprio projeto (`1d01fbd2`, `25ccbe9d`, `649be7b0` e `aedda361`, que corrigiu o caso em que contas sem e-mail podiam enxergar tickets sem `submitter_email`).
- **Responsabilidade do engenheiro de software:** Cabe ao engenheiro projetar controles de acesso com princípio do menor privilégio (*fail-closed*), evitar correspondências implícitas inseguras (como strings vazias tratadas como identidade), orientar operadores sobre minimização/retenção de dados (LGPD) e garantir testes de regressão específicos para isolamento de dados entre usuários e filas.

---

## Questão Ética 2 — Segurança, Vulnerabilidades e Divulgação Responsável

- **Problema no contexto do software:** Aplicações de suporte recebem entradas não confiáveis de usuários externos (HTML em e-mails, Markdown em comentários, arquivos anexados) e são alvos frequentes de ataques como XSS (*Cross-Site Scripting*), injeção de links maliciosos ou exaustão de recursos. No `django-helpdesk`, isso se reflete na necessidade de sanitização estrita (`src/helpdesk/sanitize.py` com `nh3` e CSP `sandbox`), validação de extensões (`src/helpdesk/validators.py` bloqueando `.html`) e gestão formal de vulnerabilidades documentada em `SECURITY.md` (incluindo o caso `GHSA-q46c-8w98-fq2g` / `CVE-2026-73531`).
- **Responsabilidade do engenheiro de software:** O engenheiro não pode tratar segurança como responsabilidade exclusiva do usuário final ou do administrador. É sua obrigação adotar padrões seguros por padrão (*secure by default*), não silenciar falhas de bibliotecas de segurança (*fail-closed* quando `nh3` estiver ausente), manter canais privados de reporte e publicar correções e avisos de segurança com transparência e agilidade antes que falhas sejam exploradas.

---

## Questão Ética Complementar (Observada no Projeto) — Uso Responsável de IA em Software Livre

- **Observação:** O arquivo `CONTRIBUTING.rst` (linhas 17–120) dedica uma seção inteira à política de IA, alertando sobre incertezas jurídicas de direitos autorais, esgotamento de mantenedores voluntários por PRs gerados sem revisão humana e a exigência de que quem submete código assuma responsabilidade técnica e legal integral pelo que produziu. Isso reforça o dever ético de transparência e verificação humana ao utilizar IA na engenharia de software.
