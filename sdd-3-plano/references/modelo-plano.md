# Modelo de `plano.md`

```markdown
# Plano: <nome da entrega>

Implementa `spec.md`. <Uma frase com a ordem das tarefas e o critério que as fecha.>

## Antes de começar

- Criar o worktree ou a branch da issue a partir de `origin/master`.
- <P-nn que bloqueia tarefas, com a lista das tarefas bloqueadas.>
- Nada é commitado nem publicado no tracker sem o ok do dev.

## Tarefas

### T1. <título>

- **Fecha:** <RF-nn, RNF-nn, D-nn>.
- **Segue:** <arquivo e método existentes que a tarefa repete, ou "sem precedente (D-nn)">.
- **Depende de:** <T-n, ou "nada">.
- **Arquivos:** <caminhos, marcando os novos>.
- **O que fazer:**
    - <passo concreto, com nome de classe, método ou campo>;
    - <testes, com os nomes no padrão de nome de teste do projeto>.
- **Aceite:** <teste, comando ou busca que prova o requisito>.
- **Status:** pendente

### T2. ...

### Tn. Verificação

- <comandos de teste por projeto afetado>
- <formatador e linter do projeto, sem diferenças>
- <buscas no diff por padrões proibidos>
- <páginas de documentação que a entrega desatualiza, conferidas>
- <rollout e observabilidade da spec: ordem de deploy, log ou métrica esperados>
- <conferência visual, que é do usuário>

## Fora deste plano

- <item e o motivo>
```

## Convenções

- Subitens em lista aninhada usam 4 espaços (alguns renderizadores de markdown exigem; ajuste ao do seu projeto).
- `Status` é `pendente`, `implementada, aceite pendente` (o código já está na branch e o Aceite não foi rodado) ou `concluída` (o Aceite passou). A `sdd-5-implementar` o atualiza.
- A linha `**Análise:** <data>, <n> CRÍTICO, <n> ALTO, <n> MÉDIO, <n> BAIXO.` fica logo abaixo da frase inicial. Quem a grava é a conversa principal ao fim da `sdd-4-analisar`, com o ok do usuário; o plano nasce sem ela.
- O plano usa nomes que existem no código. Nome novo vai marcado como novo.
