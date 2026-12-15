# Proteção de Caminhos Sensíveis

Para: Orquestrador, Implementador e Revisor · Quando ler: na adoção ou sempre que uma tarefa tocar caminhos protegidos ou permissões.

Este protocolo substitui prompts interativos repetitivos para edição de arquivos de configuração por proteção sem fricção na execução e rigor absoluto na verificação.

> Por quê: travar cada edição em arquivo de configuração com perguntas interativas interrompe fluxos longos, gera fadiga de aprovação e reduz a segurança real.

---

## 1. Categorias de proteção

- **Ação destrutiva ou irreversível** (ex.: `git push --force`, `git reset --hard`, `git clean -fd`, apagar banco de produção): bloqueio duro na política de permissões ou sandbox do provedor de IA adotado.
- **Arquivos da pipeline** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.codex/`, `.agents/`, `.agent/`, `ia/`): contrato estrito — subagentes nunca editam; o orquestrador só altera nos gatilhos de `ia/manutencao.md`.
- **Caminhos protegidos do projeto** (manifestos/locks, `.gitattributes`, configs de checagem e framework, CI/CD, infra/containers, schemas e migrações de banco, segurança/autenticação): lista declarativa em `ia/fatos.md › Caminhos protegidos` + autorização explícita na delegação + Diff Gate + Revisão independente + destaque obrigatório na entrega.

---

## 2. Ciclo de proteção

1. **Inventário declarativo (`ia/fatos.md`):** mantenha a lista enxuta de caminhos protegidos reais do projeto em `ia/fatos.md › Caminhos protegidos`.
2. **Autorização antes de delegar:** quando a tarefa realmente exigir alterar um protegido, liste-o em `Protegidos autorizados` na delegação com o motivo objetivo. Se envolver decisão cara de desfazer (`AGENTS.md › Leis invioláveis`, item 3), obtenha aprovação prévia do humano em múltipla escolha.
3. **Respeito durante a execução:** o implementador só altera um protegido se constar em `Protegidos autorizados`. Se descobrir necessidade de alterar outro protegido, devolve bloqueio em vez de editar em silêncio. Se ferramenta ou gerador alterar protegido como efeito colateral, relata imediatamente no retorno para o orquestrador desfazer ou apresentar ao humano.
4. **Diff Gate obrigatório (Orquestrador):** ao conferir `git status` e `git diff`, cruze todo arquivo criado, alterado ou removido com `ia/fatos.md › Caminhos protegidos`.
   - Alteração não autorizada: bloqueia o aceite; desfaça ou exija correção antes de avançar.
   - Alteração autorizada: confirme que nenhuma checagem ou garantia foi afrouxada.
5. **Revisão independente:** toda tarefa que altera caminho protegido aciona obrigatoriamente o `revisor` (`ia/fluxo.md › 7. Validar, revisar e acionar QA`).
6. **Destaque obrigatório na entrega:** toda alteração autorizada em caminho protegido aparece destacada na entrega final (caminho e motivo) e só vai para o histórico quando o humano autorizar o commit.

---

## 3. O que nunca fazer em permissões

- **Nunca** adicione prompts interativos de confirmação para edição de arquivos apenas para vigiar arquivos de configuração do projeto.
- **Nunca** desative globalmente proteções de sandbox ou bloqueios de comandos destrutivos como atalho de conveniência.
