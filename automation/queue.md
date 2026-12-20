# Fila de temas — automação do blog (r3d/ops)

O **Agente 1 (escritor)** lê este arquivo a cada execução.
- Se houver item **pendente** (`- [ ]`), ele usa o **primeiro da lista**, escreve o post (pesquisando a ferramenta/assunto na web para precisão), marca o item como concluído (`- [x]`) **no mesmo PR** e move para "Concluídos".
- Se a fila estiver **vazia**, ele escolhe um tema automaticamente (categoria menos coberta, sem repetir).

Formato de cada item: `- [ ] <assunto> | categoria: <cat> | <dia alvo> | <notas/fontes>`

## Pendentes

- [ ] Artex | categoria: tools | terça | Framework open-source multiagente de pentest com IA escrito em Go (dev Autumn-27, no GitHub). Repo original removido no fim de out/2026 por abuso; forks permanecem. Abordagem EDUCACIONAL/DEFENSIVA: o que é, arquitetura de agentes + tools via MCP, como rodar em laboratório autorizado isolado, riscos de uso indevido por threat actors, e principalmente DETECÇÃO e mitigação do lado blue team.
- [ ] Strix | categoria: tools | quinta | usestrix/strix — agentes de IA open-source para pentest rodando em sandbox Docker, com toolkit completo (Caido, browser automatizado, shell, runtime Python); também versão cloud (app.strix.ai). EDUCACIONAL/DEFENSIVO: o que é, como instalar/rodar em lab próprio, casos de uso (appsec, bug bounty, CI/CD em PRs), PoCs validadas, e detecção/mitigação.

## Concluídos
