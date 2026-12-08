---
name: sdd
description: Mostra em que etapa do ciclo de Spec-Driven Development está uma issue (olhando .claude/specs/<issue>/) e qual skill rodar em seguida. Use ao começar ou retomar o trabalho em uma issue. Argumento opcional, o número da issue.
user-invocable: true
---

# Ciclo SDD

A especificação é a fonte de verdade. Cada etapa produz um arquivo em `.claude/specs/<issue>/` que alimenta a seguinte, e um humano valida cada etapa antes da próxima. O `CLAUDE.md` do repositório faz o papel de constituição: as etapas o aplicam e nenhuma o altera. Ele é carregado automaticamente em toda sessão (inclusive em subagentes), então nenhuma etapa o relê: reler duplica o contexto.

| # | Skill | Lê | Produz |
|---|---|---|---|
| 1 | `sdd-1-spec` | issue, código | `spec.md` |
| 2 | `sdd-2-clarificar` | `spec.md` | `spec.md` atualizada |
| 3 | `sdd-3-plano` | `spec.md`, código | `plano.md` |
| 4 | `sdd-4-analisar` | `spec.md`, `plano.md` | relatório no chat e a linha `Análise:` no `plano.md` |
| 5 | `sdd-5-implementar` | uma tarefa do `plano.md` e os itens da `spec.md` que ela fecha | código e testes dessa tarefa |
| 6 | `sdd-6-revisar` | `spec.md`, branch | `revisao.md` |

Portões: antes da 1 (a issue tem problema concreto, resultado observável e critério de aceite; a IA não inventa decisão de produto), depois da 1 e do plano (relatório de qualidade e aprovação explícita do usuário), depois da 2 (a spec não tem mais ambiguidade que mude o plano) e depois da 4 (spec e plano não se contradizem). Pular um portão é permitido, mas avise o usuário de que o risco de retrabalho aumenta.

## Sessão e subagentes

O ciclo roda em uma única conversa, e cada skill também roda sozinha, chamada direto pelo usuário (por exemplo `/sdd-5-implementar 123 T2`): nesse caso ela roda na conversa em que foi chamada, sem subagente, a não ser que o usuário peça. O modo subagente abaixo é uma orquestração da conversa principal, não um requisito da skill.

- **Etapas 1 a 3 na própria conversa.** Elas têm perguntas e portões humanos (confirmar a issue, responder a clarificação, aprovar a spec e o plano), e as decisões tomadas ficam no contexto para as etapas seguintes.
- **Etapas 4, 5 e 6 em subagente** (ferramenta `Agent`, tipo `general-purpose`). O subagente começa sem o histórico, faz a leitura pesada fora da conversa e devolve só o relatório. Na 4 e na 6 isso dá independência a quem confere; na 5, mantém fora da conversa o código lido e a saída dos testes.
- O subagente não conversa com o usuário: o que exigir pergunta ou ok volta no relatório e quem pergunta é a conversa principal. Ao delegar, o briefing diz a issue (e a tarefa ou a branch) e manda o subagente ler o `SKILL.md` da etapa em `.claude/sdd/<skill>/SKILL.md`, ignorando a seção "Execução em subagente". O briefing não copia o texto da skill, nem a conversa, nem a opinião de quem escreveu os documentos. Cada skill diz o que fica com a conversa principal e o que vai ao subagente.
- A conversa principal confere o retorno antes de repassá-lo ao usuário (arquivos gravados, status da tarefa, resultado dos testes) e não o dá como pronto só pelo resumo do subagente.

## O que fazer ao ser chamada

1. Se o usuário não passou a issue, deduza-a do nome da branch (`git branch --show-current`, o número da issue costuma estar no fim do nome, por exemplo `feature-123`). Se não conseguir, pergunte.
2. Liste `.claude/specs/<issue>/`. Se a pasta não existir, a etapa é a 1.
3. Descubra a etapa:
   - sem `spec.md`: rodar `sdd-1-spec`;
   - `spec.md` com pontos em aberto (P-nn) que ainda não foram clarificados: rodar `sdd-2-clarificar`;
   - `spec.md` sem `plano.md`: rodar `sdd-3-plano`;
   - `plano.md` sem a linha `Análise:` no cabeçalho: rodar `sdd-4-analisar`;
   - `plano.md` com tarefas sem `Status: concluída` (`pendente` ou `implementada, aceite pendente`): rodar `sdd-5-implementar` com a próxima tarefa cujas dependências estão concluídas;
   - todas as tarefas concluídas, sem `revisao.md`: rodar `sdd-6-revisar`.
4. Informe a etapa, o motivo e o comando exato a rodar. Não execute a skill por conta própria.

## Regras comuns a todas as etapas

- Mudou o requisito: muda a `spec.md` primeiro, depois o plano. Código sem spec correspondente é sinal de problema.
- Spec e plano evoluem junto com o código. Spec desatualizada é pior do que não ter spec.
- Numere o que será citado: RF-nn, RNF-nn, D-nn, P-nn, T-n. Sem número, a IA confunde itens parecidos.
- Alterar `spec.md` ou `plano.md` depois da análise apaga a linha `Análise:` do plano: a análise roda de novo.
- Nada é commitado nem publicado no tracker (GitHub, GitLab etc.) sem o ok do usuário.
- Em todas as etapas, toda pergunta com recomendação (AskUserQuestion ou texto) diz o motivo da recomendação de forma explícita, na descrição da opção recomendada: o que ela evita ou garante em comparação com as outras. Recomendação sem motivo não vale.
- Texto das specs e dos planos claro e direto, no idioma do time.
