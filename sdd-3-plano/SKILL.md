---
name: sdd-3-plano
description: Etapa 3 do SDD. Transforma a spec.md em plano.md, com tarefas pequenas, ordenadas e verificáveis (T1, T2...), cada uma ligada aos requisitos que fecha. Argumento, o número da issue.
user-invocable: true
---

# sdd-3-plano: o como técnico, em tarefas

Produz `.claude/specs/<issue>/plano.md`. O plano diz como a spec será implementada e em que ordem. Ele não muda o que a spec decidiu: se descobrir que a spec está errada ou incompleta, pare e proponha a alteração na spec (o usuário decide), em vez de contorná-la no plano. O modelo está em `references/modelo-plano.md`.

## Antes de começar

1. Leia `spec.md` (o `CLAUDE.md` já está no contexto, não o releia). Sem spec, peça `/sdd-1-spec`.
2. **Aprovação da spec.** O plano só nasce de uma spec aprovada. Se nesta conversa o usuário não disse que a spec está correta, pergunte com `AskUserQuestion`: "A spec está correta? Posso gerar o plano?", com a opção recomendada primeiro e o motivo da recomendação explícito na descrição (por exemplo, quantos P-nn ainda estão abertos e se algum bloqueia tarefa), e espere o sim. Se ele pedir ajuste, a alteração é na spec (e `/sdd-2-clarificar` se houver ambiguidade), não no plano.
3. Liste os P-nn abertos. Se algum bloquear uma tarefa, a tarefa depende dele e isso vai em "Antes de começar". Se algum bloquear o plano inteiro, avise o usuário e sugira `/sdd-2-clarificar` antes de seguir.
4. Se `plano.md` já existir, não sobrescreva: pergunte com `AskUserQuestion`, recomendação primeiro e motivo da recomendação explícito na descrição, se é para atualizar.
5. Rode `git log origin/master..HEAD --oneline`. Se houver commits que já implementam tarefas (a branch já tem código), leia `references/modo-retroativo.md` e siga-o junto com os passos abaixo. Sem commits, ignore esse arquivo.

## Passos

1. **Ler o código** que as tarefas vão tocar (a partir da branch principal, `origin/master` nestes textos, ou do worktree da issue). Cada arquivo citado no plano precisa existir, ou ser marcado como "novo". Confirme nomes de métodos, classes e arquivos com `git grep`, sem citar de memória.
2. **Conferir contra o `CLAUDE.md`.** Cada regra que a spec lista em "Regras do CLAUDE.md aplicáveis" tem de aparecer na tarefa que a cumpre (por exemplo, o padrão de nome de teste, a organização de classes, o índice de banco, a migration, o teste de performance). Plano que contradiz o `CLAUDE.md` muda o plano.
3. **Dividir em tarefas.** Regras:
   - Ordem da base para a ponta: dados e ambiente, serviço, endpoint, retirada do que sai, front, verificação.
   - Tarefa pequena: um assunto, um conjunto de arquivos que cabe em uma revisão. Duas tarefas não editam o mesmo arquivo sem dependência explícita entre elas.
   - Cada tarefa tem **Fecha** (RF, RNF e D que ela cumpre), **Segue**, **Arquivos**, **O que fazer** e **Aceite**.
   - **Segue** diz qual padrão existente a tarefa repete: arquivo e método de `origin/master` (confirmados com `git grep`) que já fazem algo equivalente. Se não há equivalente, diz "sem precedente" e cita o D-nn da spec que o aprovou. Tarefa sem precedente e sem D-nn não entra no plano: a spec muda primeiro. Só conta como precedente o padrão vigente, não o legado.
   - **Aceite verificável**: um teste que falha se a regra for violada, um comando que passa, uma busca no código com resultado esperado. "Funciona" não é aceite.
   - **Aceite sem valor esperado:** se o critério da spec nomeia um comportamento mas não traz os valores, não invente. Abra um P-nn na spec com o responsável e recomendação (por exemplo, executar o cenário, confirmar os valores com o dev e só então gravar o teste), e diga em "Antes de começar" que ele bloqueia só o teste correspondente.
   - Dependências entre tarefas ficam explícitas ("Depende de: T2").
   - **Sem tarefa só de documentação.** A atualização de uma página de documentação (e do índice do site de docs, se houver) vai dentro da tarefa que a desatualiza, listada em Arquivos e no Aceite. A verificação final confere que nenhuma página ficou desatualizada.
   - Inclua uma tarefa final de **Verificação** (testes dos projetos afetados, o formatador e o linter do projeto, busca de padrões proibidos no diff, conferência visual que o usuário faz). Quando a spec tem RNF de rollout ou observabilidade, a verificação diz como conferi-los (ordem de deploy, log esperado). Quando a issue pede, inclua uma tarefa de **texto da issue**.
4. **Cobertura.** Todo RF, RNF e D da spec aparece em "Fecha" de pelo menos uma tarefa, ou em "Fora deste plano" com o motivo. Toda tarefa fecha pelo menos um item da spec ou uma regra do `CLAUDE.md`. Anote o que não encontrou origem.
5. **Fora deste plano.** Liste o que é tentador e não entra, com o motivo.
6. **Relatório de qualidade e portão.** Mostre ao usuário o checklist abaixo marcado (`[x]` ou `[ ]` com o motivo), o resumo (número de tarefas, dependências, itens fora) e sugira `/sdd-4-analisar <issue>`:
   - Todo RF, RNF e D da spec está coberto, ou fora com motivo.
   - Toda tarefa tem Fecha, Depende de, Arquivos, O que fazer e Aceite.
   - Todo Aceite é verificável (teste, comando ou busca com resultado esperado).
   - Todo arquivo citado existe, ou está marcado como novo.
   - As regras do `CLAUDE.md` listadas na spec aparecem nas tarefas que as cumprem.
   - Nenhuma tarefa é só de documentação.
   - Rollout e observabilidade da spec têm como ser conferidos.
   - Nenhuma decisão nova foi criada no plano.
   - Toda tarefa tem Segue com um precedente que existe, ou "sem precedente" com o D-nn que o aprovou.

## O que não fazer

- Não escrever código.
- Não introduzir padrão sem precedente que a spec não tenha decidido.
- Não criar decisão nova no plano: decisão vai para a spec (D-nn), que é a fonte de verdade.
- Não incluir tarefa "refatorar tudo" nem melhoria que a spec não pede.
- Não citar arquivo ou método sem ter conferido que existe.
