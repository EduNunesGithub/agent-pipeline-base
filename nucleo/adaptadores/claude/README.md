# Adaptador para Claude Code

Copie e adapte os arquivos desta pasta para `.claude/` na raiz do projeto destino quando o projeto usar Claude Code.

## Checklist obrigatório na adoção

1. **Verifique a documentação atual do Claude Code** para confirmar os campos de frontmatter suportados em `.claude/agents/*.md` e os nomes válidos de modelos e esforços da versão em uso.
2. **Preencha os modelos reais** nos 5 arquivos de `.claude/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`, `<modelo-qa>`) e ajustando `effort` conforme acordado com o humano na sondagem.
3. **Mantenha `.claude/settings.json` livre de fricção:**
   - preserve `"autoMemoryEnabled": false` para que decisões duradouras fiquem no repositório, nunca em memória opaca de sessão;
   - **nunca** adicione regras `Edit(...)` em `permissions.ask` — a proteção de caminhos sensíveis segue `ia/protecao.md`;
   - mantenha em `permissions.deny` apenas comandos destrutivos ou irreversíveis.
4. **Revisor somente leitura:** mantenha `disallowedTools: [Edit, Write, NotebookEdit]` em `.claude/agents/revisor.md`, sem allowlist rígida em `tools` (para herdar ferramentas nativas como `PowerShell` no Windows e `LSP`). Os 3 executores também omitem `tools` para herdar o conjunto completo da sessão.
5. **QA caixa-preta com leitura de `ia/qa.md` e via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Claude Code (navegador/plugin nativo, controle de interface/computador ou MCP já configurado) antes de propor ferramentas extras.
   - Mantenha `.claude/agents/qa.md` sem allowlist rígida em `tools` e apenas com `disallowedTools: [Edit, Write, NotebookEdit]` contra mutação acidental do repositório — garantindo acesso livre a `Read` (para ler a fonte única `ia/qa.md` e capturas próprias) e a qualquer ferramenta necessária para operar a aplicação real. O Véu Caixa-Preta é garantido contratualmente por `ia/qa.md`.
   - Não fixe no corpo do adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`, e confirme na prática a leitura de `ia/qa.md` e a operação viva mínima do `qa` antes de concluir a adoção.
6. **Monorepos:** crie `CLAUDE.md` contendo apenas `@AGENTS.md` na raiz e em cada subdiretório que possua `AGENTS.md` local (o Claude Code carrega `CLAUDE.md` de subdiretórios sob demanda ao tocar arquivos daquele escopo).
7. **Paridade entre ferramentas:** se o projeto também usar `.codex/` ou `.agents/`, preserve os mesmos 5 agentes e capacidade operacional verificada para o `qa`, conforme `ADOCAO.md` e `ia/manutencao.md`.
