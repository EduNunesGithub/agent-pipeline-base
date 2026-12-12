# Guia da Pipeline de Agentes

Esta pasta (`ia/`) organiza como os agentes de IA planejam, implementam, revisam e mantêm a qualidade técnica deste repositório.

## Como funciona no dia a dia

1. Você faz um pedido em linguagem natural na sessão principal (o **Orquestrador**).
2. Perguntas e explicações são respondidas diretamente, sem delegação.
3. Pedidos que mudam código são delegados de forma sequencial a um **Implementador** com nível adequado à complexidade (`executor-rapido`, `executor-padrao` ou `executor-avancado`).
4. O implementador tem autonomia real para pesquisar o código (partindo do Mapa de Capacidades), decidir como implementar dentro das regras, escrever testes e rodar checagens.
5. O orquestrador confere o resultado, executa as checagens completas, delega ao **QA** a validação de comportamento observável e, quando há risco, aciona o **Revisor** independente (contexto limpo, até 5 ciclos com triagem obrigatória após o ciclo 2).
6. A entrega lista de forma direta o que mudou, eventuais escolhas relevantes, caminhos protegidos alterados e como o trabalho foi verificado. Commits só acontecem quando você pedir.

Para testar sem alterar o projeto, peça por exemplo “Use o QA para cadastrar um item, reabrir a lista e tentar um cadastro inválido no ambiente de teste”. O relatório mostra o que passou, falhou ou ficou sem verificação.

## Onde encontrar cada coisa

| O que você procura | Onde está |
| :--- | :--- |
| Como instalar, rodar e checar o projeto | `README.md` na raiz |
| Regras carregadas em toda sessão | `AGENTS.md` na raiz (e nos apps/pacotes, se monorepo) |
| Quais funcionalidades já existem (sem descrever código) | `ia/mapa.md` (ou `ia/mapas/`) |
| Comandos operacionais e lista de caminhos protegidos | `ia/fatos.md` |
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
├── qa.md              # Validação prática do produto
├── revisor.md         # Contrato anti-viés do Revisor
├── revisao.md         # Protocolo de ciclos, alerta pós-ciclo 2 e anti-oscilação
├── protecao.md        # Proteção de arquivos sensíveis sem interrupções de permissão
├── manutencao.md      # Controle anti-inchaço, padrão de escrita e manutenção
├── fatos.md           # Checagens, comandos conferidos e caminhos protegidos
├── pendencias.md      # Itens adiados ou defeitos fora de escopo
├── mapa.md            # Catálogo macro de capacidades (ou pasta `mapas/` em monorepo)
└── regras/            # Regras técnicas organizadas em arquivos ou subpastas coesas
```

## Como evoluir ou corrigir a pipeline

- Para criar uma regra duradoura, diga explicitamente (ex.: *"a partir de agora, sempre X"*).
- A pipeline **não cresce sozinha**: agentes não adicionam regras nem documentação por conta própria. Quando um problema se repete, o orquestrador propõe o ajuste (priorizando checagem automática antes de texto novo) e aguarda sua aprovação.

## Sinais de saúde

- **Saudável:** entregas limpas, poucos ciclos de revisão, implementadores decidindo o "como" sem devoluções triviais, `ia/` quase imóvel entre tarefas.
- **Sinal de alerta:** orquestrador editando código de produto ou listando arquivos exatos na delegação; tarefas passando de 2 ciclos de revisão com frequência; arquivos em `ia/regras/` misturando assuntos desconexos ou repetindo o que o linter já garante; Mapa de Capacidades começando a descrever funções ou assinaturas.
