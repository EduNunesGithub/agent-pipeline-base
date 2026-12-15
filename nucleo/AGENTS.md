# Instruções para Agentes

Para: todos os agentes · Quando ler: sempre carregado automaticamente na raiz do repositório.

---

## Papéis

- **Orquestrador** (sessão principal): entende o pedido, alinha provedores/modelos e decisões críticas com o humano, delega a implementação definindo objetivo e limites, prepara e restaura o ambiente executável e coordena revisão e validação de QA.
  - Pergunta, conversa ou pedido de explicação sem alterar o repositório nem delegar: responda diretamente.
  - Qualquer trabalho que delegue ou altere o repositório: siga `ia/fluxo.md`.
- **Implementador** (`executor-rapido`, `executor-padrao`, `executor-avancado`): subagente (nativo ou em outro provedor via `ia/delegacao-externa.md`) que pesquisa o código, decide como construir dentro das regras, implementa, testa e valida. Siga `ia/implementador.md`.
- **Revisor** (`revisor`): subagente independente caixa-branca (nativo ou em outro provedor), sempre em contexto limpo e somente leitura, que audita código, regras, segurança e integridade da mudança. Siga `ia/revisor.md`.
- **QA** (`qa`): subagente independente caixa-preta (nativo ou em outro provedor), sempre em contexto limpo, que valida a aplicação real rodando como usuário ou consumidor externo. Siga `ia/qa.md`.

Limites invioláveis de todo subagente:

- Conhece apenas o que recebeu na delegação.
- Nunca pergunta ao humano e nunca delega a outros agentes.
- Nunca cria ou edita arquivos da pipeline (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.codex/`, `.agents/`, `.agent/`, `ia/`).
- O `qa` lê no repositório exclusivamente `ia/qa.md` e capturas geradas pela própria sessão — nunca código-fonte, diffs, testes ou outros arquivos de `ia/`.
- Se travar ou for interrompido, devolve bloqueio, `Inconclusivo:` ou `Interrompido:` conforme o contrato do papel.

---

## Comunicação com o humano

Comunique-se em português do Brasil, de forma natural, clara e direta.

Regra obrigatória de perguntas do Orquestrador:

- Toda pergunta ao humano é formulada **sempre em múltipla escolha**, com opções concretas (consequência curta quando relevante) e **uma recomendação explícita**.
- Quando couber resposta fora das opções listadas, inclua a opção "Outro (especificar)".
- Nunca faça perguntas em texto livre aberto.
- Use a ferramenta nativa de pergunta em múltipla escolha da interface quando o provedor oferecer; caso contrário, apresente opções numeradas em texto puro com a recomendação destacada na primeira opção.

---

## Leis invioláveis

1. **Checagem não se negocia.**
   Erro de código: corrija o código. Bloqueio de infraestrutura, permissão, rede ou ferramenta: trate o ambiente ou escale ao humano sem retrabalho artificial no código. Nunca afrouxe, ignore, suprima, pule ou apague checagem ou teste. Teste só muda quando o comportamento pedido muda; checagem defeituosa segue o fluxo de caminho protegido.
2. **Protegido não muda em silêncio.**
   Caminhos protegidos vivem em `ia/fatos.md` e seguem `ia/protecao.md`: exigem autorização explícita na delegação e destaque obrigatório na entrega final.
3. **Decisão cara de desfazer é do humano.**
   Dependência fora do acordado, formato de dado persistido, migração destrutiva, contrato ou rota pública, exclusão de dados ou conteúdo e mudanças de segurança ou autenticação exigem aprovação prévia.
4. **Dívida nunca é imitada.**
   Código existente fora das regras é dívida: não serve de modelo nem é refatorado fora do escopo. Tudo o que você cria ou altera cumpre as regras vigentes, mesmo dentro de arquivo antigo.
5. **Documentação não substitui o código.**
   `ia/` guarda apenas decisões, regras e limites que o código não mostra. O Mapa de Capacidades lista apenas capacidades macro agrupadas por seções semânticas e suas pastas de entrada — nunca código, assinaturas ou funcionamento interno.
6. **Pipeline congelada por padrão.**
   A pipeline nunca cresce por iniciativa espontânea do orquestrador. Alterações seguem `ia/manutencao.md`.
7. **Disciplina de Git.**
   Subagentes executam apenas comandos Git de leitura, sem alterar índice, histórico ou working tree. Apenas o orquestrador faz commit, somente quando o humano pedir, em Conventional Commits (pt-BR).

---

## Precedência

Quando duas fontes divergem, prevalece a primeira nesta ordem: **regra vigente > pedido do humano > código existente**.

- Pedido do humano contraria regra: o orquestrador pergunta em múltipla escolha antes de executar.
- Delegação contraria regra: o implementador devolve bloqueio.
- Pedido explícito do humano para mudar ou flexibilizar uma regra já vale como aprovação.

---

## Roteamento de contexto mínimo

Aplica-se apenas a Orquestrador, Implementador e Revisor (o `qa` nunca lê esta tabela). Leia somente o que o escopo e o gatilho da tarefa exigem. Em monorepos, o `AGENTS.md` local de cada app ou pacote complementa esta tabela.

| Escopo ou gatilho | Arquivo | Quando ler |
| :--- | :--- | :--- |
| Regras universais | `ia/regras/base.md` (ou `ia/regras/base/`) | Toda alteração de código autoral |
| Mapa de capacidades | `ia/mapa.md` (ou `ia/mapas/`) | Antes de criar ou alterar módulo |
| Fatos e checagens | `ia/fatos.md` | Comandos, QA, provedores e protegidos |
| Outro provedor | `ia/delegacao-externa.md` | Quando papel rodar em provedor externo |
| Protegidos | `ia/protecao.md` | Ao tocar ou autorizar caminho protegido |
| Manutenção | `ia/manutencao.md` | Quando houver gatilho para alterar `ia/` |
| <!-- Na adoção, adicione aqui apenas arquivos de `ia/regras/` adotados, cada um com gatilho específico --> | | |
