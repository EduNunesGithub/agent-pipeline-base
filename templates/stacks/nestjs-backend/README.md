# Stack · Backend (NestJS)

Para: Orquestrador na adoção · Quando ler: ao adotar a pipeline em APIs ou serviços backend com NestJS.

Template especializado para APIs e serviços backend em NestJS com arquitetura modular por domínio, Fastify, Drizzle ORM, Zod nas fronteiras e Vitest com SWC — todos os padrões reavaliáveis na sondagem de adoção.

Componha sempre com `nucleo/` e `templates/ecossistemas/typescript/` (além de `templates/ecossistemas/monorepo-ts/` quando fizer parte de um monorepo).

**Sem TanStack no backend:** bibliotecas TanStack são voltadas a clientes reativos e não fazem parte desta stack.

## Arquivos deste template

- `bibliotecas.md`: matriz de bibliotecas backend (Fastify, Drizzle, Zod, Vitest com SWC) e regras de adoção (`NST-B01` a `NST-B03`).
- `arquitetura.md`: módulos por domínio idiomáticos com árvore visual de referência, encapsulamento, separação de camadas, ciclo de vida NestJS, configuração validada no boot e testes (`NST-01` a `NST-07`).
- `contratos-e-dados.md`: validação HTTP com Zod, reuso de contratos compartilhados, persistência encapsulada, mapeamento seguro de erros e migrações protegidas (`NST-D01` a `NST-D05`).

## Organização idiomática

NestJS utiliza módulos por domínio com sufixos explícitos de papel — nunca a convenção de frontend de uma subpasta por arquivo. A árvore visual completa de referência e a comparação de organização estão diretamente em `arquitetura.md › NST-01` para serem carregadas no projeto destino.

## Pontos para reavaliar na sondagem de adoção

- **Versão do NestJS e integração com Zod:** confirmar na documentação oficial vigente se a versão instalada oferece suporte nativo a Standard Schema ou utiliza `nestjs-zod` (com `createZodDto` e `ZodValidationPipe`), e se exige geração automática de OpenAPI/Swagger a partir dos schemas Zod.
- **Adapter HTTP e ORM:** validar se Fastify e Drizzle ORM atendem ao projeto ou se há requisito específico que justifique Express ou Prisma.
- **Autenticação, filas e observabilidade:** decidir na sondagem a estratégia de autenticação, filas ou cache (como Redis/BullMQ) e logging estruturado.
