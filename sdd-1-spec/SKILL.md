---
name: sdd-1-spec
description: Etapa 1 do SDD. Escreve a spec.md de uma issue (o quê e por quê, com requisitos testáveis, decisões e pontos em aberto) em .claude/specs/<issue>/. Argumento, o número da issue.
user-invocable: true
---

# sdd-1-spec: escrever a especificação

Produz `.claude/specs/<issue>/spec.md`. A spec diz o que a entrega faz e por quê. O como (arquivos, classes, ordem de trabalho) é do plano. O modelo está em `references/modelo-spec.md`.

## Antes de começar

1. O `CLAUDE.md` do repositório já está no contexto da sessão: não o releia. As regras aplicáveis dele entram na seção "Regras do CLAUDE.md aplicáveis".
2. Obtenha o texto completo da issue, com comentários e imagens. Se a CLI do tracker (`gh`, `glab` etc.) não estiver disponível ou a issue não for encontrada, peça o texto ao usuário. Não invente o que a issue não diz.
3. Se `.claude/specs/<issue>/spec.md` já existir, não sobrescreva: pergunte com `AskUserQuestion`, recomendação primeiro e motivo da recomendação explícito na descrição, se é para atualizar a spec existente.
4. Rode `git log origin/master..HEAD --oneline`. Se houver commits que implementam a entrega (a branch já tem código), leia `references/modo-retroativo.md` e siga-o junto com os passos abaixo. Sem commits, ignore esse arquivo.

## Passo 0: portão de entrada, a issue está pronta?

A IA não inventa decisão de produto. Antes de escrever, confira a issue contra esta lista:

- O problema ou a motivação está descrito de forma concreta (não "melhorar a experiência").
- O resultado esperado é observável.
- Há critério de aceite que dá para virar teste, ou ao menos uma descrição clara do comportamento esperado.
- O que fica de fora está dito, ou dá para deduzir sem risco.
- Comentários e imagens da issue não contradizem a descrição.

Se algo falhar, diga exatamente o que falta e **pergunte ao usuário** (`AskUserQuestion`, com a sua recomendação como primeira opção, terminada em "(Recomendada)" e com o motivo da recomendação explícito na descrição). O que ele responder entra como decisão (D-nn); o que ele não souber ou depender de terceiros entra como ponto em aberto (P-nn) com o responsável. Não preencha a lacuna com suposição de produto.

## Passos

1. **Ler o código relevante** sem checkout, a partir de `origin/master` (`git fetch` e `git show origin/master:<arquivo>`, `git grep` em `origin/master`). Registre a data do código lido no cabeçalho. Procure o que a entrega toca: telas, serviços, endpoints, campos, i18n, quem mais lê o que vai mudar. Descreva o resultado em "Estado atual", com arquivo e método reais.
   - **Precedente.** Para cada comportamento novo que a issue pede (rota, campo, tela, forma de gravar, regra, texto), procure com `git grep` em `origin/master` se o sistema já faz algo equivalente. Registre em "Estado atual" o arquivo e o método encontrados, ou "sem precedente". Só conta como precedente o padrão vigente: código que o projeto trata como legado ou como exceção não vale.
2. **Escrever a spec** no modelo, com estas regras:
   - **Objetivo, Escopo e requisitos descrevem comportamento observável.** Nome de classe, arquivo ou tecnologia só entra onde ancora o requisito (em Termos e Decisões). Como implementar fica para o plano.
   - **Todo requisito tem critério de aceite verificável.** "Rápido" não é critério; "o endpoint não faz consulta ao banco" é. Se ninguém deriva um teste do requisito, ele não é requisito.
   - **Escopo tem "Entra" e "Fica fora".** "Fica fora" é obrigatório e explica o motivo de cada item. Sem ele, a IA expande a entrega.
   - **Numere tudo**: RF-nn, RNF-nn, D-nn, P-nn.
   - **Todo RF tem Origem**: de onde veio (descrição da issue, comentário com autor e data, decisão do responsável pelo produto, suporte, bug). Quem lê o plano e a análise precisa saber a quem perguntar.
   - **Estado atual** descreve como o sistema funciona hoje, com referência a arquivo e método reais, só no nível necessário para fundamentar os requisitos e as decisões. A mudança por arquivo é do plano.
   - **Casos de borda** é seção própria: dado nulo ou vazio, valor acima do limite, dado legado, cliente desatualizado, falha de serviço externo, concorrência. Cada caso diz o comportamento esperado.
   - **Requisitos não funcionais** cobrem, quando se aplicam: caminho quente (ambiente, requisição, job), cache e defasagem do dado, bancos de dados suportados, migration, privacidade de dados (LGPD, GDPR), i18n, compatibilidade com clientes desatualizados (app móvel, agentes instalados), testes, **rollout** (ordem de deploy entre os serviços, dado já gravado antes da entrega, fallback) e **observabilidade** (o que é registrado em log ou métrica para saber se funciona em produção). Se não se aplica, não escreva "N/A": só omita.
   - **Decisão (D-nn)** é o que já foi decidido, com quem decidiu e o motivo. Quando a decisão não é óbvia e havia outro caminho plausível, registre em sub-item as **alternativas descartadas** e por que cada uma foi descartada. **Ponto em aberto (P-nn)** é o que falta decidir, com recomendação e quem decide.
   - **Comportamento sem precedente é decisão, não suposição.** Quando a issue exige algo que o sistema ainda não faz de forma equivalente, abra um P-nn (ou, se o usuário já respondeu, um D-nn com as alternativas descartadas), com a recomendação de seguir o padrão mais próximo que existe. Não o implemente por conta própria.
   - Faça palpites razoáveis para lacunas pequenas e registre-os como decisão. Só abra P-nn para o que muda escopo, segurança, dado de cliente ou comportamento visível e não tem padrão razoável. Priorize escopo, depois segurança e privacidade, depois comportamento, depois detalhe técnico.
3. **Autoverificação.** Releia a spec contra a lista abaixo, corrija e repita até passar (máximo 3 rodadas):
   - Nenhum requisito descreve implementação.
   - Todo RF tem Origem e critério de aceite verificável.
   - Todo RNF tem como ser conferido (teste, busca no código, comando).
   - O estado atual cita arquivo e método que existem (confira com `git grep`).
   - "Fica fora" existe e justifica cada item.
   - Casos de borda relevantes estão cobertos, cada um com o comportamento esperado.
   - Rollout e observabilidade foram considerados (presentes, ou claramente sem efeito).
   - Decisão não óbvia traz as alternativas descartadas.
   - Todo comportamento novo tem o precedente citado no "Estado atual", ou um D-nn ou P-nn que o assume como novo.
   - Todo P-nn tem recomendação e responsável.
   - Os termos têm um nome só em toda a spec.
   - Nada do que a issue pede ficou sem requisito.
4. **Relatório de qualidade e portão.** Mostre ao usuário a lista acima com cada item marcado (`[x]` ou `[ ]` com o motivo), um resumo (requisitos, decisões, pontos em aberto) e o caminho do arquivo. Peça que leia a spec e diga se ela está correta antes da próxima etapa, e sugira `/sdd-2-clarificar <issue>`. Se o usuário pedir ajuste, itere até ele aprovar.

## O que não fazer

- Não escrever plano, tarefas nem código.
- Não copiar a issue: a spec organiza e completa o que a issue diz.
- Não deixar "N/A": seção que não se aplica é removida.
