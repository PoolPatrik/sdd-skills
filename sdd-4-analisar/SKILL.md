---
name: sdd-4-analisar
description: Etapa 4 do SDD. Análise de consistência entre spec.md, plano.md e CLAUDE.md, somente leitura. Aponta requisito sem tarefa, tarefa sem origem, contradições e ambiguidades, antes de implementar. Argumento, o número da issue.
user-invocable: true
---

# sdd-4-analisar: consistência entre spec, plano e regras

Segundo portão humano. Rode depois de `sdd-3-plano` e antes de `sdd-5-implementar`, de preferência por um subagente sem o histórico de quem escreveu os documentos.

## Execução em subagente

Roda sozinha (`/sdd-4-analisar <issue>`) na conversa em que for chamada. Quando a conversa principal orquestra o ciclo (ver `sdd`), ela delega a análise a um subagente (`Agent`, `general-purpose`) sem o histórico de quem escreveu os documentos:

- O briefing traz a issue e manda ler `.claude/sdd/sdd-4-analisar/SKILL.md`, executar os passos 1 a 6 e devolver o relatório, ignorando esta seção e os passos 7 e 8.
- A conversa principal confere por amostragem alguns achados no código (arquivo e linha), apresenta o relatório e faz os passos 7 e 8.
- Sem a ferramenta `Agent`, a análise roda na própria conversa.
## Regra principal: somente leitura

Não modifique nenhum arquivo, exceto a linha `Análise:` do passo 8. A saída é um relatório no chat. Ao final, ofereça propor correções para os principais achados, mas só altere algo se o usuário pedir e aprovar.

O `CLAUDE.md` tem autoridade sobre a spec e o plano. Conflito com ele é CRÍTICO e se resolve mudando a spec ou o plano, não relativizando a regra. Se a regra em si precisa mudar, isso é outra decisão, fora desta análise.

## Passos

1. **Carregar** `.claude/specs/<issue>/spec.md` e `plano.md` (o `CLAUDE.md` já está no contexto, não o releia). Se faltar spec ou plano, pare e diga qual skill rodar.
2. **Montar os inventários** (internos, não os despeje no relatório):
   - requisitos: RF-nn, RNF-nn e critérios de aceite;
   - decisões D-nn e pontos em aberto P-nn;
   - tarefas T-n com Fecha, Depende de, Arquivos e Aceite;
   - regras do `CLAUDE.md` aplicáveis.
3. **Verificar, em ordem de prioridade:**
   - **A. Cobertura:** requisito sem nenhuma tarefa; tarefa sem requisito, decisão ou regra de origem; RNF sem como conferir; tarefa sem aceite verificável; caso de borda sem tarefa ou teste que o cubra; RNF de rollout ou observabilidade sem conferência na verificação; RF sem Origem.
   - **B. Contradição:** plano contra decisão da spec; plano ou spec contra o `CLAUDE.md`; duas tarefas que alteram o mesmo arquivo sem dependência entre elas; ordem que usa algo antes de ser criado.
   - **C. Ambiguidade:** adjetivo sem critério ("rápido", "simples"); marcador sem resolução ("TODO", "???"); P-nn aberto que bloqueia tarefa sem estar listado em "Antes de começar".
   - **D. Existência:** arquivos, classes e métodos citados no plano que não existem no código (confira com `git grep`, sem inventar), ou que já mudaram em `origin/master`.
   - **E. Terminologia:** o mesmo conceito com nomes diferentes entre os documentos.
   - **F. Escopo:** tarefa que implementa algo listado em "Fica fora"; tarefa só de documentação (a documentação vai na tarefa que a desatualiza); decisão nova que aparece no plano e não na spec.
   - **G. Estado atual:** o "Estado atual" da spec descreve algo que o código de `origin/master` não faz mais ou nunca fez (confira os arquivos e métodos citados).
   - **H. Prova do teste:** para cada RF cujo teste já existe, o teste falha quando a regra é violada? Compare as colunas e os valores que ele confere com o que o RF promete. Teste que só confere valores que já saíam certos antes da correção não prova nada: compare com o comportamento de `origin/master` lendo o código antigo. Não rode o teste: se o código antigo não bastar para concluir, registre "H não conclusivo: precisa rodar o teste contra `origin/master`" no relatório, e quem decide rodar é o usuário. Registre como ALTO o RF cujo teste passa sem a correção.
   - **I. Critério sem valor:** requisito cujo critério nomeia um comportamento ("o banco consome primeiro a última faixa") mas não traz entrada e saída esperadas, nem teste que as fixe. Recomende abrir um P-nn com o responsável, em vez de inventar os valores.
   - **J. Precedente:** tarefa sem **Segue**; Segue que aponta para arquivo ou método que não existe em `origin/master` (confira com `git grep`) ou que é legado; "sem precedente" sem D-nn aprovado na spec; comportamento novo da spec sem precedente citado no "Estado atual" nem D-nn ou P-nn. Registre como ALTO.
4. **Severidade:**
   - **CRÍTICO:** viola regra do `CLAUDE.md`, requisito essencial sem tarefa, plano que contradiz decisão da spec.
   - **ALTO:** requisito conflitante ou duplicado, critério que não vira teste, referência a código que não existe, P-nn bloqueante fora de "Antes de começar", padrão sem precedente que a spec não decidiu.
   - **MÉDIO:** deriva de terminologia, requisito não funcional sem tarefa, caso de borda mal especificado.
   - **BAIXO:** redação e redundância que não afetam a execução.
5. **Relatório** (limite de 50 achados, o resto em um resumo):

   | ID | Categoria | Severidade | Onde | Achado | Recomendação |
   |---|---|---|---|---|---|

   Em seguida:

   - tabela de cobertura (requisito, tarefas que o fecham, observação);
   - tarefas sem origem;
   - conflitos com o `CLAUDE.md`;
   - métricas: total de requisitos, total de tarefas, percentual de requisitos com tarefa, achados por severidade.

6. **Próximos passos:**
   - se houver CRÍTICO ou ALTO, recomende resolver antes de `/sdd-5-implementar` e diga qual documento muda (spec ou plano) e qual skill ajuda (`/sdd-2-clarificar`, `/sdd-3-plano`);
   - se houver só MÉDIO e BAIXO, o usuário pode seguir, com as sugestões de melhoria;
   - sem achados, relate a cobertura e libere a implementação.
7. Pergunte com `AskUserQuestion`: "Quer que eu proponha as correções dos principais achados?", com a recomendação primeiro e o motivo explícito na descrição (por exemplo, o número de achados CRÍTICO e ALTO que bloqueiam a implementação). Não aplique.
8. Com o ok do usuário para seguir à implementação, a conversa principal grava no `plano.md`, logo abaixo da frase inicial, a linha `**Análise:** <data>, <n> CRÍTICO, <n> ALTO, <n> MÉDIO, <n> BAIXO.` É a única alteração de arquivo desta etapa, e a `sdd-5-implementar` a usa como prova de que o portão foi feito.

## Princípios

- Poucos achados de alto sinal valem mais que muitos de baixo.
- Cite o identificador (RF, RNF, D, P, T) e o arquivo e a linha, não descrições genéricas.
- Não invente seção ausente: se não existe, relate que não existe.
- O resultado é determinístico: rodar de novo sem mudança dá os mesmos achados.
