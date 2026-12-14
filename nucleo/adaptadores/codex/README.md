# Adaptador para OpenAI Codex

Copie e adapte os arquivos desta pasta para `.codex/` na raiz do projeto destino quando o projeto usar Codex CLI.

## Checklist obrigatório na adoção

1. **Verifique a documentação atual do Codex CLI** para confirmar o formato de `.codex/config.toml`, os campos de `.codex/agents/*.toml`, a política de sandbox/aprovação e os nomes válidos de modelos e `model_reasoning_effort`.
2. **Preencha os modelos reais** nos 5 arquivos de `.codex/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`, `<modelo-qa>`) conforme acordado com o humano na sondagem.
3. **Mantenha `memories = false`** em `.codex/config.toml` para que decisões duradouras morem no repositório, nunca em memória implícita da ferramenta.
4. **Confie no carregamento hierárquico de `AGENTS.md`:** em monorepos, crie `AGENTS.md` locais nos apps e pacotes (a partir de `nucleo/modelos/subescopo-AGENTS.md`) para manter o contexto focado em cada escopo.
5. **Revisor somente leitura:** mantenha `sandbox_mode = "read-only"` em `.codex/agents/revisor.toml` sempre que a versão do Codex suportar essa chave por agente (além da restrição contratual em `ia/revisor.md`).
6. **QA caixa-preta com leitura de `ia/qa.md` e via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Codex (navegador/plugin/app nativo, controle de interface ou MCP já configurado) antes de propor ferramentas extras.
   - Mantenha `.codex/agents/qa.toml` com acesso livre para ler a fonte única `ia/qa.md` e operar a aplicação real pelos meios necessários (`sandbox_mode = "read-only"` por padrão; ajuste se a via operacional exigir escrita temporária fora do repositório ou acesso de rede local). O Véu Caixa-Preta é garantido contratualmente por `ia/qa.md`.
   - Não fixe em `developer_instructions` instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`, e confirme na prática a leitura de `ia/qa.md` e a operação viva mínima do `qa` antes de concluir a adoção.
7. **Paridade entre ferramentas:** se o projeto também usar `.claude/` ou `.agents/`, preserve os mesmos 5 agentes e capacidade operacional verificada para o `qa`, conforme `ADOCAO.md` e `ia/manutencao.md`.
