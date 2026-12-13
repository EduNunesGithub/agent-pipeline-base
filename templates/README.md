# Templates Componíveis e Norte de Qualidade

Esta pasta concentra bases especializadas em duas camadas (Ecossistemas e Stacks) que podem ser:

1. **Adotadas diretamente** em projetos single-stack (ex.: Núcleo + TypeScript + Next.js Web).
2. **Compostas em projetos híbridos ou monorepos** (ex.: Núcleo + TypeScript + Monorepo TS + React Native Mobile + NestJS Backend).
3. **Consultadas como norte de qualidade** durante a adoção genérica em outras linguagens ou frameworks.

---

## Cláusula de senso crítico vivo (obrigatória)

Tecnologias, SDKs e convenções oficiais evoluem rápido. **Nenhum template desta pasta deve ser copiado como verdade imutável.**

Antes de materializar qualquer template no projeto destino (`ADOCAO.md › Etapa 3`), a IA é obrigada a:

1. Conferir a documentação oficial atual das versões que serão adotadas (ou já instaladas).
2. Reavaliar se cada regra, biblioteca, estrutura de pastas e extensão de configuração (`.ts` vs. exceções) continua sendo a melhor prática idiomática.
3. Propor ajustes claros ao humano quando uma versão nova simplificar, substituir ou mudar uma convenção do template.

---

## Mapa de camadas e composição

| Camada | Pasta | O que cobre | Quando compor |
| :--- | :--- | :--- | :--- |
| **Camada 0** | `nucleo/` | Papéis, leis, fluxo, revisão caixa-branca anti-viés, validação caixa-preta (QA), proteção, mapa de capacidades e princípios universais | Sempre |
| **Camada 1 · Ecossistema** | `templates/ecossistemas/typescript/` | Tipagem estrita, configs em `.ts`, estilo, ESLint/Perfectionist/Prettier/Knip e Zod base | Todo projeto TypeScript |
| **Camada 1 · Arquitetura** | `templates/ecossistemas/monorepo-ts/` | `pnpm` + Turborepo, fronteiras `apps/` vs. `packages/`, `packages/contracts` e contexto isolado por app | Todo monorepo TypeScript |
| **Camada 2 · Web** | `templates/stacks/nextjs-web/` | Next.js App Router, React 19, TanStack (Query/Form/Table), Zod e regras visuais Web | Apps frontend Next.js |
| **Camada 2 · Mobile** | `templates/stacks/react-native-mobile/` | Expo, New Architecture, Expo Router, TanStack (Query/Form), Zod e Mobile UX | Apps mobile React Native |
| **Camada 2 · Backend** | `templates/stacks/nestjs-backend/` | NestJS modular por domínio, Fastify, Drizzle, Zod e Vitest + SWC (sem TanStack) | APIs backend NestJS |

---

## Regras de composição

- **Zero vazamento entre stacks:** nunca misture regras de frontend (como componentes em subpasta `index.tsx` ou regras de CSS/DOM) no escopo do backend, nem padrões de backend em apps cliente.
- **Materialize apenas o que entra no projeto:** em um monorepo Mobile + NestJS, o template `nextjs-web/` **não** é copiado para o destino.
- **Divida por coesão no destino:** em monorepos, organize `ia/regras/` em arquivos ou subpastas coesas por escopo (como `ia/regras/base/`, `ia/regras/api/` e `ia/regras/mobile/`) com `AGENTS.md` (e `CLAUDE.md`) na pasta de cada app ou pacote.
- **Substituição entre camadas:** quando uma camada específica endurecer uma regra universal (como `TS-06` sobre `U-05`) ou definir convenção idiomática própria (como sufixos do NestJS em `NST-01`), ela **substitui** a regra mais geral dentro daquele escopo em vez de empilhar duas regras concorrentes.
- **Poda pelo linter:** regras 100% garantidas sem exceção por ferramentas estáticas configuradas no destino são podadas do texto ao materializar `ia/regras/`.
