# Adaptador para Google Antigravity (`agy`)

Copie e adapte os arquivos de `agents/` desta pasta para `.agents/agents/` na raiz do projeto destino quando o projeto usar Antigravity (CLI `agy`, IDE ou app).

## Como o Antigravity integra com a pipeline

- **Carregamento nativo de `AGENTS.md`:** o Antigravity lê `AGENTS.md` diretamente (sem precisar de arquivo wrapper como `CLAUDE.md`), percorrendo hierarquicamente do diretório atual até a raiz com deduplicação automática. Não crie um `GEMINI.md` duplicando instruções de `AGENTS.md`.
- **Customizações de workspace:** o diretório padrão do projeto é `.agents/` (pastas legadas como `.agent/` também são reconhecidas e constam nos caminhos protegidos).
- **Regras canônicas em um único lugar:** mantenha as regras do projeto em `ia/regras/` e o escopo local em `AGENTS.md` de cada app ou pacote (em monorepos). Evite duplicar o mesmo conteúdo dentro de `.agents/rules/`; use `.agents/rules/` apenas se o projeto precisar de gatilhos específicos por glob ou decisão de modelo que não estejam cobertos pelo `AGENTS.md` do diretório.
- **Separação entre frontmatter de agente e permissões:**
  - **Frontmatter de `.agents/agents/*.md`:** define identidade, modelo, `mainAgent`, `subagent`, `commandExecutionPolicy` (`sandbox`) e a lista `tools` permitida para o agente.
  - **Regras de permissão (`permissions.deny` com `command(...)`):** pertencem à configuração de permissões do Antigravity (gerenciada via `/permissions` no escopo do projeto ou em `settings.json`), nunca ao frontmatter de cada arquivo `.md` de agente.

## Permissões recomendadas (`/permissions` ou `settings.json`)

Configure apenas bloqueios destrutivos em `permissions.deny`, sem adicionar prompts interativos (`ask`) para edição de arquivos de configuração do projeto:

```json
{
  "permissions": {
    "deny": [
      "command(git push --force *)",
      "command(git push -f *)",
      "command(git reset --hard *)",
      "command(git clean -fd *)",
      "command(git clean -fdx *)"
    ]
  }
}
```

## Checklist obrigatório na adoção

1. **Verifique a documentação oficial atual do Antigravity** para confirmar os campos de frontmatter suportados em `.agents/agents/*.md`, os valores aceitos por `commandExecutionPolicy`, os nomes exatos das ferramentas em `tools` e os modelos/tiers válidos (como `flash_lite`, `flash`, `pro` ou `inherit`).
2. **Preencha os modelos reais** nos 5 arquivos de `.agents/agents/` substituindo os placeholders (`<modelo-rapido>`, `<modelo-padrao>`, `<modelo-avancado>`, `<modelo-revisor>`, `<modelo-qa>`) conforme acordado na sondagem.
3. **Mantenha o `revisor` estritamente somente leitura:** preserve `commandExecutionPolicy: sandbox` e a allowlist `tools` sem ferramentas de escrita em `.agents/agents/revisor.md`, mantendo `send_message` para comunicação com o orquestrador.
4. **QA caixa-preta com leitura de `ia/qa.md` e via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Antigravity (navegador/plugin, controle de interface ou MCP já configurado) antes de propor ferramentas extras.
   - Mantenha `.agents/agents/qa.md` com `commandExecutionPolicy: sandbox` e sem allowlist restritiva em `tools` — garantindo acesso livre a `read_file` (para ler a fonte única `ia/qa.md` e capturas próprias) e a qualquer ferramenta necessária para operar a aplicação real. O Véu Caixa-Preta é garantido contratualmente por `ia/qa.md`.
   - Não fixe no corpo do adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`, e confirme na prática a leitura de `ia/qa.md` e a operação viva mínima do `qa` antes de concluir a adoção.
5. **Configure permissões destrutivas fora do frontmatter:** aplique as regras `permissions.deny` acima via `/permissions` (escopo do projeto) ou `settings.json`, mantendo `.agents/**`, `.agent/**` e `GEMINI.md` listados em `ia/fatos.md › Caminhos protegidos`.
6. **Paridade entre ferramentas:** se o projeto também usar `.claude/` ou `.codex/`, preserve os mesmos 5 agentes e capacidade operacional verificada para o `qa`, conforme `ADOCAO.md` e `ia/manutencao.md`.
