# Registro de uso de Inteligência Artificial

**Disciplina:** CSI412 – Engenharia de Software I  
**Projeto analisado:** django-helpdesk  
**Ferramenta utilizada:** ChatGPT

Este documento apresenta um registro retrospectivo das principais solicitações de auxílio realizadas durante o trabalho. Os prompts foram resumidos conforme a finalidade de cada solicitação, sem pretender reproduzir integralmente o histórico das conversas.

## 1. Revisão e correção textual

- **Objetivo:** auxiliar na correção ortográfica e gramatical e melhorar a clareza dos textos elaborados para a documentação.
- **Principais prompts:**
  - Corrija a ortografia e a gramática deste texto.
  - Melhore a clareza do texto, mantendo seu sentido original.
- **Resultados utilizados:** sugestões de correção textual e ajustes de redação.
- **Resultados descartados:** não há registro individual das sugestões de redação que não foram aproveitadas.
- **Verificação:** comparação das sugestões com o texto original, observando a preservação das informações e do sentido pretendido.

## 2. Verificação do checklist do trabalho

- **Objetivo:** auxiliar na conferência dos requisitos de entrega e na identificação de possíveis pendências.
- **Principais prompts:**
  - Confira se os itens do trabalho estão de acordo com o enunciado do professor.
  - Identifique se há algum requisito ou arquivo obrigatório pendente.
- **Resultados utilizados:** organização dos itens a conferir e identificação de exigências do enunciado, incluindo o registro de uso de IA.
- **Resultados descartados:** não há registro individual de sugestões descartadas nessa atividade.
- **Verificação:** consulta ao enunciado oficial do trabalho para confirmar os requisitos, sem considerar a resposta da IA como evidência.

## 3. Verificação do código e do Pull Request

- **Objetivo:** auxiliar na revisão da implementação experimental relacionada à issue #1367, identificando possíveis problemas no código e na cobertura dos testes.
- **Principais prompts:**
  - Avalie o [Pull Request #1](https://github.com/bernardomcma/django-helpdesk/pull/1).
  - Confira novamente o PR após as alterações realizadas.
- **Resultados utilizados:** identificação da necessidade de uma migration para os novos templates, revisão do envio de notificações na reabertura por e-mail e preservação do comentário na mensagem enviada ao solicitante.
- **Resultados descartados:** a avaliação subjetiva atribuída pela IA não foi considerada evidência da qualidade do código. A validação no PostgreSQL não foi concluída e, portanto, não foi tratada como resultado confirmado.
- **Verificação:** consulta à [issue original #1367](https://github.com/django-helpdesk/django-helpdesk/issues/1367), análise das alterações do PR e execução de testes automatizados durante a revisão assistida. Na versão revisada, a suíte executada em SQLite apresentou 729 testes, com 727 aprovados, 2 ignorados e nenhuma falha. Um teste adicional identificou um caso de borda referente a respostas a tickets já reabertos, registrado como ponto de atenção.

## Considerações finais

A IA foi utilizada como ferramenta de apoio à revisão textual, à conferência do enunciado e à revisão técnica da implementação. As fontes de evidência do trabalho são os artefatos do projeto, como código-fonte, documentação, issues, commits, pull requests e resultados de testes, e não as respostas geradas pela IA.
