# Adaptador para Codex

Para: Orquestrador na adoção · Quando ler: ao configurar ou revisar `.codex/` no projeto destino (`ADOCAO.md › Etapa 4 · Configuração de modelos e esforços por provedor`).

Copie e adapte os arquivos desta pasta para `.codex/` na raiz do projeto destino quando o projeto usar Codex.

## Integração com a pipeline

- **Carregamento hierárquico de `AGENTS.md`:** o Codex lê `AGENTS.md` nativamente na hierarquia de pastas. Em monorepos, crie `AGENTS.md` locais nos apps e pacotes a partir de `nucleo/modelos/subescopo-AGENTS.md`.
- **Herança de sandbox e aprovação em subagentes:** na documentação oficial do Codex, subagentes definidos em `.codex/agents/*.toml` herdam sandbox e política de aprovação da sessão pai — chaves como `sandbox_mode`, `approval_policy`, `model_provider` e `mcp_servers` dentro do arquivo do subagente não sobrescrevem a sessão. Por isso os modelos desta pasta omitem `sandbox_mode`; o isolamento de escrita do `revisor` e do `qa` é garantido contratualmente (`ia/revisor.md`, `ia/qa.md`) e, quando acionados por delegação externa não interativa (`ia/delegacao-externa.md`), pelas opções de sandbox da própria chamada verificadas na documentação vigente.

## Checklist obrigatório na adoção

1. **Consulte a documentação oficial vigente do Codex** (e a ajuda da CLI instalada) para confirmar o formato de `.codex/config.toml`, os campos suportados em `.codex/agents/*.toml`, a política de sandbox/aprovação da sessão e os identificadores válidos de modelo e `model_reasoning_effort`.
2. **Preencha modelos e esforços acordados** nos 5 arquivos de `.codex/agents/`, substituindo `<modelo-...>` e `<esforco-...>` conforme alinhado com o humano e registrado em `ia/fatos.md › Provedores configurados`.
3. **Preserve `.codex/config.toml` enxuto e determinístico:** mantenha `max_concurrent_threads_per_session = 1` e `memories = false` (confirmando os nomes das chaves na versão vigente) para evitar concorrência descontrolada entre subagentes e manter decisões duradouras no repositório.
4. **Mantenha o `revisor` somente leitura:** preserve a restrição contratual em `ia/revisor.md` e em `developer_instructions`. Em delegação externa não interativa, aplique modo somente leitura na chamada conforme a documentação oficial vigente.
5. **Configure o `qa` caixa-preta com via operacional ativa:**
   - Sonde primeiro capacidades nativas já disponíveis no Codex (navegador, controle de interface ou servidor de ferramentas já configurado) antes de propor ferramentas extras.
   - Mantenha `.codex/agents/qa.toml` apontando para a fonte única `ia/qa.md`, sem fixar instruções exclusivas de ferramenta externa em `developer_instructions` que possam divergir de `ia/fatos.md › Ambiente de QA`.
   - Considere que o `qa` herda o sandbox da sessão pai; se a via operacional segura exigir acesso a servidor local ou armazenamento temporário de capturas fora do repositório, alinhe a permissão na sessão ou na delegação externa conforme a documentação oficial vigente.
   - Confirme na prática a leitura de `ia/qa.md` e uma operação viva mínima antes de concluir a adoção.
6. **Delegação externa e paridade:** quando acionado a partir de outro provedor, siga `ia/delegacao-externa.md`. Se o projeto também adotar `.claude/` ou `.agents/`, mantenha paridade dos 5 subagentes e da capacidade operacional do `qa` conforme `ADOCAO.md` e `ia/manutencao.md › 3. Organização, coesão e paridade entre adaptadores`.
