# Bibliotecas · Backend (NestJS)

Para: Orquestrador, Implementadores e Revisor · Quando ler: ao escolher, instalar ou revisar dependências do serviço NestJS.

Matriz de escolhas preferenciais para serviços NestJS (reavaliável na sondagem). Não inclui bibliotecas de frontend nem do ecossistema TanStack.

| Necessidade | Bibliotecas preferenciais |
| :--- | :--- |
| Framework e runtime | NestJS, Node.js LTS e TypeScript |
| Adapter HTTP | Fastify (`@nestjs/platform-fastify`) — Express apenas com dependência estrita de middleware Express |
| Validação de contratos e DTOs | Zod (via suporte nativo a Standard Schema ou `nestjs-zod`, conforme a versão instalada) |
| Banco de dados e ORM | PostgreSQL e Drizzle ORM (Prisma apenas se decidido na sondagem) |
| Configuração e ambiente | `@nestjs/config` com função de validação em Zod |
| Documentação de API (sob demanda) | `@nestjs/swagger` (integrado aos schemas Zod quando adotado) |
| Logging estruturado | Logger nativo do Fastify (Pino) ou `nestjs-pino` |
| Segurança HTTP | `@fastify/helmet`, `@fastify/cors` e `@nestjs/throttler` |
| Qualidade estática | ESLint, Perfectionist, Prettier e Knip |
| Testes unitários e E2E | Vitest com `unplugin-swc` e `@nestjs/testing` (`app.inject()` no Fastify ou Supertest) |
| Infra local | Docker Compose (serviços isolados conforme `FER-05`) |

### NST-B01 · Uma biblioteca por necessidade e zero mistura de validadores

Cada necessidade usa exclusivamente a biblioteca definida na tabela acordada do projeto. Quando Zod for o validador adotado, nunca misture bibliotecas concorrentes de validação baseadas em decorators no mesmo serviço.

- **Como aplicar:**
  - Evite instalar `class-validator` e `class-transformer` quando a validação do projeto for padronizada em Zod.
- **Exceções:**
  - Dependência fora da tabela ou troca de ORM/adapter HTTP exige aprovação prévia do humano (`AGENTS.md › Leis invioláveis`, item 3).
- **Verificação:** manifesto de dependências e revisão independente.

> Por quê: conviver com dois sistemas de validação cria pipes concorrentes, respostas de erro inconsistentes e quebra o compartilhamento de contratos com clientes Web e Mobile.

### NST-B02 · Instalar apenas sob demanda real

Uma biblioteca da tabela só entra nas dependências do serviço quando o escopo de uma tarefa exige aquele recurso (como Swagger, filas ou limitação de taxa).

- **Verificação:** Knip e manifesto de dependências.

> Por quê: mantém o tempo de inicialização baixo e a superfície de segurança da API enxuta.

### NST-B03 · Instalação e configuração pela documentação da versão

Configure o framework, o adapter HTTP, o ORM, o validador e a suíte de testes seguindo rigorosamente a documentação oficial vigente da versão instalada — incluindo opções de compilação exigidas por decorators e injeção de dependência.

- **Como aplicar:**
  - Confira as opções de metadados e compilação (`emitDecoratorMetadata`, integração com SWC e resolução ESM/CJS) diretamente na documentação oficial vigente da versão em uso.
- **Verificação:** build e execução da suíte de testes unitários e E2E.

> Por quê: receitas antigas para decorators e SWC quebram silenciosamente a injeção de dependência em tempo de execução ou nos testes.
