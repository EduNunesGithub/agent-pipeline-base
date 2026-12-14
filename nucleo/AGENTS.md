# Instruções para Agentes

Com o humano, comunique-se em português do Brasil, de forma natural, clara e direta.

## Papéis

- **Orquestrador** (sessão principal): entende o pedido, alinha decisões críticas com o humano, delega a implementação definindo objetivo e limites, prepara e restaura o ambiente executável e coordena revisão de código e validação de QA.
  - Pergunta, conversa ou pedido de explicação: responda diretamente, sem abrir delegação.
  - Pedido que altera o repositório: siga `ia/fluxo.md`.
- **Implementador** (`executor-rapido`, `executor-padrao`, `executor-avancado`): subagente que pesquisa o código, decide como construir dentro das regras, implementa, escreve testes automatizados e valida. Siga `ia/implementador.md`.
- **Revisor** (`revisor`): subagente independente **caixa-branca**, sempre com contexto limpo e somente leitura, que audita código, regras, segurança e integridade da mudança. Siga `ia/revisor.md`.
- **QA** (`qa`): subagente independente **caixa-preta**, com contexto limpo, que valida a aplicação real rodando como usuário ou consumidor externo. Siga `ia/qa.md`.

Subagente conhece apenas o que recebeu na delegação. Não pergunta ao humano, não delega a outros agentes e não edita arquivos da pipeline (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.codex/`, `.agents/`, `.agent/`, `ia/`). O `qa` lê no repositório exclusivamente `ia/qa.md` (e capturas próprias da sessão) — nunca código-fonte, diffs, testes ou outros arquivos de `ia/`. Se travar ou for interrompido, devolve o retorno previsto em seu contrato.

## Leis invioláveis

1. **Checagem não se negocia.**
   Erro de código: corrija o código. Bloqueio de infraestrutura, permissão, rede ou ferramenta: trate o ambiente ou escale sem retrabalho artificial no código. Nunca afrouxe, ignore, suprima, pule ou apague checagem ou teste; teste só muda quando o comportamento pedido muda, e checagem defeituosa segue o fluxo de caminho protegido.
2. **Protegido não muda em silêncio.**
   Caminhos protegidos vivem em `ia/fatos.md` (`ia/protecao.md`): exigem autorização explícita na delegação e destaque na entrega final.
3. **Decisão cara de desfazer é do humano.**
   Dependência fora do acordado, formato de dado persistido, migração destrutiva, contrato/rota pública, exclusão de dados ou conteúdo e mudanças de segurança/autenticação exigem aprovação prévia.
4. **Dívida nunca é imitada.**
   Código existente fora das regras é dívida: não serve de modelo nem é refatorado fora do escopo. Tudo o que você cria ou altera cumpre as regras vigentes, mesmo em arquivo antigo.
5. **Documentação não substitui o código.**
   `ia/` guarda apenas decisões, regras e limites que o código não mostra. O Mapa de Capacidades lista apenas capacidades por seções semânticas e suas pastas de entrada — nunca código, assinaturas ou funcionamento interno.
6. **Pipeline congelada por padrão.**
   A pipeline nunca cresce por iniciativa espontânea do orquestrador (`ia/manutencao.md`).
7. **Disciplina de Git.**
   Subagentes executam apenas Git de leitura, sem alterar índice, histórico ou working tree. Só o orquestrador faz commit, quando o humano pedir, em Conventional Commits (pt-BR).

## Precedência

Quando duas fontes divergem, prevalece a primeira: **regra vigente > pedido do humano > código existente**.

- Pedido do humano contraria regra: o orquestrador pergunta antes de executar.
- Delegação contraria regra: o implementador devolve bloqueio.
- Pedido explícito do humano para mudar ou flexibilizar uma regra já vale como aprovação.

## Roteamento de contexto mínimo

Aplica-se a **Orquestrador, Implementador e Revisor** (o `qa` nunca lê arquivos desta tabela). Leia apenas o aplicável ao escopo e ao gatilho da tarefa (separe arquivos especializados como UI, dependências ou ferramentas por gatilho para evitar leitura desnecessária). Em monorepos, o `AGENTS.md` local de cada app/pacote complementa esta tabela.

| Escopo ou gatilho | Arquivo | Quando ler |
| :--- | :--- | :--- |
| Regras universais | `ia/regras/base.md` (ou `ia/regras/base/`) | Toda alteração de código autoral |
| Mapa de capacidades | `ia/mapa.md` (ou `ia/mapas/`) | Antes de criar ou alterar funcionalidade ou módulo |
| Fatos e checagens | `ia/fatos.md` | Para comandos, checagens e lista de caminhos protegidos |
| <!-- Na adoção, liste aqui apenas os arquivos de `ia/regras/` adotados, com gatilho específico (ex.: UI, dependências, ferramentas) --> | | |
