# Modo retroativo da spec: a branch já tem código

Se a branch da issue já tem commits que implementam a entrega (`git log origin/master..HEAD`), a spec continua descrevendo o que a entrega deve fazer, e não o que a branch faz:

- O "Estado atual" vem só de `origin/master`. O código da branch serve para descobrir casos que a issue não cita e para conferir se os critérios são atingíveis.
- Caso que só existe na branch não vira requisito sozinho: pergunte ao usuário com `AskUserQuestion`, recomendação primeiro e motivo da recomendação explícito na descrição, se entra no escopo (decisão D-nn, com a alternativa de limitá-lo à issue) e registre na Origem que veio da implementação.
- Critério numérico tirado de testes da branch só entra por decisão do usuário, e a decisão cita o arquivo de teste.
- Registre no cabeçalho "Código lido" os dois pontos: `origin/master` e o commit da branch.
