# Modo retroativo do plano: a branch já tem código

Se `git log origin/master..HEAD` mostra commits que já implementam tarefas:

- Em "Antes de começar", registre o commit da branch e diga que cada tarefa vira conferência: rodar o Aceite e ajustar só o que falhar.
- Use `Status: implementada, aceite pendente` para a tarefa cujo código já está na branch e cujo Aceite ninguém rodou. `concluída` só depois de o Aceite passar.
- Os arquivos novos citados como "(novo)" são os que não existem em `origin/master`, mesmo que já existam na branch.
