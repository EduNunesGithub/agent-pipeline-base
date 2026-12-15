# Adaptador para Claude Code

Para: Orquestrador na adoção · Quando ler: ao configurar ou revisar `.claude/` no projeto destino (`ADOCAO.md › Etapa 4 · Configuração de modelos e esforços por provedor`).

Copie e adapte os arquivos desta pasta para `.claude/` na raiz do projeto destino quando o projeto usar Claude Code.

## Checklist obrigatório na adoção

1. **Consulte a documentação oficial vigente do Claude Code** (e a ajuda da CLI instalada) para confirmar os campos de frontmatter suportados em `.claude/agents/*.md`, os nomes válidos de modelos e níveis de esforço, o nome exato da chave de configuração para desativar memória automática, a sintaxe de regras em `permissions.deny` e os nomes exatos das ferramentas de escrita.
2. **Preencha modelos e esforços acordados** nos 5 arquivos de `.claude/agents/`, substituindo `<modelo-...>` e `<esforco-...>` conforme alinhado com o humano e registrado em `ia/fatos.md › Provedores configurados`.
3. **Mantenha `.claude/settings.json` livre de fricção:**
   - desative a memória automática (confirmando na documentação oficial vigente o nome exato da chave `autoMemoryEnabled`) para que decisões duradouras fiquem no repositório, nunca em memória opaca de sessão;
   - nunca adicione prompts interativos para edição de arquivos na configuração de permissões — a proteção de caminhos sensíveis segue `ia/protecao.md`;
   - substitua o placeholder de `permissions.deny` pelas regras da sintaxe vigente bloqueando apenas comandos Git destrutivos (como push forçado, reset destrutivo e limpeza forçada do working tree) nos shells utilizados no ambiente.
4. **Mantenha o `revisor` somente leitura:** em `.claude/agents/revisor.md`, substitua o placeholder de `disallowedTools` pelos nomes exatos das ferramentas de escrita confirmados na documentação oficial vigente, omitindo `tools` para herdar o conjunto restante da sessão. Os 3 implementadores também omitem `tools` para herdar o conjunto completo da sessão.
5. **Configure o `qa` caixa-preta com via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Claude Code (navegador, controle de interface ou servidor de ferramentas já configurado) antes de propor ferramentas extras.
   - Em `.claude/agents/qa.md`, omita `tools` e mantenha em `disallowedTools` apenas as ferramentas de escrita confirmadas na documentação oficial vigente contra mutação acidental do repositório — garantindo leitura da fonte única `ia/qa.md` (e capturas próprias) e operação da aplicação real. O Véu Caixa-Preta é garantido contratualmente por `ia/qa.md`.
   - Nunca fixe no corpo do adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md › Ambiente de QA`.
   - Confirme na prática a leitura de `ia/qa.md` e uma operação viva mínima antes de concluir a adoção.
6. **Monorepos:** crie `CLAUDE.md` contendo apenas `@AGENTS.md` na raiz e em cada subdiretório que possua `AGENTS.md` local.
7. **Delegação externa e paridade:** quando acionado a partir de outro provedor, siga `ia/delegacao-externa.md`. Se o projeto também adotar `.codex/` ou `.agents/`, mantenha paridade dos 5 subagentes e da capacidade operacional do `qa` conforme `ADOCAO.md` e `ia/manutencao.md › 3. Organização, coesão e paridade entre adaptadores`.
