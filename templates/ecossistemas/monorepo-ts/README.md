# Ecossistema · Monorepo TypeScript

Camada arquitetural componível para monorepos TypeScript combinando múltiplos aplicativos (como Mobile React Native e Backend NestJS, ou Web Next.js, Mobile e API) e pacotes internos compartilhados.

## Stack base recomendada (reavaliar na adoção)

- **Gerenciador de workspaces:** `pnpm` com protocolo de workspace interno.
- **Orquestrador de tarefas e cache:** Turborepo.
- **Saneamento multi-workspace:** Knip configurado para workspaces.

## Como organizar `ia/` no monorepo destino

Em vez de fundir regras de stacks diferentes em um único arquivo gigante, organize `ia/regras/` em **subpastas coesas por escopo** e particione o Mapa de Capacidades em `ia/mapas/`:

```text
ia/
├── mapas/
│   ├── compartilhado.md         # Capacidades de `packages/*`
│   ├── api.md                   # Capacidades de `apps/api`
│   └── mobile.md                # Capacidades de `apps/mobile`
└── regras/
    ├── base/                    # Regras comuns (universais mescladas, TypeScript e monorepo)
    ├── api/                     # Regras idiomáticas do backend
    └── mobile/                  # Regras idiomáticas do mobile
```

A árvore completa de diretórios do monorepo (`apps/`, `packages/` e escopos locais) está documentada diretamente na regra `MON-01` em `regras.md` para permanecer visível aos implementadores no projeto destino.

## Pontos para reavaliar na sondagem de adoção

- Confirmar quais aplicativos nascem agora e se existe necessidade real de pacotes compartilhados além de contratos e configurações de workspace.
- Decidir a estratégia de compilação de cada pacote em `packages/*`: consumo direto da fonte TypeScript funciona bem para bundlers (Next.js e Expo/Metro), mas pacotes consumidos em runtime por Node/NestJS costumam exigir build explícito — confirme na documentação atual das versões escolhidas.
- Conferir compatibilidade do `pnpm` com a versão atual do Expo/Metro (SDKs modernos suportam monorepos `pnpm` automaticamente, sem ajustes manuais no Metro).
