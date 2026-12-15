# Guia da Pipeline de Agentes

Para: humanos · Quando ler: para entender como a pasta `ia/` opera no dia a dia.

Esta pasta organiza como os agentes de IA planejam, implementam, revisam, validam e mantêm a qualidade técnica deste repositório.

---

## Como funciona no dia a dia

1. Você envia um pedido na sessão principal (o **Orquestrador**).
2. Perguntas diretas e pedidos de explicação são respondidos na hora, sem abrir delegação.
3. Antes de qualquer trabalho que delegue ou altere o repositório, o Orquestrador alinha com você em múltipla escolha quais provedores e modelos serão usados na conversa (a menos que você já tenha informado isso).
4. Mudanças no código são delegadas de forma sequencial a um **Implementador** (`executor-rapido`, `executor-padrao` ou `executor-avancado`), no provedor escolhido, com autonomia para pesquisar a partir do Mapa de Capacidades, decidir o desenho interno, implementar, testar e validar.
5. O Orquestrador executa o Diff Gate e as checagens completas. Quando há sinal de risco técnico ou estrutural, aciona o **Revisor** caixa-branca independente (contexto limpo, até 5 ciclos com triagem após o ciclo 2).
6. Quando há comportamento observável (tela, fluxo, visual, API pública ou CLI), o Orquestrador prepara o ambiente em estado limpo ou restaurável, aciona o **QA** caixa-preta independente (regido pela fonte única `ia/qa.md`, até 3 ciclos com triagem após o ciclo 2) e restaura o ambiente ao encerrar.
7. A entrega apresenta resumo objetivo, escolhas relevantes, caminhos protegidos alterados e o quadro separado de verificação. Commits só acontecem quando você pedir.

---

## Onde encontrar cada coisa

| Necessidade | Local |
| :--- | :--- |
| Instalar, rodar e checar o projeto | `README.md` na raiz |
| Regras sempre carregadas | `AGENTS.md` na raiz (e nos pacotes) |
| Capacidades existentes (sem código) | `ia/mapa.md` (ou `ia/mapas/`) |
| Provedores, checagens, QA e protegidos | `ia/fatos.md` |
| Regras técnicas e convenções | `ia/regras/` |
| Pendências fora de escopo | `ia/pendencias.md` |
| Adaptadores de ferramentas de IA | `.claude/`, `.codex/`, `.agents/` |
| Histórico de decisões | `git log` |

---

## Estrutura de `ia/`

```text
ia/
├── README.md              # Este guia humano
├── fluxo.md               # Ciclo de trabalho do Orquestrador
├── delegacao-externa.md   # Protocolo para delegar papéis a outros provedores
├── implementador.md       # Contrato e autonomia do Implementador
├── revisor.md             # Contrato caixa-branca anti-viés do Revisor
├── revisao.md             # Protocolo de revisão, snapshots e convergência
├── qa.md                  # Fonte única do contrato caixa-preta do QA
├── validacao-qa.md        # Protocolo de QA vivo, Charter cego e convergência
├── protecao.md            # Proteção de caminhos sensíveis sem fricção
├── manutencao.md          # Congelamento, escada de remédios e padrão de escrita
├── fatos.md               # Provedores, checagens, ambiente de QA e protegidos
├── pendencias.md          # Itens adiados e defeitos fora de escopo
├── mapa.md                # Catálogo macro de capacidades (ou `ia/mapas/`)
└── regras/                # Regras técnicas em arquivos ou subpastas coesas
```

---

## Como evoluir ou corrigir a pipeline

- Para registrar uma regra duradoura, peça explicitamente (ex.: "a partir de agora, sempre X").
- A pipeline não cresce sozinha: agentes não adicionam regras nem documentação espontânea. Em falha recorrente, o Orquestrador propõe o ajuste em múltipla escolha (priorizando checagem automática antes de texto novo) e aguarda sua decisão.

---

## Sinais de saúde

- **Saudável:** entregas limpas, poucos ciclos de revisão e QA, implementadores decidindo o "como" sem devoluções triviais, defeitos do QA virando testes automatizados de regressão e `ia/` estável entre tarefas.
- **Sinais de alerta:**
  - orquestrador escrevendo código de produto, listando arquivos exatos na delegação ou improvisando QA sem autorização;
  - perguntas ao humano em texto livre aberto ou trabalho iniciado sem alinhar provedores e modelos;
  - delegação a outro provedor com troca silenciosa em caso de falha;
  - Charter de QA vazando caminhos de código, jargão interno ou prescrição de ferramenta;
  - adaptador de `qa` duplicando `ia/qa.md`, sem via operacional ativa ou divergindo de `ia/fatos.md`;
  - entrega marcada como `Concluído.` irrestrito com QA pendente ou critério obrigatório sem evidência viva;
  - tarefas ultrapassando 2 ciclos de revisão ou QA com frequência (ou ping-pong `Revisor ↔ QA`);
  - arquivos em `ia/regras/` misturando assuntos desconexos ou repetindo o que o linter já garante;
  - Mapa de Capacidades descrevendo funções, tipos ou assinaturas.
