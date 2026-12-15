# Regras de Arquitetura · Backend (NestJS)

Para: Implementadores e Revisor · Quando ler: toda alteração em módulos, controllers, services, repositories, bootstrap ou testes da API NestJS.

Define organização modular idiomática, encapsulamento entre domínios, separação de camadas, ciclo de vida de requisição e testes no NestJS.

### NST-01 · Módulos por domínio com sufixos idiomáticos do NestJS

Organize cada domínio em sua própria pasta de módulo usando os sufixos oficiais do NestJS para identificar o papel de cada arquivo. Nunca force convenções de frontend (como uma subpasta `index.ts` para cada classe) em serviços NestJS.

- **Como aplicar:**
  - **Sufixos oficiais esperados em `src/modules/<dominio>/`:**
    - módulo e entrada: `.module.ts`
    - transporte HTTP: `.controller.ts`
    - regra de negócio: `.service.ts`
    - acesso a dados: `.repository.ts`
    - primitivas do pipeline: `.guard.ts`, `.pipe.ts`, `.interceptor.ts`, `.filter.ts`
    - testes unitários: `.spec.ts`
  - Quando um domínio crescer com múltiplos casos de uso ou subdomínios, agrupe em subpastas coesas dentro do próprio módulo (como `dto/`, `entities/` ou `use-cases/`) mantendo os sufixos explícitos.
- **Verificação:** revisão independente.

> Por quê: os sufixos tornam o papel de cada classe instantaneamente legível na árvore de arquivos e preservam compatibilidade total com o ecossistema e as ferramentas do NestJS.

```text
apps/api/
├── vitest.config.ts                     # Vitest com `unplugin-swc` para decorators/DI
├── drizzle.config.ts                    # Configuração tipada de migrações do Drizzle
├── nest-cli.json                        # Exceção real: Nest CLI exige JSON
├── src/
│   ├── main.ts                          # Bootstrap (FastifyAdapter, shutdown hooks, logger)
│   ├── app.module.ts                    # Composição raiz, ConfigModule, APP_PIPE e módulos
│   ├── config/                          # Validação centralizada de ambiente com Zod
│   ├── database/                        # DatabaseModule, conexão Drizzle e schemas de tabela
│   ├── common/                          # Infraestrutura transversal (filters, interceptors, guards globais)
│   └── modules/
│       └── billing/
│           ├── dto/                     # Schemas/DTOs locais ou derivações de `@repo/contracts`
│           ├── billing.module.ts
│           ├── billing.controller.ts
│           ├── billing.service.ts
│           ├── billing.repository.ts
│           └── billing.service.spec.ts
└── test/
    └── billing.e2e-spec.ts              # Testes ponta a ponta com `TestingModule`
```

```text
Preferir:  modules/billing/billing.service.ts  +  billing.controller.ts
Evitar:    modules/billing/billing-service/index.ts  (padrão de componente frontend)
```

### NST-02 · Encapsulamento estrito entre módulos

Cada módulo de domínio exporta apenas os serviços que compõem sua interface pública explícita. Outros módulos consomem somente o que foi exportado pelo módulo dono — nunca acessando diretamente o repositório ou as tabelas internas de outro domínio.

- **Como aplicar:**
  - Reserve `@Global()` exclusivamente para infraestrutura transversal (como módulo de banco de dados ou de configuração), nunca para módulos de domínio.
  - Elimine dependências circulares reestruturando fronteiras ou extraindo um módulo compartilhado em vez de recorrer a `forwardRef`.
- **Verificação:** inicialização do `TestingModule` e revisão independente.

> Por quê: encapsulamento real permite evoluir cada domínio sem efeitos colaterais em cascata e mantém o monolito modular saudável.

### NST-03 · Separação rigorosa entre Controller, Service e Repository

Cada camada do módulo executa estritamente sua responsabilidade, mantendo regras de negócio isoladas tanto do protocolo HTTP quanto do ORM.

- **Papel de cada camada:**
  - **Controller:** recebe a requisição HTTP, aplica validação e autorização declarativas, delega ao Service e devolve status e corpo da resposta. Nunca contém regra de negócio nem acessa ORM diretamente.
  - **Service:** concentra regras de negócio, orquestração de casos de uso e coordenação entre repositórios ou outros módulos. Nunca depende de objetos crus de requisição ou resposta HTTP.
  - **Repository:** encapsula consultas e escritas no ORM, traduzindo registros de persistência para os modelos esperados pelo domínio.
- **Verificação:** testes unitários isolados de Service e revisão independente.

> Por quê: desacoplar regra de negócio do transporte HTTP e do ORM permite testar lógica sem subir servidor e facilita evoluções de banco ou protocolo.

### NST-04 · Cada primitiva do ciclo de vida do NestJS no seu papel certo

Use as primitivas nativas do pipeline de requisição do NestJS exclusivamente para o propósito para o qual foram projetadas.

| Primitiva | Papel exclusivo |
| :--- | :--- |
| Guard | Autenticação e autorização (decide se a requisição prossegue) |
| Pipe | Parsing e validação de entrada nas fronteiras da rota |
| Interceptor | Transformação de resposta, logging de latência e cache transversal |
| Exception Filter | Mapeamento consistente de exceções para respostas HTTP seguras |

- **Verificação:** revisão independente.

> Por quê: respeitar a ordem oficial do ciclo de vida evita colocar regra de negócio em interceptor ou esconder autorização dentro de pipe.

### NST-05 · Bootstrap com Fastify e encerramento gracioso

Inicialize a aplicação com Fastify (salvo decisão diferente na sondagem), habilite ganchos de encerramento gracioso e feche conexões de banco e recursos externos ao desligar o processo.

- **Como aplicar:**
  - Utilize `FastifyAdapter` em `src/main.ts`, chame `app.enableShutdownHooks()` e implemente fechamento limpo nos ganchos de ciclo de vida do módulo (`OnModuleDestroy` ou `BeforeApplicationShutdown`).
- **Verificação:** testes de subida e encerramento + revisão de `src/main.ts`.

> Por quê: sem shutdown gracioso, deploys e reinicializações em container cortam requisições em andamento e deixam conexões órfãs no banco de dados.

### NST-06 · Variáveis de ambiente validadas com Zod no boot

Toda variável de ambiente é validada via schema Zod no carregamento do módulo de configuração e exposta de forma tipada por um serviço dedicado. Leituras diretas de ambiente espalhadas pelo código são proibidas. Esta regra substitui `U-03` no escopo da API.

- **Como aplicar:**
  - Passe a função de validação baseada em Zod na configuração do `@nestjs/config` em `src/config/`.
  - Bloqueie o uso direto de `process.env` fora da camada de configuração.
- **Verificação:** regra de lint contra `process.env` e teste de inicialização com ambiente inválido.

> Por quê: impede que o serviço suba parcialmente configurado e falhe apenas quando uma rota específica receber tráfego.

### NST-07 · Testes unitários colados em `*.spec.ts` e E2E em `test/`

Testes unitários moram ao lado do arquivo testado usando o sufixo padrão do NestJS, rodando sobre Vitest com SWC. Testes ponta a ponta de fluxos HTTP reais vivem na pasta `test/`.

- **Como aplicar:**
  - **Unitários (`*.spec.ts`):** teste regras de negócio no Service com repositórios dublados, configurado em `vitest.config.ts` com `unplugin-swc`.
  - **Ponta a ponta (`test/*.e2e-spec.ts`):** valide o pipeline completo real (guards, pipes Zod, filtros de erro e persistência) com `Test.createTestingModule`.
- **Verificação:** execução das suítes unitária e E2E.

> Por quê: Vitest com SWC entrega feedback rápido preservando integralmente os metadados de injeção de dependência do NestJS.
