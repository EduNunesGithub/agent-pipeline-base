# Adaptador para Claude Code

Copie e adapte os arquivos desta pasta para `.claude/` na raiz do projeto destino quando o projeto usar Claude Code.

## Checklist obrigatório na adoção

1. **Verifique a documentação atual do Claude Code** para confirmar os campos de frontmatter suportados em `.claude/agents/*.md` e os nomes válidos de modelos e esforços da versão em uso.
2. **Preencha os modelos reais** nos 4 arquivos de `.claude/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`) e ajustando `effort` conforme acordado com o humano na sondagem.
3. **Mantenha `.claude/settings.json` livre de fricção:**
   - preserve `"autoMemoryEnabled": false` para que decisões duradouras fiquem no repositório, nunca em memória opaca de sessão;
   - **nunca** adicione regras `Edit(...)` em `permissions.ask` — a proteção de caminhos sensíveis segue `ia/protecao.md`;
   - mantenha em `permissions.deny` apenas comandos destrutivos ou irreversíveis.
4. **Revisor somente leitura nativo:** mantenha `disallowedTools: [Edit, Write]` em `.claude/agents/revisor.md`.
5. **Monorepos:** crie `CLAUDE.md` contendo apenas `@AGENTS.md` na raiz e em cada subdiretório que possua `AGENTS.md` local (o Claude Code carrega `CLAUDE.md` de subdiretórios sob demanda ao tocar arquivos daquele escopo).
6. **Espelhamento entre ferramentas:** se o projeto também usar `.codex/` ou `.agents/`, mantenha exatamente os mesmos 4 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`) em todos os adaptadores adotados.
