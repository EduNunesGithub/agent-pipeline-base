# Stack · Frontend Web (Next.js + React)

Template especializado para aplicações web em **Next.js (App Router)** com **React 19**, **Zod**, ecossistema **TanStack** onde há ganho técnico real e regras visuais consolidadas.

Componha sempre com `nucleo/` e `templates/ecossistemas/typescript/` (além de `templates/ecossistemas/monorepo-ts/` quando fizer parte de um monorepo).

## Arquivos deste template

- `bibliotecas.md`: matriz de bibliotecas preferenciais e regras de adoção sob demanda (`WEB-B01` a `WEB-B03`).
- `nextjs.md`: fronteira servidor/cliente, isolamento de código de servidor, cache explícito e defesa de entradas (`NXT-01` a `NXT-05`).
- `react.md`: features e `shared/` com subpastas canônicas e uma unidade por pasta (com árvore visual de referência), lógica fora da interface, estado mínimo, hooks e condicionais inline no JSX (`RCT-01` a `RCT-06`).
- `tanstack.md`: TanStack Query, Form, Table e uso criterioso do ecossistema (`TSK-01` a `TSK-04`).
- `visual.md`: Base UI, Motion, Tailwind com `twMerge`, escalas visuais, tipografia e acessibilidade (`VIS-01` a `VIS-09`).

## Organização idiomática

Rotas e arquivos especiais do Next.js vivem em `src/app/` de forma fina. Cada domínio mora em `features/<dominio>/` e o código reutilizável em `shared/`, ambos organizados em subpastas canônicas por papel com uma unidade por pasta (`<unidade>/index.ts(x)` e teste colado) — a árvore visual completa de referência está dentro de `react.md › RCT-01` para ser carregada diretamente no projeto destino.

## Pontos para reavaliar na sondagem de adoção

- Confirmar se o aplicativo Web possui backend próprio ou consome uma API separada do monorepo (como um serviço NestJS), ajustando `bibliotecas.md` e `NXT-03`/`NXT-05` para não duplicar ORM ou autenticação no frontend.
- Conferir na documentação oficial atual do Next.js a versão instalada e os mecanismos vigentes de cache explícito e configuração em TypeScript.
- Conferir se os pacotes TanStack adotados (Query, Form com Standard Schema, Table) possuem mudanças de API na versão instalada.
