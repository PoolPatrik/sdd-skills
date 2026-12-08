# Modelo de `spec.md`

Cabeçalho, seguido das seções na ordem abaixo. Remova a seção que não se aplica.

```markdown
# Spec: <nome da entrega>

- **Issue:** <projeto>#<número> (milestone <SPB-nnn>), <pontos se houver>
- **Branch:** `<nome-da-branch>`, em um worktree próprio da issue, se o time usa worktrees
- **Código lido:** `origin/master` de <dd/mm/aaaa>
- **Fontes:** <issue, imagens, comentários com autor e data, decisões do responsável pelo produto, `CLAUDE.md`>

## Objetivo

<Um parágrafo: o que muda para o usuário e por quê.>

## Termos

- **<Termo>:** <significado, e o nome no código quando ajuda a ancorar>.

## Estado atual

<Como o sistema funciona hoje, com arquivo e método reais, só o que fundamenta os requisitos e as decisões.>

## Escopo

Entra:

- <item>

Fica fora:

- <item, com o motivo>

## Requisitos funcionais

### RF-01: <título>

- **Origem:** <issue, comentário de <autor> em <data>, decisão do responsável pelo produto, suporte>.

<Comportamento esperado.>

Critérios:

- <critério verificável>

## Casos de borda

- <situação>: <comportamento esperado>.

## Requisitos não funcionais

- **RNF-01, <tema>.** <Requisito e como conferir.>

Temas, quando se aplicam: caminho quente, cache e defasagem, bancos de dados suportados, migration, privacidade de dados, i18n, cliente desatualizado, testes, rollout (ordem de deploy, dado já gravado, fallback) e observabilidade (log e métrica em produção).

## Regras do CLAUDE.md aplicáveis

| Regra | Como a entrega a cumpre |
|---|---|
| <regra> | <como> |

## Decisões

- **D-01:** <o que foi decidido, por quem, quando e por quê.>
    - **Alternativas descartadas:** <alternativa>, porque <motivo>. (Só quando a decisão não é óbvia.)

## Pontos em aberto

- **P-01, <tema>.** <O que falta decidir.> Recomendação: <...>. Depende de <quem>.
```

## Convenções

- Um ponto em aberto fechado vira decisão (D-nn) e sai de "Pontos em aberto". Se for útil registrar que foi fechado, deixe uma linha curta ("Fechado: ... (D-nn)").
- Evidência de decisão (consulta em outro repositório, número medido por código) entra como sub-item da decisão, com a fonte e a data.
- Comentário, data, valor medido e referência a ticket só entram na spec como fonte ou evidência da decisão, nunca como texto que será copiado para o código.
- Subitens em lista aninhada usam 4 espaços.
