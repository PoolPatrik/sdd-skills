---
name: sdd-2-clarificar
description: Etapa 2 do SDD. Encontra ambiguidades e lacunas na spec.md, faz até 5 perguntas objetivas, uma por vez, com recomendação, e grava as respostas na própria spec. Argumento, o número da issue.
user-invocable: true
---

# sdd-2-clarificar: tirar a ambiguidade antes do plano

Corrigir uma ambiguidade agora custa uma resposta. Depois do plano, custa código. Esta etapa não escreve código, não propõe solução técnica e só altera `.claude/specs/<issue>/spec.md`.

## Antes de começar

1. Leia `spec.md` (o `CLAUDE.md` já está no contexto, não o releia). Se a spec não existir, peça para rodar `/sdd-1-spec` primeiro.
2. Se o usuário disser que vai pular a clarificação (spike, exploração), prossiga sem perguntar, mas avise que o risco de retrabalho no plano aumenta.

## Passo 1: varredura de cobertura (interna)

Para cada categoria, marque Claro, Parcial ou Ausente. Não mostre o mapa, a não ser que nenhuma pergunta seja necessária.

- **Escopo e comportamento:** objetivo e critério de sucesso, "fica fora", perfis de usuário.
- **Dados:** entidades, campos, unicidade, ciclo de vida, volume, nulo e vazio.
- **Fluxo e tela:** jornadas críticas, estados de erro, vazio e carregamento, textos e idiomas.
- **Não funcional:** caminho quente, cache e defasagem do dado, bancos de dados suportados, migration, privacidade de dados, segurança e permissões, rollout (ordem de deploy, dado já gravado, fallback) e observabilidade (log e métrica em produção).
- **Integração e compatibilidade:** serviços externos e falha deles, cliente desatualizado (app móvel, agentes instalados), contrato de API existente.
- **Casos de borda:** cenário negativo, concorrência, dado legado.
- **Restrições e trade-offs:** o que foi descartado e por quê.
- **Terminologia:** o mesmo conceito com dois nomes.
- **Teste:** critério de aceite que ninguém consegue transformar em teste, adjetivo sem número ("rápido", "simples").
- **Pontos em aberto:** cada P-nn existente.

Cada categoria Parcial ou Ausente é candidata a pergunta, exceto se a resposta não mudar a implementação nem o teste, ou se o assunto for método de implementação, escolha de tecnologia ou divisão em tarefas (isso é do plano).

## Passo 2: fila de perguntas (máximo 5)

- Priorize por impacto vezes incerteza. Prefira o que evita retrabalho e desalinhamento do critério de aceite.
- Comece pelos P-nn existentes que não dependem de outra pessoa. Os que dependem do responsável pelo produto ou de terceiros não são perguntados aqui: confirme que estão com o responsável e a recomendação registrados.
- Não pergunte o que a spec, a issue ou o `CLAUDE.md` já respondem, nem preferência de estilo.
- Não revele as perguntas seguintes antecipadamente.

## Passo 3: perguntar, uma de cada vez

Use `AskUserQuestion`, uma pergunta por chamada.

- O texto é uma pergunta completa, que termina em `?` e se entende sozinha. Nunca um rótulo ("Matriz de dispositivos (RF-04)").
- Diga em uma frase por que importa (o que ficaria errado ou retrabalhado).
- **Opção que descreve comportamento do código ou de um teste só entra depois de conferida no código.** Leia o trecho ou o teste (com `git grep` e leitura por faixa, sem abrir arquivos inteiros) antes de montar a opção, e cite a evidência (arquivo e método, ou nome do teste) na descrição. Descrever de memória ou pelo nome do método leva a opções invertidas. Se não for possível conferir, diga isso na pergunta em vez de afirmar. Se perceber depois que uma opção estava errada, avise o usuário, não grave a resposta e pergunte de novo com a descrição correta.
- Dê de 2 a 4 opções que se excluem. A primeira é a recomendada e termina com "(Recomendada)"; a descrição dela começa pelo motivo da recomendação (o que evita ou garante em comparação com as outras opções), e as demais dizem o que cada uma implica. Recomendação sem motivo explícito não vale.
- Se a resposta for livre e curta, ofereça sugestão e peça resposta de até 5 palavras.
- Se a resposta for ambígua, peça desambiguação sem contar como pergunta nova.
- Pare quando as ambiguidades críticas acabarem, quando o usuário disser "chega" ou ao chegar a 5.

## Passo 4: gravar depois de cada resposta

Atualize a `spec.md` na hora, sem esperar o fim:

- A resposta vira **decisão** nova (D-nn, próximo número livre), com quem decidiu e o motivo. Quando havia outra opção plausível, registre-a em sub-item como alternativa descartada, com o motivo. Se respondia um P-nn, remova-o de "Pontos em aberto" (ou deixe "Fechado: ... (D-nn)").
- Aplique a decisão na seção que ela afeta: requisito funcional, critério, requisito não funcional, caso de borda, termos ou escopo. Troque a frase ambígua, não acrescente uma segunda contradizendo a primeira.
- Termo em conflito: padronize em toda a spec.
- Vagueza vira número ou critério verificável.
- Mantenha a ordem e a numeração das seções e dos itens existentes. Não renumere.

## Passo 5: validar

Depois de cada gravação e no final:

- Uma decisão nova por resposta aceita, sem duplicata.
- Nenhuma frase antiga contradiz a resposta.
- Nenhum P-nn respondido continua aberto.
- Os termos estão uniformes.
- Nenhum requisito ganhou detalhe de implementação.

## Relatório final

- Perguntas feitas e respondidas, e o caminho da spec.
- Seções alteradas.
- Tabela de cobertura por categoria: Resolvido, Adiado (passou do limite ou é assunto do plano), Claro, Pendente (baixo impacto).
- P-nn que continuam abertos e com quem estão.
- Recomendação: seguir para `/sdd-3-plano <issue>` ou rodar a clarificação de novo depois do plano.

Se não houver ambiguidade relevante, diga "Nenhuma ambiguidade crítica que justifique clarificação", mostre a cobertura resumida e sugira o plano.
