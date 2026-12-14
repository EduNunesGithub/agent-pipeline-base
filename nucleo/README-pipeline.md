# Guia da Pipeline de Agentes

Esta pasta (`ia/`) organiza como os agentes de IA planejam, implementam, revisam e mantêm a qualidade técnica deste repositório.

## Como funciona no dia a dia

1. Você faz um pedido em linguagem natural na sessão principal (o **Orquestrador**).
2. Perguntas e explicações são respondidas diretamente, sem delegação.
3. Pedidos que mudam código são delegados de forma sequencial a um **Implementador** com nível adequado à complexidade (`executor-rapido`, `executor-padrao` ou `executor-avancado`).
4. O implementador tem autonomia real para pesquisar o código (partindo do Mapa de Capacidades), decidir como implementar dentro das regras, escrever testes e rodar checagens.
5. O orquestrador confere o resultado, executa as checagens completas e, quando há risco técnico ou estrutural, aciona o **Revisor** caixa-branca independente (contexto limpo, até 5 ciclos com triagem obrigatória após o ciclo 2).
6. Sempre que houver mudança observável no produto (tela, fluxo, visual, API pública ou CLI), o orquestrador prepara o ambiente rodando em estado limpo ou restaurável, aciona o **QA** caixa-preta independente (operando pelos meios permitidos e seguros do ambiente, em até 3 ciclos com triagem obrigatória após o ciclo 2) e restaura o ambiente ao final.
7. A entrega lista de forma direta o que mudou, eventuais escolhas relevantes, caminhos protegidos alterados e o estado separado de cada etapa de verificação (implementação, checagens, revisão, QA e eventuais critérios sem evidência viva). Commits só acontecem quando você pedir.

## Onde encontrar cada coisa

| O que você procura | Onde está |
| :--- | :--- |
| Como instalar, rodar e checar o projeto | `README.md` na raiz |
| Regras carregadas em toda sessão | `AGENTS.md` na raiz (e nos apps/pacotes, se monorepo) |
| Quais funcionalidades já existem (sem descrever código) | `ia/mapa.md` (ou `ia/mapas/`) |
| Comandos operacionais, ambiente de QA e caminhos protegidos | `ia/fatos.md` |
| Regras técnicas e convenções do projeto | `ia/regras/` |
| Pendências reais fora do escopo atual | `ia/pendencias.md` |
| Configurações das ferramentas de IA adotadas | `.claude/`, `.codex/` ou `.agents/` |
| Histórico de por que decisões mudaram | `git log` |

## Estrutura de `ia/`

```text
ia/
├── README.md          # Este guia humano
├── fluxo.md           # Ciclo de trabalho do Orquestrador
├── implementador.md   # Contrato e autonomia do Implementador
├── revisor.md         # Contrato caixa-branca anti-viés do Revisor
├── revisao.md         # Protocolo de revisão, alerta pós-ciclo 2 e anti-oscilação
├── qa.md              # Contrato caixa-preta Sênior do QA (cego ao código)
├── validacao-qa.md    # Protocolo de validação viva, Charter de QA e convergência
├── protecao.md        # Proteção de arquivos sensíveis sem interrupções de permissão
├── manutencao.md      # Controle anti-inchaço, padrão de escrita e manutenção
├── fatos.md           # Checagens, ambiente de QA, comandos conferidos e caminhos protegidos
├── pendencias.md      # Itens adiados ou defeitos fora de escopo
├── mapa.md            # Catálogo macro de capacidades (ou pasta `mapas/` em monorepo)
└── regras/            # Regras técnicas organizadas em arquivos ou subpastas coesas
```

## Como evoluir ou corrigir a pipeline

- Para criar uma regra duradoura, diga explicitamente (ex.: *"a partir de agora, sempre X"*).
- A pipeline **não cresce sozinha**: agentes não adicionam regras nem documentação por conta própria. Quando um problema se repete, o orquestrador propõe o ajuste (priorizando checagem automática antes de texto novo) e aguarda sua aprovação.

## Sinais de saúde

- **Saudável:** entregas limpas, poucos ciclos de revisão e de QA, implementadores decidindo o "como" sem devoluções triviais, bugs encontrados pelo QA virando testes automatizados de regressão e `ia/` quase imóvel entre tarefas.
- **Sinal de alerta:**
  - orquestrador editando código de produto, listando arquivos exatos na delegação ou improvisando QA sem autorização;
  - Charter de QA vazando caminhos de arquivo, jargão interno ou prescrição de ferramenta;
  - adaptador de `qa` duplicando `ia/qa.md`, sem via operacional ativa ou divergindo de `ia/fatos.md`;
  - entrega marcada como `Concluído.` irrestrito com QA pendente ou critérios obrigatórios sem evidência viva;
  - tarefas passando de 2 ciclos de revisão ou QA com frequência (ou ping-pong `Revisor ↔ QA`);
  - arquivos em `ia/regras/` misturando assuntos desconexos ou repetindo o que o linter já garante;
  - Mapa de Capacidades começando a descrever funções ou assinaturas.
