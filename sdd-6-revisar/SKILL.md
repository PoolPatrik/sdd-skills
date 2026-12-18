---
name: sdd-6-revisar
description: Etapa 6 do SDD. Compara o código de uma branch com a spec.md e grava revisao.md (situação por requisito, achados com evidência) em .claude/specs/<issue>/. Argumentos, o número da issue e, opcionalmente, a branch.
user-invocable: true
---

# sdd-6-revisar: o código cumpre a spec?

Verifica a entrega contra a spec e as regras do projeto, e grava `.claude/specs/<issue>/revisao.md`. A revisão de MR no tracker (comentários, discussões) é outra coisa. Esta aqui responde à pergunta "cada requisito foi atendido, e com que evidência".

## Execução em subagente

Roda sozinha (`/sdd-6-revisar <issue> [branch]`) na conversa em que for chamada. Quando a conversa principal orquestra o ciclo (ver `sdd`), ela delega a revisão (do "Antes de começar" ao passo 5) a um subagente (`Agent`, `general-purpose`):

- O briefing traz a issue e a branch e manda ler `.claude/sdd/sdd-6-revisar/SKILL.md`, executar até o passo 5 e devolver o resumo do passo 6, ignorando esta seção. Inclui a restrição de não corrigir código nem publicar nada e não inclui a conversa de implementação.
- O subagente grava o `revisao.md`. A conversa principal confere por amostragem alguns achados no código (arquivo e linha) e faz o passo 6.
- Sem a ferramenta `Agent`, a revisão roda na própria conversa, lendo o código sem partir do que o implementador achou que fez.

## Antes de começar

1. Descubra a issue e a branch (padrão: a atual, ou `origin/<branch>`). Se a branch não existir, avise e encerre.
2. Leia `spec.md` (o `CLAUDE.md` já está no contexto, não o releia). Não leia `plano.md`: ele é a opinião de quem planejou, e a revisão compara o código com a spec.
3. Leia o diff da branch contra `origin/master` (`git diff origin/master...<branch>`) e, quando preciso, os arquivos inteiros com `git show <branch>:<arquivo>`. Não faça checkout nem build, a não ser que o usuário peça.
4. Se o projeto tem um arquivo de regras de revisão (por exemplo `.claude/review-rules.md`), leia por seção, não inteiro: os cabeçalhos (`grep -n '^## '`) e só as seções que o diff toca, por faixa de linhas. Na dúvida sobre uma seção, leia.
## Passos

1. **Comparar código e spec sem o histórico.** Compare o código com a spec usando só a spec, as regras e o diff. Produza uma linha por requisito (atende, atende com cobertura parcial, não atende), com arquivo e linha de evidência, mais os defeitos encontrados. O objetivo é uma leitura que não parta do que o implementador achou que fez.
2. **Conferir cada achado no código.** Descarte o que não se confirma. Não repasse achado sem arquivo e linha.
3. **Aplicar as regras** de revisão do projeto ao diff, sem repetir o que o passo anterior já reportou. Regras marcadas como processo não são achado de código.
   - **Precedente.** Para cada padrão novo do diff (rota, campo, forma de gravar, componente, texto), procure com `git grep` em `origin/master` se o sistema já faz algo equivalente. Sem equivalente e sem D-nn na spec que o aprove, é defeito: diga o padrão existente mais próximo que deveria ter sido seguido. Código legado não conta como precedente.
4. **Comentários.** Ao apontar comentário fora do padrão do `CLAUDE.md` global (histórico, referência a issue, valor medido, forma contrastiva, ponteiro para documento), liste todas as ocorrências do diff, não só exemplos, e confira com grep antes de dar como resolvido.
5. **Escrever `revisao.md`** neste formato:

   ```markdown
   # Revisão: <projeto>#<issue> contra a spec

   - **Código:** `<branch>` @ `<hash curto>`, lido sem checkout, sem build e sem rodar testes.
   - **Referência:** `spec.md` desta pasta, `CLAUDE.md` e, se existirem, as regras de revisão do projeto.
   - **Método:** <como a revisão foi feita e como os achados foram conferidos>.

   ## Situação

   <Um parágrafo: o que cumpre, o que falta, o que está incompleto.>

   | Requisito | Status | Evidência |
   |---|---|---|

   ## Fatos que fecham os pontos em aberto

   <P-nn que o código ou a investigação respondeu, com a fonte.>

   ## Achados

   ### Defeitos

   1. **<título>.**
      <Arquivo e linha. O que está errado e a consequência.>
      Correção: <o que mudar>.

   ### Polimento

   N. **<título>.** <...>
   ```

   Linhas sem arquivo indicado se referem ao arquivo principal, dito logo abaixo do título da seção.
6. **Relatar** ao usuário o resumo (quantos requisitos atendem, quantos não, achados por categoria) e o caminho do arquivo. Não corrija o código nem publique nada: os achados vão para o usuário decidir.

## Princípios

- Evidência primeiro: sem arquivo e linha, não é achado.
- Requisito sem teste que falhe quando ele é violado conta como cobertura parcial.
- Separe defeito (comportamento errado ou requisito não atendido) de polimento (estilo, duplicação, comentário).
- Achado de baixo valor atrapalha: prefira poucos e confirmados.
