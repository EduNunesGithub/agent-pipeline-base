# Adaptador para OpenAI Codex

Copie e adapte os arquivos desta pasta para `.codex/` na raiz do projeto destino quando o projeto usar Codex CLI.

## Checklist obrigatório na adoção

1. **Verifique a documentação atual do Codex CLI** para confirmar o formato de `.codex/config.toml`, os campos de `.codex/agents/*.toml`, a política de sandbox/aprovação e os nomes válidos de modelos e `model_reasoning_effort`.
2. **Preencha os modelos reais** nos 5 arquivos de `.codex/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`, `<modelo-qa>`) conforme acordado com o humano na sondagem.
3. **Mantenha `memories = false`** em `.codex/config.toml` para que decisões duradouras morem no repositório, nunca em memória implícita da ferramenta.
4. **Confie no carregamento hierárquico de `AGENTS.md`:** em monorepos, crie `AGENTS.md` locais nos apps e pacotes (a partir de `nucleo/modelos/subescopo-AGENTS.md`) para manter o contexto focado em cada escopo.
5. **Revisor somente leitura:** configure o perfil ou sandbox do `revisor` como somente leitura sempre que a versão do Codex suportar essa chave por agente (além da restrição contratual em `ia/revisor.md`).
6. **Espelhamento entre ferramentas:** se o projeto também usar `.claude/` ou `.agents/`, mantenha exatamente os mesmos 5 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`) em todos os adaptadores adotados.

## QA em execução

Confirme na sessão do subagente que a sandbox permite iniciar o produto, acessar o alvo de teste e usar o cliente ou MCP necessário. Preserve as aprovações do projeto.
