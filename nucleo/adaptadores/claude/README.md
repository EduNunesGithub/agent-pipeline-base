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
5. **QA caixa-preta com isolamento proporcional e via operacional ativa:** sonde primeiro capacidades nativas já disponíveis no Claude Code (navegador/plugin nativo, controle de interface/computador ou MCP já configurado) antes de propor MCPs ou ferramentas extras. Em `.claude/agents/qa.md`, adote **bloqueio cirúrgico**: mantenha sempre bloqueadas mutação do repositório (`Edit`, `Write`, `NotebookEdit`) e busca/navegação dedicada de código (`Glob`, `Grep`, `LSP`), e **nunca** configure `tools: []` nem deixe o `qa` sem via operacional ativa. Se a via ativa não precisar de leitura local de capturas nem de shell, bloqueie também `Read`, `Bash` e `PowerShell` (`técnico + contextual + contratual`); se precisar de shell para operar a superfície ou de `Read` estritamente para capturas próprias do QA, preserve apenas o necessário sob restrição contratual e registre o nível efetivo (`contextual + contratual`) em `ia/fatos.md`. Não fixe no texto do adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`, mantenha o espelho operacional no corpo (ou via `skills:` pré-carregada) sincronizado com `ia/qa.md` e confirme na prática a operação viva mínima do perfil `qa` antes de concluir a adoção.
6. **Monorepos:** crie `CLAUDE.md` contendo apenas `@AGENTS.md` na raiz e em cada subdiretório que possua `AGENTS.md` local (o Claude Code carrega `CLAUDE.md` de subdiretórios sob demanda ao tocar arquivos daquele escopo).
7. **Espelhamento e consistência entre ferramentas:** se o projeto também usar `.codex/` ou `.agents/`, mantenha exatamente os mesmos 5 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`), o mesmo contrato caixa-preta e capacidade operacional verificada em todos os adaptadores adotados (adaptadores diferentes podem usar meios nativos diferentes, registrados em `ia/fatos.md`).
