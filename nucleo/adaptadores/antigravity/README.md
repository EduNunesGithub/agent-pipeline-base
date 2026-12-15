# Adaptador para Antigravity

Para: Orquestrador na adoção · Quando ler: ao configurar ou revisar `.agents/` no projeto destino (`ADOCAO.md › Etapa 4 · Configuração de modelos e esforços por provedor`).

Copie e adapte os arquivos de `agents/` desta pasta para `.agents/agents/` na raiz do projeto destino quando o projeto usar Antigravity.

## Integração com a pipeline

- **Carregamento nativo de `AGENTS.md`:** o Antigravity lê `AGENTS.md` diretamente na raiz e na hierarquia acima do diretório atual, sem necessidade de arquivo wrapper. Nunca crie `GEMINI.md` duplicando instruções de `AGENTS.md`. Ressalva: arquivos de regras ou instruções em subpastas abaixo do workspace aberto podem não ser carregados automaticamente — em monorepos, o implementador continua lendo explicitamente o `AGENTS.md` do subescopo afetado (`ia/implementador.md › 1. Preparação e descoberta`).
- **Diretório de customizações:** o diretório padrão do projeto é `.agents/` (pastas legadas como `.agent/` também constam em `ia/fatos.md › Caminhos protegidos`).
- **Fonte única das regras:** mantenha as regras do projeto em `ia/regras/` e o escopo local em `AGENTS.md` de cada app ou pacote (em monorepos). Evite duplicar conteúdo em `.agents/rules/`; use `.agents/rules/` apenas se precisar de gatilho por padrão de arquivo não coberto pelo `AGENTS.md` do diretório.
- **Frontmatter versus permissões:** o frontmatter de `.agents/agents/*.md` define identidade, modelo, `mainAgent`, `subagent`, `commandExecutionPolicy` e `tools`. Regras de bloqueio de comandos destrutivos pertencem à configuração de permissões do projeto, nunca ao frontmatter de cada subagente.
- **Esforço quando não houver campo dedicado:** se o frontmatter de `.agents/agents/*.md` na documentação oficial vigente não oferecer campo separado de esforço, registre o esforço acordado em `ia/fatos.md › Provedores configurados` (ou no identificador de modelo quando o provedor embutir o esforço nele). Nunca invente chaves não documentadas.

## Checklist obrigatório na adoção

1. **Consulte a documentação oficial vigente do Antigravity** (e a ajuda da CLI instalada) para confirmar campos de frontmatter suportados em `.agents/agents/*.md`, valores válidos de `commandExecutionPolicy`, nomes exatos das ferramentas em `tools`, sintaxe de regras de permissão e identificadores válidos de modelo e esforço.
2. **Preencha os modelos acordados** nos 5 arquivos de `.agents/agents/`, substituindo `<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>` e `<modelo-qa>` exatamente conforme alinhado com o humano e registrado em `ia/fatos.md › Provedores configurados`.
3. **Mantenha o `revisor` somente leitura com capacidade de diff Git:** preserve `commandExecutionPolicy: sandbox` em `.agents/agents/revisor.md` e substitua o placeholder de `tools` pelos nomes exatos (confirmados na documentação oficial vigente) das ferramentas de leitura/busca, retorno e execução de comandos em sandbox necessárias para rodar comandos Git somente leitura (`git diff` entre snapshots e `git status`), omitindo ferramentas de escrita/edição de arquivos onde o provedor as separar. Mantenha a proibição contratual de mutação (`ia/revisor.md`) e confirme na prática durante a adoção que o `revisor` consegue inspecionar diffs Git sem travar (nomes inválidos ou desatualizados em `tools` podem travar o subagente).
4. **Configure o `qa` caixa-preta com via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Antigravity (navegador, controle de interface ou servidor de ferramentas já configurado) antes de propor ferramentas extras.
   - Mantenha `.agents/agents/qa.md` com `commandExecutionPolicy: sandbox` e sem allowlist restritiva em `tools`, permitindo ler a fonte única `ia/qa.md` (e capturas próprias) e operar a aplicação real. O Véu Caixa-Preta é garantido contratualmente por `ia/qa.md`.
   - Nunca fixe no corpo do adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md › Ambiente de QA`.
   - Confirme na prática a leitura de `ia/qa.md` e uma operação viva mínima antes de concluir a adoção.
5. **Configure bloqueios destrutivos nas permissões do projeto:** bloqueie apenas comandos Git destrutivos (como push forçado, reset destrutivo e limpeza forçada do working tree) na sintaxe vigente de negação do Antigravity, sem adicionar prompts interativos para edição de arquivos de configuração (`ia/protecao.md`). Mantenha `.agents/**`, `.agent/**` e `GEMINI.md` em `ia/fatos.md › Caminhos protegidos`.
6. **Delegação externa e paridade:** quando acionado a partir de outro provedor, siga `ia/delegacao-externa.md`. Se o projeto também adotar `.claude/` ou `.codex/`, mantenha paridade dos 5 subagentes e da capacidade operacional do `qa` conforme `ADOCAO.md` e `ia/manutencao.md › 3. Organização, coesão e paridade entre adaptadores`.
