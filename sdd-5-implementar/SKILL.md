---
name: sdd-5-implementar
description: Etapa 5 do SDD. Implementa uma única tarefa do plano.md (por exemplo T2), com testes, dentro do escopo dela, e marca a tarefa como concluída. Argumentos, o número da issue e o id da tarefa.
user-invocable: true
---

# sdd-5-implementar: uma tarefa por vez

Implementa só a tarefa pedida. Falhou, volta-se à tarefa (ou à spec), não a um prompt maior. Revisão humana continua obrigatória.

## Execução em subagente

Roda sozinha (`/sdd-5-implementar <issue> <tarefa>`) na conversa em que for chamada. Quando a conversa principal orquestra o ciclo (ver `sdd`), ela delega ao subagente (`Agent`, `general-purpose`) o que vem depois do item 2 do "Antes de começar", e o resto fica com ela:

- **Conversa principal:** itens 1 e 2 do "Antes de começar" (escolher a tarefa e o portão da análise, que exigem pergunta ao usuário), o briefing e a conferência do retorno.
- **Subagente:** itens 3 e 4 do "Antes de começar" e os passos 0 a 5. O briefing traz a issue e a tarefa e manda ler `.claude/sdd/sdd-5-implementar/SKILL.md` a partir do item 3, ignorando esta seção e a conversa; inclui a restrição de não commitar.
- Onde a skill manda parar e pedir ok ou orientação (arquivo fora da lista, spec ou plano errado, mesmo erro duas vezes, dependência não concluída, P-nn bloqueante), o subagente para e devolve o motivo. Quem pergunta ao usuário é a conversa principal, que reenvia a tarefa com a resposta.
- O subagente devolve o relatório do passo 6. A conversa principal confere `git status` e `git diff` da tarefa, o `Status` no `plano.md` e, se o Aceite for um teste, a execução dele, antes de dar a tarefa como pronta.
- Sem a ferramenta `Agent`, ou se o usuário preferir, tudo roda na própria conversa.

## Antes de começar

1. Descubra a issue e a tarefa nos argumentos. Sem a tarefa, mostre as pendentes cujas dependências estão concluídas e pergunte qual com `AskUserQuestion`, recomendando a próxima na ordem do plano e dizendo o motivo (o que ela desbloqueia).
2. **Portão da análise.** O `plano.md` tem a linha `Análise:` no cabeçalho quando a `sdd-4-analisar` foi feita e aprovada. Se não tem e a tarefa é a primeira, avise que o portão foi pulado e pergunte se segue com `AskUserQuestion`, com a recomendação e o motivo explícitos (o risco de retrabalho que o portão evitaria).
3. Leia só o necessário de `.claude/specs/<issue>/` (o `CLAUDE.md` já está no contexto, não o releia): o cabeçalho e o "Antes de começar" do `plano.md`; a tarefa inteira; dos requisitos que ela fecha (Fecha), os itens da `spec.md` com as decisões D-nn e os P-nn ligados a eles, achados por `git grep -n "<RF-nn>"` na spec ou por leitura de faixa; das tarefas de que ela depende, só o `Status`. Não leia a spec nem o plano inteiros. Se faltar contexto para decidir algo, leia a seção da spec que o item cita.
4. Confira o ambiente:
   - `git branch --show-current` bate com a branch da issue e o trabalho está no worktree dela. Se não, pare e avise.
   - As tarefas de que ela depende têm `Status: concluída`. Se não, pare e avise.
   - Nenhum P-nn aberto bloqueia a tarefa. Se bloquear, pare e diga qual.
## Passos

0. Se a tarefa está como `implementada, aceite pendente`, o código já existe: não reescreva. Confira-o contra a spec, rode o Aceite e ajuste só o que falhar, e siga a partir do passo 3.
1. **Ler o código** dos arquivos da tarefa e dos vizinhos que ela imita (padrão de serviço, de teste, de tela). Siga o estilo do que já existe.
2. **Implementar** só o que a tarefa descreve:
   - Não implemente outra tarefa, nem melhoria que o plano não pede, nem refatoração de passagem.
   - Não altere arquivo fora da lista da tarefa. Se for inevitável (ex.: um chamador precisa mudar), pare, explique e peça ok.
   - Siga o `CLAUDE.md` à risca: formatação, nomes, organização do código, acesso a dados, i18n, caminho quente e as convenções de teste do projeto (estrutura, nomes, mocks, asserts completos).
   - Comentário só quando o código não diz o porquê. No idioma do projeto, descrevendo o que o código faz e por quê, sem histórico, sem referência a issue ou MR (exceto a convenção do projeto, se houver), sem valor medido e sem forma contrastiva.
   - Se a spec ou o plano estiver errado ou incompleto, pare e proponha a mudança na spec. Não contorne no código.
3. **Verificar o Aceite da tarefa**, rodando o que ele pede (teste, comando, busca). Rode o formatador e o linter do projeto tocado. Rode os testes dos projetos afetados a partir da pasta correta.
4. **Não entrar em laço.** Se o mesmo erro aparecer duas vezes seguidas após correções, pare, mostre o erro e a hipótese, e peça orientação.
5. **Atualizar o plano:** troque o `Status` da tarefa para `concluída` só depois de o Aceite passar.
6. **Relatar:**
   - arquivos alterados e, para cada um, o requisito ou decisão que ele atende;
   - resultado do Aceite e dos testes (falhas, sem esconder);
   - o que ficou sem verificar (por exemplo, conferência visual do usuário);
   - a próxima tarefa liberada.

## O que não fazer

- Não commitar, não fazer push, não publicar nada no tracker sem o ok do usuário.
- Não marcar a tarefa como concluída com teste falhando ou sem rodar o Aceite.
- Não mexer em README, documentação ou arquivos de configuração que a tarefa não cita. Quando a tarefa lista uma página de documentação (e o índice do site de docs), atualize-a junto com o código.
