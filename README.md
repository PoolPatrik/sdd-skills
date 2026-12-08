# Skills de Spec-Driven Development (SDD)

Conjunto de skills que conduz uma issue da especificação até a revisão, com um arquivo por etapa em `.claude/specs/<issue>/` e um portão humano entre elas. A spec é a fonte de verdade; o `CLAUDE.md` do repositório faz o papel de constituição (as etapas o aplicam, nenhuma o altera).

## Como começar

Na pasta do worktree da issue, chame o roteador:

```
/sdd
```

Ele deduz a issue pelo nome da branch (o número da issue costuma estar no fim do nome, por exemplo `feature-123`), olha `.claude/specs/<issue>/` e diz qual etapa rodar e com qual comando. Ele não executa a etapa. Para forçar uma issue: `/sdd 123`.

## As etapas

| # | Skill | Comando | Produz | Quem executa |
|---|---|---|---|---|
| 1 | `sdd-1-spec` | `/sdd-1-spec <issue>` | `spec.md` | conversa principal |
| 2 | `sdd-2-clarificar` | `/sdd-2-clarificar <issue>` | `spec.md` atualizada | conversa principal |
| 3 | `sdd-3-plano` | `/sdd-3-plano <issue>` | `plano.md` | conversa principal |
| 4 | `sdd-4-analisar` | `/sdd-4-analisar <issue>` | relatório no chat e a linha `Análise:` no `plano.md` | subagente |
| 5 | `sdd-5-implementar` | `/sdd-5-implementar <issue> <tarefa>` | código e testes de uma tarefa | subagente |
| 6 | `sdd-6-revisar` | `/sdd-6-revisar <issue> [branch]` | `revisao.md` | subagente |

O que cada uma faz:

1. **Spec:** escreve o que a entrega faz e por quê (requisitos RF/RNF com critério de aceite, decisões D-nn, pontos em aberto P-nn). Começa por um portão de entrada: se a issue não tem problema concreto, resultado observável e critério de aceite, ela pergunta em vez de inventar decisão de produto.
2. **Clarificar:** faz até 5 perguntas, uma por vez, sobre ambiguidades da spec e grava cada resposta como decisão.
3. **Plano:** transforma a spec em tarefas pequenas (T1, T2...), cada uma com Fecha, Depende de, Arquivos, O que fazer, Aceite e Status. Só nasce de uma spec que você aprovou.
4. **Analisar:** confere consistência entre spec, plano e `CLAUDE.md` (requisito sem tarefa, contradição, ambiguidade, teste que não prova nada). Somente leitura, exceto a linha `Análise:` gravada depois do seu ok.
5. **Implementar:** implementa uma única tarefa, roda o Aceite e marca `Status: concluída`. Não commita.
6. **Revisar:** compara o código da branch com a spec e grava `revisao.md` (situação por requisito, achados com arquivo e linha).

## Portões

Cada etapa termina esperando o seu ok. Pular um portão é permitido, mas as skills avisam que o risco de retrabalho aumenta.

- Antes da 1: a issue está pronta?
- Depois da 1: a spec está correta? (relatório de qualidade)
- Depois da 2: não resta ambiguidade que mude o plano.
- Depois da 3: o plano está correto? (relatório de qualidade)
- Depois da 4: spec e plano não se contradizem. O ok grava a linha `Análise:`.
- Depois da 5: você confere o diff e o resultado dos testes.

## Fluxo recomendado: uma conversa só

1. Rode as etapas 1 a 3 na conversa principal, porque têm perguntas e aprovações suas, e as decisões ficam no contexto.
2. Para as etapas 4, 5 e 6, a conversa principal delega a um subagente (`Agent`, `general-purpose`). O subagente começa sem histórico, lê o código fora da conversa e devolve só o relatório. A conversa principal confere o retorno antes de repassar.
3. O subagente não conversa com você: se precisar de pergunta ou ok, devolve o motivo e a conversa principal pergunta.

Se o contexto pesar, um `/clear` entre o plano e a implementação não perde nada: o estado está nos arquivos.

## Rodar uma skill sozinha

Toda skill funciona chamada direto, sem passar pelo roteador, na conversa em que você a chamar e sem subagente (a não ser que você peça). Exemplos:

```
/sdd-5-implementar 123 T2
/sdd-6-revisar 123
/sdd-4-analisar 123
```

O estado vem dos arquivos, então dá para retomar qualquer etapa em outra conversa ou outro dia.

## Arquivos de uma issue

```
.claude/specs/<issue>/
    spec.md      # etapas 1 e 2
    plano.md     # etapa 3 (linha Análise: na etapa 4; Status das tarefas na 5)
    revisao.md   # etapa 6
```

Identificadores usados em todos os documentos: `RF-nn` e `RNF-nn` (requisitos), `D-nn` (decisões, com alternativas descartadas), `P-nn` (pontos em aberto, com recomendação e responsável), `T-n` (tarefas).

`Status` de uma tarefa: `pendente`, `implementada, aceite pendente` ou `concluída` (só depois de o Aceite passar).

## Regras que valem em todas as etapas

- Nada é commitado nem publicado no tracker sem o seu ok.
- Mudou o requisito: muda a `spec.md` primeiro, depois o plano. Alterar spec ou plano depois da análise apaga a linha `Análise:`, e a análise roda de novo.
- Toda pergunta com recomendação traz o motivo da recomendação de forma explícita, e a opção recomendada vem primeiro, marcada "(Recomendada)".
- O `CLAUDE.md` já está no contexto da sessão: as skills não o releem.
- Código que já está na branch (modo retroativo): a spec e o plano continuam descrevendo o que a entrega deve fazer, e as etapas 1 e 3 leem `references/modo-retroativo.md` nesse caso.

## Instalação

O Claude Code carrega skills de `.claude/skills/<nome>/SKILL.md`. Copie as sete pastas deste repositório (`sdd`, `sdd-1-spec`, `sdd-2-clarificar`, `sdd-3-plano`, `sdd-4-analisar`, `sdd-5-implementar`, `sdd-6-revisar`) para `.claude/skills/` do projeto, ou para `~/.claude/skills/` se quiser em todos os projetos.

Para manter uma cópia só e usar em vários projetos, ligue cada pasta por link simbólico ou junction. No Windows (PowerShell):

```powershell
New-Item -ItemType Junction -Path "<projeto>\.claude\skills\sdd-1-spec" -Target "<este-repositorio>\sdd-1-spec"
```

Repita para as outras pastas. Para remover uma junction sem apagar a pasta de origem, use `cmd /c rmdir <caminho>`.

## Adaptar ao seu projeto

- Os textos usam `origin/master` como branch principal. Troque por `origin/main` (ou a sua) se for o caso.
- As skills assumem um `CLAUDE.md` na raiz do repositório com as regras do projeto, que elas aplicam sem reler. Sem ele, as etapas ainda funcionam, mas deixam de conferir as convenções.
- A etapa 6 usa, se existir, um arquivo de regras de revisão do projeto, lido por seção.
- Os modelos de `spec.md` e `plano.md` ficam em `sdd-1-spec/references/modelo-spec.md` e `sdd-3-plano/references/modelo-plano.md`. O modo retroativo (branch que já tem código) fica em `references/modo-retroativo.md` nas etapas 1 e 3.
- Depois de renomear uma skill, o `name:` do frontmatter, a pasta e o link precisam bater.