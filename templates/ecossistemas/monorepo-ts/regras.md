# Regras Arquiteturais · Monorepo TypeScript

Para: Implementadores e Revisor · Quando ler: ao mexer em fronteiras entre apps, pacotes compartilhados, contratos ou configurações de workspace.

Define fronteiras entre aplicativos e pacotes, compartilhamento seguro de contratos e isolamento de contexto para agentes em monorepos TypeScript.

### MON-01 · Separação estrita entre aplicativos e pacotes compartilhados

Aplicações executáveis e implantáveis moram exclusivamente na pasta de aplicativos. Código compartilhado entre dois ou mais aplicativos e configurações comuns do workspace moram exclusivamente na pasta de pacotes.

- **Como aplicar:**
  - Crie um pacote compartilhado apenas quando existir reuso real entre aplicativos ou necessidade clara de contrato ou configuração comum.
  - Evite pacotes genéricos sem responsabilidade bem definida (como um pacote genérico de utilitários misturados).
- **Verificação:** revisão independente e conferência de `pnpm-workspace.yaml`.

> Por quê: fronteiras nítidas impedem acoplamento acidental e mantêm o grafo de tarefas do Turborepo previsível e cacheável.

```text
<raiz-do-monorepo>/
├── AGENTS.md                        # Governança global e roteamento raiz
├── CLAUDE.md                        # `@AGENTS.md` (se adotar Claude Code)
├── pnpm-workspace.yaml
├── turbo.json
├── knip.ts
├── apps/
│   ├── api/                         # Backend + AGENTS.md (e CLAUDE.md) locais
│   └── mobile/                      # App cliente + AGENTS.md (e CLAUDE.md) locais
└── packages/
    ├── contracts/                   # Schemas Zod e tipos compartilhados (fonte única)
    ├── typescript-config/           # Bases compartilhadas de tsconfig
    └── eslint-config/               # Presets compartilhadas de ESLint e regras customizadas
```

### MON-02 · Proibição absoluta de imports cruzados entre aplicativos

Um aplicativo nunca importa código, tipos ou schemas diretamente de outro aplicativo. Todo compartilhamento entre aplicações passa obrigatoriamente por um pacote dedicado na pasta de pacotes.

- **Quando se aplica:**
  - Imports estáticos, imports dinâmicos, importações somente de tipo e arquivos de configuração.
- **Verificação:** regras de fronteira no ESLint, conferência de dependências no manifesto de cada workspace e revisão independente.

> Por quê: acoplar aplicativos diretamente destrói o isolamento de build, vaza dependências de runtime (como bibliotecas de servidor para o mobile) e impede deploys independentes.

```text
Preferir:  apps/mobile  ──►  packages/contracts  ◄──  apps/api
Evitar:    apps/mobile  ──►  apps/api
```

### MON-03 · Contratos compartilhados em pacote dedicado com Zod puro

Contratos de entrada e saída compartilhados entre backend e clientes moram no pacote de contratos como schemas Zod puros, completamente livres de dependência de framework HTTP, ORM ou runtime de plataforma.

- **Como aplicar:**
  - Exporte schemas Zod e tipos inferidos organizados por domínio em `packages/contracts`.
  - Tanto a API quanto os aplicativos clientes importam a mesma fonte pelo nome oficial do pacote (por exemplo, `@repo/contracts`).
- **Exceções:**
  - DTOs ou estruturas internas exclusivas de infraestrutura de um único aplicativo permanecem dentro daquele aplicativo.
- **Verificação:** conferência das dependências do pacote de contratos e revisão independente.

> Por quê: garante ponta a ponta que mobile, web e backend concordam sobre exatamente o mesmo formato de dados e regras de validação, sem acoplamento entre frameworks.

### MON-04 · Protocolo de workspace e estratégia de consumo compatível com todos os runtimes

Toda referência a um pacote interno usa o protocolo de workspace no manifesto do consumidor, com pontos de entrada compatíveis com cada runtime que o consome.

- **Como aplicar:**
  - Declare dependências internas usando `workspace:*`.
  - **Pacotes consumidos apenas por bundlers** (como Next.js e Expo): podem expor a fonte TypeScript diretamente (padrão JIT).
  - **Pacotes consumidos também em runtime por Node/NestJS:** configure build explícito com declarações de tipo geradas e dependência de build prévio no `turbo.json` (`dependsOn: ["^build"]`), salvo se o runtime adotado suportar oficialmente outra estratégia.
- **Verificação:** execução de build, checagem de tipos no workspace e Knip.

> Por quê: diferenças na resolução de módulos entre bundlers e Node são a fonte mais frequente de quebras sutis em monorepos híbridos.

### MON-05 · Isolamento de contexto por aplicativo e pacote

Cada aplicativo e pacote relevante mantém seu próprio arquivo de instruções local, apontando exclusivamente para suas regras, seu mapa de capacidades e seus comandos de verificação.

- **Como aplicar:**
  - Crie `AGENTS.md` local (e `CLAUDE.md` importando `@AGENTS.md`, quando Claude Code for adotado) na raiz de cada aplicativo ou pacote relevante.
  - Ao trabalhar em um único aplicativo, o implementador carrega apenas as regras base, as regras daquele aplicativo e os mapas do aplicativo e de pacotes compartilhados — nunca regras de outros aplicativos.
- **Verificação:** conferência na adoção e sempre que surgir um novo aplicativo ou pacote.

> Por quê: impede que convenções de uma stack poluam o contexto de outra e preserva alta aderência às regras locais.

### MON-06 · Checagens com escopo durante a implementação e completas na integração

Cada aplicativo e pacote expõe scripts padronizados orquestrados via Turborepo para permitir feedback rápido na implementação e validação integral antes da revisão final.

- **Como aplicar:**
  - Padronize os scripts principais em todos os workspaces (`lint`, `typecheck`, `test`, `build`).
  - Implementadores validam primeiro o escopo alterado usando filtros de workspace.
  - O orquestrador executa as checagens completas na integração final e obrigatoriamente valida todos os consumidores sempre que um pacote compartilhado em `packages/*` for alterado.
- **Verificação:** conferência de `turbo.json` e `ia/fatos.md`.

> Por quê: garante agilidade no dia a dia sem permitir que mudanças em contratos compartilhados quebrem silenciosamente outros aplicativos.
