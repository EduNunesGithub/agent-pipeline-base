# Regras de Contratos, Validação e Dados · Backend (NestJS)

Para: Implementadores e Revisor · Quando ler: ao lidar com validação HTTP, DTOs/contratos, repositórios Drizzle, mapeamento de erros ou migrações de banco.

Define validação de fronteira com Zod, compartilhamento de contratos em monorepos, persistência segura com Drizzle e tratamento de erros e migrações.

### NST-D01 · Validação obrigatória de toda entrada HTTP com Zod via DI

Toda entrada recebida em rotas HTTP é validada na fronteira com schema Zod, registrando pipes, guards e filtros globais pelo contêiner de injeção de dependência do NestJS.

- **Quando se aplica:**
  - Corpo da requisição (`@Body`), parâmetros de consulta (`@Query`), parâmetros de rota (`@Param`) e cabeçalhos relevantes.
- **Como aplicar:**
  - Utilize o pipe oficial da integração Zod adotada na versão instalada do NestJS (pipe nativo de Standard Schema ou `ZodValidationPipe` de `nestjs-zod`, conforme confirmado na documentação oficial vigente).
  - Registre provedores globais usando tokens de injeção de dependência no `AppModule` (`APP_PIPE`, `APP_GUARD`, `APP_FILTER`) em vez de instanciá-los fora do contêiner em `main.ts`.
- **Verificação:** testes E2E enviando payloads inválidos e campos extras + revisão independente.

> Por quê: registrar globalmente via contêiner garante cobertura uniforme em todas as rotas e fidelidade total nos testes com `TestingModule`.

### NST-D02 · Schemas estritos e fonte única com contratos compartilhados

Schemas Zod de entrada rejeitam propriedades desconhecidas e, em monorepos, vêm diretamente do pacote compartilhado de contratos (`MON-03`) — evitando redefinir DTOs paralelos na API.

- **Como aplicar:**
  - Aplique validação estrita (`.strict()`, ou estratégia equivalente acordada) nos schemas de entrada.
  - Derive variações locais a partir do schema canônico em vez de copiar definições.
  - Nunca retorne diretamente registros crus de tabela do banco na resposta HTTP sem mapear ou filtrar campos sensíveis (como hashes de senha e segredos internos).
- **Verificação:** testes de contrato e resposta HTTP + revisão independente.

> Por quê: rejeitar propriedades inesperadas previne mass assignment, e compartilhar contratos com os clientes evita divergência entre API, mobile e web.

### NST-D03 · Persistência encapsulada em repositórios com Drizzle ORM

Schemas de tabela, conexão e transações ficam concentrados na camada de banco e nos repositórios de cada domínio. Operações compostas que exigem atomicidade rodam explicitamente em transação.

- **Como aplicar:**
  - Envolva mutações multi-tabela ou dependentes entre si em transações explícitas (`db.transaction`).
  - Evite consultas N+1 dentro de laços e aplique paginação explícita em toda listagem potencialmente ilimitada.
  - Derive os tipos de leitura e inserção diretamente das tabelas do Drizzle (`$inferSelect`, `$inferInsert`) sem reescrevê-los manualmente.
- **Exceções:**
  - Se a sondagem escolher Prisma ou outro ORM, mantenha exatamente o mesmo encapsulamento em repositórios e derivação automática de tipos.
- **Verificação:** testes de integração/repositório e revisão independente.

> Por quê: isolar queries em repositórios facilita otimização, garante atomicidade e mantém regras de negócio livres de acoplamento SQL.

### NST-D04 · Erros de domínio mapeados com segurança na fronteira HTTP

Services sinalizam falhas de domínio de forma semântica e um filtro global de exceções converte essas falhas em respostas HTTP consistentes, sem nunca vazar detalhes internos da infraestrutura ao cliente.

- **Mapeamento semântico esperado:**
  - Entrada ou regra de formato inválida: `400` ou `422`
  - Falta de autenticação: `401`
  - Sem permissão para o recurso: `403`
  - Recurso inexistente: `404`
  - Conflito de estado ou unicidade: `409`
  - Erro interno inesperado: `500` com mensagem genérica ao cliente e detalhe registrado apenas no logger estruturado
- **Proibido na resposta HTTP:** stack traces, consultas SQL, códigos crus do banco de dados ou caminhos internos do servidor.
- **Verificação:** testes E2E cobrindo códigos de falha e revisão independente.

> Por quê: respostas de erro previsíveis simplificam o tratamento nos clientes e fecham vazamentos de informação sensível da infraestrutura.

### NST-D05 · Schema de banco e migrações como caminhos protegidos

Schemas de tabelas e migrações de banco de dados entram obrigatoriamente na lista de caminhos protegidos em `ia/fatos.md`.

- **Como aplicar:**
  - Registre os caminhos de schema e migrações (como `src/database/schema/**` e `drizzle/**`) em `ia/fatos.md › Caminhos protegidos`.
  - Nunca edite uma migração já aplicada ou publicada: crie sempre uma nova migração versionada.
  - Alterações destrutivas (remoção de coluna/tabela ou mudança incompatível de tipo) exigem aprovação explícita do humano antes de executar (`AGENTS.md › Leis invioláveis`, item 3).
- **Verificação:** Diff Gate (`ia/protecao.md`) e revisão independente.

> Por quê: migrações incorretas ou destrutivas causam perda irreversível de dados ou quebra em produção sem margem para improviso.
