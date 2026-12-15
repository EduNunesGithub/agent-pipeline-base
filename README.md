# Base de Pipeline para Agentes de IA

Catálogo-fonte para estruturar e manter a disciplina de engenharia de agentes de IA em projetos de software, sem microgerenciamento, sem inchaço de contexto e respeitando o idioma de cada stack.

Este repositório não é copiado às cegas para o projeto destino. Ao apontá-lo para um agente de IA, ele segue `ADOCAO.md` e gera no destino apenas o núcleo e as regras aplicáveis àquele projeto.

---

## Modos de uso

- **Adoção genérica:** para qualquer linguagem ou stack fora de `templates/`. A IA conduz a sondagem em múltipla escolha, consulta a documentação oficial vigente da stack e gera regras, checagens e estrutura próprias usando `templates/` como norte de rigor.
- **Adoção por templates (ou composta):** para TypeScript, monorepos TS, Next.js Web, React Native/Expo Mobile e NestJS Backend. A IA compõe o núcleo com as camadas aplicáveis, reavalia cada convenção contra a documentação oficial das versões adotadas e adapta tudo antes de gravar arquivos.

---

## Estrutura do repositório

```text
agent-pipeline-base/
├── .gitattributes             # Normalização LF para evitar conflitos de formato
├── README.md                  # Este guia
├── ADOCAO.md                  # Protocolo de adoção (sondagem, pesquisa, modelos e materialização)
├── nucleo/                    # Camada 0: agnóstica de linguagem, stack e provedor
│   ├── AGENTS.md              # Governança global sempre carregada e roteamento por gatilho
│   ├── CLAUDE.md              # Importação `@AGENTS.md` para Claude Code
│   ├── README-pipeline.md     # Guia humano da pasta `ia/` no destino
│   ├── fluxo.md               # Ciclo de trabalho do Orquestrador
│   ├── delegacao-externa.md   # Protocolo sob gatilho para delegar a outros provedores
│   ├── implementador.md       # Contrato e autonomia do Implementador
│   ├── revisor.md             # Contrato caixa-branca anti-viés do Revisor
│   ├── revisao.md             # Mecânica de revisão (snapshots, até 5 ciclos, anti-oscilação)
│   ├── qa.md                  # Fonte única do contrato caixa-preta do QA (cego ao código)
│   ├── validacao-qa.md        # Protocolo do Orquestrador para QA vivo (Charter cego, até 3 ciclos)
│   ├── protecao.md            # Proteção de caminhos sensíveis sem fricção de prompts
│   ├── manutencao.md          # Congelamento da pipeline, escada de remédios e escrita limpa
│   ├── principios-universais.md
│   ├── modelos/               # Modelos iniciais de fatos, mapa, pendências e subescopos
│   └── adaptadores/           # Moldes base para Claude Code, Codex e Antigravity
└── templates/                 # Camadas 1 e 2: bases componíveis e norte de qualidade
    ├── README.md              # Regras de composição e cláusula de senso crítico vivo
    ├── ecossistemas/
    │   ├── typescript/        # Tipagem estrita, configs em `.ts`, lint, formato, Knip e Zod
    │   └── monorepo-ts/       # Workspaces, fronteiras entre apps/pacotes e contexto isolado
    └── stacks/
        ├── nextjs-web/        # Next.js App Router, React, TanStack, Zod e visual Web
        ├── react-native-mobile/ # Expo, New Architecture, Expo Router, TanStack e visual Mobile
        └── nestjs-backend/    # NestJS modular por domínio, Fastify, Drizzle, Zod e Vitest
```

---

## Como adotar em um projeto

1. Abra uma sessão do agente de IA no repositório destino (novo ou existente).
2. Aponte o caminho ou URL deste repositório e peça para seguir `ADOCAO.md`.
3. Responda à sondagem em múltipla escolha (produto, stacks, qualidade, provedores, modelos e esforços).
4. Aprove o plano proposto antes da criação ou alteração de arquivos no destino.

Exemplo de pedido inicial:

```text
Adote a pipeline de <caminho-ou-url-de-agent-pipeline-base> neste projeto.
Leia ADOCAO.md primeiro e conduza a sondagem comigo antes de criar ou alterar arquivos.
```

---

## Pilares arquiteturais

- **Autonomia real do implementador:** o orquestrador define objetivo, escopo, critérios verificáveis e invariantes, sem ditar lista fechada de arquivos nem desenho interno. Execução sequencial com três níveis (`executor-rapido`, `executor-padrao`, `executor-avancado`).
- **Delegação entre provedores sem acoplamento:** qualquer papel (implementador, revisor ou QA) pode rodar no provedor da sessão ou em outro provedor adotado (Claude Code, Codex, Antigravity) pelos mecanismos oficiais vigentes, consultados na hora do uso sem fixar comandos, flags, modelos ou versões na pipeline.
- **Alinhamento estruturado com o humano:** toda pergunta do orquestrador usa múltipla escolha com opções e recomendação explícita. Antes de iniciar trabalho no repositório, o orquestrador alinha provedores e modelos da conversa.
- **Revisão caixa-branca convergente:** portão determinístico verde antes do revisor, leitura fora do diff, auto-refutação obrigatória, direito de contestação fundamentada e teto de 5 ciclos com triagem após o ciclo 2.
- **Validação caixa-preta viva (QA Sênior):** subagente independente em contexto limpo, regido pela fonte única `ia/qa.md` e por Charter em linguagem de produto. Opera a aplicação rodando, separa cobertura de lacunas (`Parcial.`), preserva interrupções (`Interrompido:`), respeita teto de 3 ciclos com trava anti-ping-pong e transforma defeitos confirmados em testes de regressão.
- **Proteção sem fricção e contexto mínimo:** caminhos protegidos via lista em `ia/fatos.md`, autorização explícita e Diff Gate; roteamento por gatilho; Mapa de Capacidades macro em 1 linha sem documentar código; pipeline congelada por padrão.
