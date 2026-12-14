# Proteção de Caminhos Sensíveis

Este documento substitui prompts interativos constantes (`permissions.ask`) por um modelo de **proteção sem fricção durante a execução e com rigor absoluto na verificação**.

> **Por quê:** travar cada edição em arquivos de configuração com perguntas interativas interrompe fluxos longos e gera fadiga de aprovação — levando o humano a aprovar no piloto automático e reduzindo a segurança real.

---

## 1. Separação entre comando destrutivo e arquivo sensível

| Categoria | Exemplos | Mecanismo de proteção |
| :--- | :--- | :--- |
| **Ação destrutiva ou irreversível** | `git push --force`, `git reset --hard`, `git clean -fd`, apagar banco de produção | Bloqueio duro (`permissions.deny` no Claude Code e política de sandbox/contrato no Codex e no Antigravity) |
| **Arquivos da pipeline** | Arquivos e pastas de governança listados em `AGENTS.md` / `ia/fatos.md` (`AGENTS.md`, `ia/`, pastas de adaptadores) | Contrato estrito: subagentes nunca editam; orquestrador só altera sob as regras de `ia/manutencao.md` |
| **Caminhos protegidos do projeto** | Manifestos/locks, configs de checagem e framework, CI/CD, infra/Docker, schema/migrações de banco, segurança/auth | Lista declarativa em `ia/fatos.md` + autorização explícita na delegação + Diff Gate + Revisão + destaque na entrega |

---

## 2. Como funciona o ciclo de proteção

1. **Inventário declarativo (`ia/fatos.md`):** durante a adoção (e quando surgirem novos arquivos críticos de infra/checagem), o projeto mantém uma lista enxuta de padrões protegidos em `ia/fatos.md › Caminhos protegidos`.
2. **Autorização antes de delegar:** se a tarefa realmente exige modificar um caminho protegido, o orquestrador lista esse caminho em `Protegidos autorizados` na delegação com o motivo objetivo.
   - Se a alteração envolve decisão cara de desfazer (`AGENTS.md › Leis invioláveis`, item 3), o orquestrador pede aprovação ao humano **antes** de delegar.
3. **Respeito durante a execução:** o implementador só altera um protegido se ele constar em `Protegidos autorizados`. Se descobrir durante a pesquisa que precisa alterar outro protegido, devolve bloqueio ao orquestrador em vez de editar em silêncio.
   - Se uma ferramenta ou gerador tocar um caminho protegido como efeito colateral inesperado, o implementador relata imediatamente no retorno para o orquestrador desfazer ou apresentar ao humano.
4. **Diff Gate obrigatório (Orquestrador):** ao conferir o retorno (`git status` + `git diff`), o orquestrador cruza todos os caminhos alterados com a lista de protegidos em `ia/fatos.md`.
   - **Alteração não autorizada:** bloqueia o aceite; desfaz ou exige correção antes de prosseguir.
   - **Alteração autorizada:** verifica se não afrouxou nenhuma checagem ou garantia.
5. **Verificação independente (Revisor):** toda tarefa que altera caminho protegido aciona obrigatoriamente revisão independente (`ia/fluxo.md › 6. Validar, revisar e acionar QA`), que confere se a mudança é legítima e consistente com o pedido.
6. **Destaque obrigatório antes do commit:** toda alteração autorizada em caminho protegido aparece destacada na entrega final ao humano (com caminho e justificativa), e só vai para o histórico quando o humano autorizar o commit.

---

## 3. O que nunca fazer nas permissões das ferramentas

- **Nunca** adicione regras de edição de arquivos (como `Edit(...)`) em `permissions.ask` apenas para vigiar arquivos de configuração.
- **Nunca** use afrouxamento global de sandbox ou `bypassPermissions` como atalho para contornar proteções de comando destrutivo.
