# Adaptador para Claude Code

Copie e adapte os arquivos desta pasta para `.claude/` na raiz do projeto destino quando o projeto usar Claude Code.

## Checklist obrigatório na adoção

1. **Verifique a documentação atual do Claude Code** para confirmar os campos de frontmatter suportados em `.claude/agents/*.md` e os nomes válidos de modelos e esforços da versão em uso.
2. **Preencha os modelos reais** nos 5 arquivos de `.claude/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`, `<modelo-qa>`) e ajustando `effort` conforme acordado com o humano na sondagem.
3. **Mantenha `.claude/settings.json` livre de fricção:**
   - preserve `"autoMemoryEnabled": false` para que decisões duradouras fiquem no repositório, nunca em memória opaca de sessão;
   - **nunca** adicione regras `Edit(...)` em `permissions.ask` — a proteção de caminhos sensíveis segue `ia/protecao.md`;
   - mantenha em `permissions.deny` apenas comandos destrutivos ou irreversíveis.
4. **Revisor somente leitura nativo:** mantenha `disallowedTools: [Edit, Write]` em `.claude/agents/revisor.md`.
5. **QA caixa-preta cego ao código:** em `.claude/agents/qa.md`, mantenha bloqueadas todas as ferramentas de leitura, busca e edição de código (`Read`, `Edit`, `Write`, `Glob`, `Grep`, `NotebookEdit`, `LSP`) e vincule exclusivamente o MCP/ferramentas de interação com a aplicação rodando (ex.: Playwright MCP, Maestro/Appium MCP). Em apps Web/Mobile via MCP, bloqueie também `Bash` e `PowerShell`. Como `Read` fica bloqueado, mantenha o espelho operacional no corpo de `.claude/agents/qa.md` (ou via `skills:` pré-carregada) sincronizado com `ia/qa.md`.
6. **Monorepos:** crie `CLAUDE.md` contendo apenas `@AGENTS.md` na raiz e em cada subdiretório que possua `AGENTS.md` local (o Claude Code carrega `CLAUDE.md` de subdiretórios sob demanda ao tocar arquivos daquele escopo).
7. **Espelhamento entre ferramentas:** se o projeto também usar `.codex/` ou `.agents/`, mantenha exatamente os mesmos 5 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`) em todos os adaptadores adotados.
