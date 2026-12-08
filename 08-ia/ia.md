# 08 — Registro de Uso de Inteligência Artificial

**Disciplina:** CSI412 – Engenharia de Software I (UFOP / 2026-2)  
**Dupla:** Bernardo Martins da Costa Silva (`24.1.8110`) e Túlio de Paula Santos Dias (`25.2.8031`)  
**Projeto analisado:** `django-helpdesk` (`v2.6.2`, commit `649be7b0`)  
**Ferramenta(s) utilizada(s):** ChatGPT *(ajustar/adicionar outras se houver)*

> Este documento registra de forma transparente como ferramentas de IA generativa foram utilizadas ao longo do trabalho. Em conformidade com a Seção 9 do enunciado e com a política de contribuição do próprio `django-helpdesk` (`CONTRIBUTING.rst`), **nenhuma resposta gerada por IA foi tratada como evidência do projeto**: toda informação técnica, referência de código, diagrama ou correção foi verificada diretamente no repositório, no histórico Git e por execução de testes.

---

## 1. Visão Geral por Atividade

| # | Atividade | Artefatos Relacionados | Ferramenta | Forma de Verificação |
| :- | :--- | :--- | :--- | :--- |
| 1 | Revisão textual e clareza da documentação | `01-discovery/` a `07-etica/`, `apresentacao/` | ChatGPT | Comparação manual com os textos originais e evidências |
| 2 | Conferência de checklist e requisitos do enunciado | `README.md`, estrutura de pastas, `apresentacao/slides.html` | ChatGPT | Confronto direto com `csi412_tp.pdf` |
| 3 | Revisão técnica do código e do Pull Request #1 (`#1367`) | `06-implementacao/README.md`, fork `bernardomcma/django-helpdesk` | ChatGPT | Issue `#1367`, inspeção dos commits e execução da suíte de testes |

*(Opcional: se também usaram IA para apoio na leitura de módulos extensos, rascunho de Mermaid ou HTML dos slides — como consta no Slide 12 — adicione uma linha 4 aqui para manter 100% de consistência entre os slides e o `ia.md`.)*

---

## 2. Registros Detalhados

### 2.1 Revisão e correção textual da documentação
- **Ferramenta utilizada:** ChatGPT
- **Objetivo:** Auxiliar na correção ortográfica e gramatical, padronização de estilo e clareza dos documentos técnicos (`01-discovery/` a `07-etica/`) e da apresentação.
- **Principais prompts:**
  - *"Corrija a ortografia e a gramática deste texto mantendo o rigor técnico."*
  - *"Melhore a clareza e a concisão deste trecho sem alterar nomes de arquivos, símbolos de código ou o sentido original."*
- **Resultados utilizados:**
  - Ajustes gramaticais, remoção de repetições e reorganização de frases longas para facilitar a leitura e adequar os slides ao tempo de apresentação (8–10 minutos).
- **Resultados descartados:**
  - Reescritas que simplificavam demais termos do domínio ou omitiam referências concretas (nomes de arquivos em `src/helpdesk/`, hashes de commit e identificadores de issues).
- **Como as informações foram verificadas:**
  - Revisão linha a linha pela dupla comparando o texto sugerido com o original e garantindo que todos os caminhos de arquivo, linhas de código e evidências permanecessem intactos.

---

### 2.2 Conferência do checklist e aderência ao enunciado
- **Ferramenta utilizada:** ChatGPT
- **Objetivo:** Conferir se todos os itens obrigatórios do enunciado (`csi412_tp.pdf`) estavam contemplados no repositório e nos slides, identificando eventuais pendências.
- **Principais prompts:**
  - *"Confira se os itens deste trabalho atendem a todos os requisitos do enunciado do professor."*
  - *"Identifique se há algum requisito obrigatório, seção ou arquivo pendente."*
- **Resultados utilizados:**
  - Lista de conferência cruzando as seções do enunciado com a estrutura de pastas (`01-discovery/` a `08-ia/`) e os 12 tópicos obrigatórios da apresentação.
  - Identificação de pendências formais, incluindo o detalhamento do próprio `08-ia/ia.md`.
- **Resultados descartados:**
  - Sugestões genéricas de adicionar seções extras não solicitadas no enunciado que desviariam do foco empírico do trabalho.
- **Como as informações foram verificadas:**
  - Consulta direta ao documento oficial `csi412_tp.pdf` (Seções 3 a 13) e verificação manual de cada pasta e arquivo no repositório.

---

### 2.3 Revisão técnica do código e do Pull Request #1 (Issue `#1367`)
- **Ferramenta utilizada:** ChatGPT
- **Objetivo:** Apoiar a revisão técnica da implementação experimental da [Issue #1367](https://github.com/django-helpdesk/django-helpdesk/issues/1367) no [PR #1](https://github.com/bernardomcma/django-helpdesk/pull/1), buscando lacunas de comportamento, casos de borda e cobertura de testes.
- **Principais prompts:**
  - *"Avalie o Pull Request #1 (`fix/issue-1367-reopened-email-templates`) quanto à aderência à Issue #1367, possíveis regressões e cobertura de testes."*
  - *"Confira novamente o PR #1 após os ajustes aplicados no code review."*
- **Resultados utilizados:**
  - Alerta sobre a necessidade de uma migration de dados para instalações existentes receberem os templates `reopened_*` (incorporada no commit `0ef880ae` via `0044_create_email_template_for_reopened.py` com `RunPython` + `get_or_create()`).
  - Revisão do fluxo de reabertura por e-mail em `src/helpdesk/email.py` (`send_info_email`) e preservação da variável `{{ comment }}` nos templates `reopened_*` (commit `0ef880ae`).
  - Identificação de caso de borda em respostas por e-mail a tickets que **já** estavam com status `REOPENED_STATUS`, posteriormente corrigido no commit `4e732bc2` (*only set `FollowUp.new_status=REOPENED_STATUS` on actual status transition*).
- **Resultados descartados:**
  - **Avaliação qualitativa/subjetiva da IA** sobre o PR ("código pronto para merge"): não foi tratada como prova de qualidade nem substituiu o *code review* humano entre os integrantes da dupla.
  - **Validação em PostgreSQL:** como não foi executada de ponta a ponta no ambiente local, qualquer inferência da IA sobre compatibilidade em PostgreSQL foi descartada e não registrada como resultado confirmado.
- **Como as informações foram verificadas:**
  - Leitura direta da [Issue #1367](https://github.com/django-helpdesk/django-helpdesk/issues/1367) e dos arquivos modificados (`src/helpdesk/update_ticket.py`, `src/helpdesk/email.py`, `src/helpdesk/fixtures/emailtemplate.json`, `0044_create_email_template_for_reopened.py`).
  - Revisão manual do PR #1 entre os integrantes da dupla (Bernardo e Túlio).
  - Execução local dos testes automatizados com Django `5.2.20` em SQLite:
    - Suíte focada (`quicktest.py tests.test_reopened_email_notifications tests.test_email_notifications -v 2`): **17 testes executados, 17 aprovados (`OK`)**.
    - Suíte completa em SQLite durante a revisão assistida: **729 testes executados, 727 aprovados, 2 ignorados, 0 falhas**.

---

## 3. Síntese Crítica sobre o Uso da IA

- **Onde a IA agregou mais valor:** atuou bem como *segunda revisão* (checklist contra o enunciado, clareza textual e levantamento de casos de borda no PR #1, como a reabertura via `email.py` e a migration `0044`).
- **Limitações observadas:** a IA tende a emitir juízos confiantes mesmo sem executar o código ou validar bancos diferentes (ex.: PostgreSQL), além de ocasionalmente sugerir simplificações que enfraquecem a rastreabilidade técnica.
- **Conclusão:** a IA acelerou revisões e apontou hipóteses úteis, mas **toda validação e decisão de engenharia** (commits `41a489e9`, `0ef880ae`, `4e732bc2`, testes automatizados e *code review* da dupla) permaneceu sob responsabilidade humana e baseada em evidências verificáveis do projeto.
