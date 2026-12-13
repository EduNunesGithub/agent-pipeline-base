# Base de Pipeline para Agentes de IA

Repositório único para estruturar, padronizar e manter a disciplina arquitetural de agentes de IA em projetos de software — sem microgerenciamento, sem inchaço de contexto e respeitando as convenções idiomáticas de cada stack.

Este repositório **não é copiado às cegas** para o projeto destino. Ele funciona como catálogo-fonte: ao apontá-lo para uma IA e pedir a adoção, a IA segue o protocolo em `ADOCAO.md` e gera no destino apenas o núcleo e as regras relevantes para aquele projeto.

## Dois modos de uso

| Modo | Quando usar | O que acontece na adoção |
| :--- | :--- | :--- |
| **Adoção genérica** | Qualquer linguagem ou stack fora dos templates prontos | A IA conduz uma sondagem com o humano, pesquisa boas práticas atuais da stack e gera regras, checagens e estrutura próprias usando os templates daqui como referência de qualidade |
| **Adoção por templates (ou composta)** | Projetos com Next.js, React Native/Expo, NestJS, TypeScript ou monorepos combinando essas stacks | A IA compõe o núcleo com as camadas aplicáveis, **reavalia criticamente** cada convenção contra a documentação atual das versões escolhidas e adapta tudo ao projeto antes de criar os arquivos |

## Estrutura deste repositório

```text
agent-pipeline-base/
├── README.md                  # Este guia
├── ADOCAO.md                  # Protocolo completo de adoção (sondagem, pesquisa, composição e validação)
├── nucleo/                    # Camada 0: 100% agnóstico de linguagem e stack
│   ├── AGENTS.md              # Modelo raiz enxuto: papéis, leis, precedência e roteamento
│   ├── CLAUDE.md              # Import `@AGENTS.md` para Claude Code
│   ├── README-pipeline.md     # Guia humano da pipeline no projeto destino
│   ├── fluxo.md               # Ciclo do Orquestrador
│   ├── implementador.md       # Contrato do Implementador
│   ├── revisor.md             # Contrato caixa-branca do Revisor independente
│   ├── revisao.md             # Mecânica de revisão (até 5 ciclos, alerta pós-ciclo 2, anti-viés)
│   ├── qa.md                  # Contrato caixa-preta Sênior do QA independente (cego ao código)
│   ├── validacao-qa.md        # Protocolo de validação viva (Charter cego, até 3 ciclos, anti-ping-pong)
│   ├── protecao.md            # Proteção de arquivos sensíveis sem `permissions.ask`
│   ├── manutencao.md          # Congelamento da pipeline, padrão de escrita e controle anti-inchaço
│   ├── principios-universais.md
│   ├── modelos/               # Modelos iniciais de fatos, mapa de capacidades, pendências e subescopos
│   └── adaptadores/           # Configurações-base para Claude Code, Codex e Antigravity
└── templates/                 # Camadas 1 e 2: bases componíveis e norte de qualidade
    ├── README.md              # Regras de composição e cláusula de senso crítico vivo
    ├── ecossistemas/
    │   ├── typescript/        # Tipagem estrita, configs em `.ts`, qualidade estática e Zod
    │   └── monorepo-ts/       # pnpm + Turborepo, fronteiras, contratos compartilhados e escopo por app
    └── stacks/
        ├── nextjs-web/        # Next.js App Router, React 19, TanStack, Zod e regras visuais Web
        ├── react-native-mobile/ # Expo, New Architecture, Expo Router, TanStack, Zod e Mobile UX
        └── nestjs-backend/    # NestJS modular por domínio, Fastify, Drizzle, Zod e Vitest + SWC
```

## Como adotar em um projeto

1. Abra uma sessão do agente de IA (Claude Code, Codex, Antigravity ou outro compatível com `AGENTS.md`) no repositório do projeto destino — novo ou existente.
2. Aponte o caminho (ou URL) deste repositório e peça para adotar a pipeline seguindo `ADOCAO.md`.
3. Responda à sondagem inicial da IA sobre produto, stacks, arquitetura, ferramentas e restrições.
4. Valide o plano de adoção proposto antes que a IA materialize os arquivos no destino.

Exemplo de pedido para iniciar a adoção:

```text
Adote a pipeline do repositório <caminho-ou-url-de-agent-pipeline-base> neste projeto.
Leia ADOCAO.md primeiro e conduza a sondagem comigo antes de criar ou alterar arquivos.
```

## Pilares arquiteturais

- **Autonomia real do implementador:** o orquestrador define objetivo, escopo e critérios verificáveis — nunca dita lista fechada de arquivos nem desenho interno. Execução sequencial, sem paralelismo de implementação, com 3 níveis de executores (`executor-rapido`, `executor-padrao`, `executor-avancado`).
- **Revisão caixa-branca anti-viés e convergente:** portão determinístico obrigatório antes do revisor, leitura fora do diff, auto-refutação obrigatória antes de reportar achados, direito de contestação fundamentada pelo implementador e teto de 5 ciclos com triagem obrigatória após o ciclo 2.
- **Validação caixa-preta real (QA Sênior):** subagente independente em contexto limpo, sob contrato caixa-preta e isolamento técnico proporcional onde suportado sem paralisar a operação, guiado por Charter em linguagem 100% de produto, que opera a aplicação real rodando pelos meios permitidos e seguros do ambiente (Web, Mobile, API pública ou CLI) com técnicas exploratórias Sênior, travas anti-racionalização, parecer explícito para cobertura parcial e interrupções, teto de 3 ciclos com proteção anti-ping-pong (`Revisor ↔ QA`) e conversão de defeitos confirmados em testes automatizados de regressão.
- **Proteção sem fricção:** zero `Edit(...)` em `permissions.ask`. Caminhos protegidos são declarados em `ia/fatos.md`, autorizados na delegação quando necessários, conferidos por Diff Gate e destacados antes do commit.
- **Descoberta rápida sem documentar código:** Mapa de Capacidades agrupado por seções semânticas (1 linha por capacidade macro e sua pasta de entrada), particionado por app/pacote em monorepos, sem assinaturas nem explicações de implementação.
- **Contexto mínimo e congelamento da pipeline:** `AGENTS.md` raiz focado apenas em governança global e roteamento, `AGENTS.md` (e `CLAUDE.md`) aninhados por escopo em monorepos, arquivos de regras divididos por coesão e proibição de crescimento espontâneo da pipeline.
