# Templates Componíveis e Norte de Qualidade

Para: Orquestrador na adoção · Quando ler: durante `ADOCAO.md › Etapa 3 · Pesquisa vigente e senso crítico` para compor regras no projeto destino.

Esta pasta concentra bases especializadas em duas camadas (Ecossistemas e Stacks) que podem ser:

1. Adotadas diretamente em projetos single-stack (por exemplo, Núcleo + TypeScript + Next.js Web).
2. Compostas em projetos híbridos ou monorepos (por exemplo, Núcleo + TypeScript + Monorepo TS + React Native Mobile + NestJS Backend).
3. Consultadas como norte de qualidade durante a adoção genérica em outras linguagens ou frameworks.

## Cláusula de senso crítico vivo

Tecnologias, SDKs e convenções oficiais evoluem rápido. Nenhum template desta pasta deve ser copiado como verdade imutável.

Antes de materializar qualquer template no projeto destino (`ADOCAO.md › Etapa 3 · Pesquisa vigente e senso crítico`), a IA deve:

1. Conferir a documentação oficial vigente das versões instaladas ou escolhidas.
2. Reavaliar se cada regra, biblioteca, estrutura de pastas e extensão de configuração continua sendo a melhor prática idiomática.
3. Propor ajustes claros ao humano em múltipla escolha com recomendação quando uma versão recente simplificar, substituir ou mudar uma convenção do template.

## Mapa de camadas e composição

- **Camada 0 · Núcleo (`nucleo/`):** sempre adotada; cobre papéis, comunicação com o humano, leis invioláveis, fluxo, delegação externa entre provedores, revisão caixa-branca anti-viés, validação caixa-preta (QA), proteção, mapa de capacidades e princípios universais.
- **Camada 1 · Ecossistema TypeScript (`templates/ecossistemas/typescript/`):** todo projeto TypeScript; cobre tipagem estrita, configurações em `.ts`, estilo, ESLint/Perfectionist/Prettier/Knip e Zod base.
- **Camada 1 · Arquitetura Monorepo (`templates/ecossistemas/monorepo-ts/`):** todo monorepo TypeScript; cobre `pnpm` + Turborepo, fronteiras `apps/` vs. `packages/`, `packages/contracts` e contexto isolado por app.
- **Camada 2 · Frontend Web (`templates/stacks/nextjs-web/`):** apps frontend Next.js; cobre App Router, React na versão instalada, TanStack (Query/Form/Table), Zod e regras visuais Web.
- **Camada 2 · Mobile (`templates/stacks/react-native-mobile/`):** apps mobile React Native; cobre Expo (New Architecture), Expo Router, TanStack (Query/Form), Zod e ergonomia nativa.
- **Camada 2 · Backend (`templates/stacks/nestjs-backend/`):** APIs backend NestJS; cobre arquitetura modular por domínio, Fastify, Drizzle, Zod e Vitest + SWC (sem TanStack).

## Regras de composição

- **Zero vazamento entre stacks:** nunca misture regras de frontend (como componentes em subpasta `index.tsx` ou regras de CSS/DOM) no escopo do backend, nem padrões de backend em apps cliente.
- **Materialize apenas o que entra no projeto:** em um monorepo Mobile + NestJS, o template `nextjs-web/` não é copiado para o destino.
- **Divida por coesão no destino:** em monorepos, organize `ia/regras/` em arquivos ou subpastas coesas por escopo (como `ia/regras/base/`, `ia/regras/api/` e `ia/regras/mobile/`) com `AGENTS.md` (e `CLAUDE.md`, se adotar Claude Code) na pasta de cada app ou pacote.
- **Substituição entre camadas:** quando uma camada específica endurecer uma regra universal (como `TS-06` sobre `U-05`, ou `NST-06` sobre `U-03`) ou definir convenção idiomática própria (como sufixos do NestJS em `NST-01`), ela substitui a regra mais geral dentro daquele escopo em vez de empilhar duas regras concorrentes.
- **Poda pelo linter:** regras 100% garantidas sem exceção por ferramentas estáticas configuradas no destino são podadas do texto ao materializar `ia/regras/`.
