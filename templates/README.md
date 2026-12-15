# Composição das regras técnicas

Antes da adoção, confira as versões instaladas nas fontes oficiais. Proponha ajustes quando a compatibilidade ou a convenção da stack mudar.

## Mapa de camadas e composição

- `nucleo/` — Sempre. Papéis, leis, fluxo, revisão independente e QA pela superfície pública, proteção, mapa de capacidades e princípios universais.
- `templates/ecossistemas/typescript/` — Todo projeto TypeScript. Tipagem estrita, configs em `.ts`, estilo, ESLint/Perfectionist/Prettier/Knip e Zod base.
- `templates/ecossistemas/monorepo-ts/` — Todo monorepo TypeScript. `pnpm` + Turborepo, fronteiras `apps/` vs. `packages/`, `packages/contracts` e contexto isolado por app.
- `templates/stacks/nextjs-web/` — Apps frontend Next.js. Next.js App Router, React 19, TanStack (Query/Form/Table), Zod e regras visuais Web.
- `templates/stacks/react-native-mobile/` — Apps mobile React Native. Expo, New Architecture, Expo Router, TanStack (Query/Form), Zod e Mobile UX.
- `templates/stacks/nestjs-backend/` — APIs backend NestJS. NestJS modular por domínio, Fastify, Drizzle, Zod e Vitest + SWC (sem TanStack).

---

## Regras de composição

- **Limites por stack** — nunca misture regras de frontend (como componentes em subpasta `index.tsx` ou regras de CSS/DOM) no escopo do backend, nem padrões de backend em apps cliente.
- **Materialize apenas o que entra no projeto** — em um monorepo Mobile + NestJS, o template `nextjs-web/` **não** é copiado para o destino.
- **Divida por coesão no destino** — em monorepos, organize `ia/regras/` em arquivos ou subpastas coesas por escopo (como `ia/regras/base/`, `ia/regras/api/` e `ia/regras/mobile/`) com `AGENTS.md` (e `CLAUDE.md`) na pasta de cada app ou pacote.
- **Especialização** — substitua apenas a obrigação conflitante no escopo específico. Preserve as demais garantias e exceções. Em TypeScript, TS-06 restringe só os comentários de U-05.
- **Automação** — retire uma obrigação apenas após demonstrar que a checagem obrigatória detecta a violação em todo o escopo. Preserve exceções, lacunas e decisões que dependem de julgamento.
