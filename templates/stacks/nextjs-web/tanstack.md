# Regras · Ecossistema TanStack (Web)

Para: Implementadores e Revisor · Quando ler: ao trabalhar com consultas remotas, formulários, tabelas ou utilitários TanStack no aplicativo Web.

Define onde e como usar bibliotecas TanStack no frontend Web, garantindo ganho técnico real sem forçar bibliotecas onde o React ou o Next.js já resolvem melhor.

### TSK-01 · TanStack Query apenas para dado vivo no cliente

Use TanStack Query somente quando o dado precisa continuar vivo e reagir no cliente após a renderização inicial. Para leituras que acontecem apenas na carga da página, vale `NXT-03`.

- **Quando se aplica:**
  - Atualizações periódicas ou em segundo plano;
  - Invalidação e recarga automática após mutações sem navegação;
  - Paginação incremental, rolagem infinita ou atualizações otimistas.
- **Como aplicar:**
  - **Hidratação sem cascata:** pré-carregue os dados iniciais no Server Component (via prefetch e desidratação) e entregue ao cliente com `<HydrationBoundary>` — nunca busque dados iniciais apenas ao montar.
  - **Isolamento do cliente de cache:** no servidor, instancie um `QueryClient` novo por requisição (nunca em escopo global de módulo); no cliente, inicialize de forma estável no provider raiz.
  - **Fonte única:** nunca copie resultados de consulta para estado local ou store (`RCT-03`).
- **Verificação:** testes de fluxo e revisão independente.

> Por quê: um `QueryClient` compartilhado no servidor vaza dados entre usuários, e usar cache no cliente para dado estático adiciona complexidade sem ganho real.

### TSK-02 · Chaves e opções centralizadas em fábrica dedicada

Cada consulta remota é definida uma única vez em uma fábrica no módulo de queries do domínio. Leituras, prefetch, invalidações e atualizações de cache consomem exclusivamente essa fábrica — chaves escritas à mão fora dela são proibidas.

- **Como aplicar:**
  - Exporte funções construtoras usando `queryOptions` com chaves tipadas e estáveis.
- **Verificação:** checagem de tipos e revisão independente.

> Por quê: chaves repetidas manualmente divergem com facilidade e fazem invalidações falharem em silêncio após mutações.

```ts
import { queryOptions } from '@tanstack/react-query';

export const userQueryOptions = (userId: string) =>
  queryOptions({
    queryFn: () => fetchUser(userId),
    queryKey: ['users', userId],
  });
```

### TSK-03 · TanStack Form com Zod como fonte única cliente-servidor

Formulários interativos usam TanStack Form validando diretamente contra o schema Zod (via suporte nativo a Standard Schema). O schema aplicado no formulário do cliente é exatamente o mesmo aplicado no servidor ou vindo do pacote de contratos compartilhados.

- **Como aplicar:**
  - Mantenha o módulo do schema livre de marcações exclusivas de servidor para que cliente e servidor importem a mesma definição.
- **Exceções:**
  - Campos simples de filtro ou busca sincronizados diretamente na URL sem ciclo de submissão e validação estruturada.
- **Verificação:** testes de formulário, testes de entrada no servidor e revisão independente.

> Por quê: validação no cliente é ergonomia e validação no servidor é garantia de segurança; uma única fonte impede que os dois lados aceitem ou recusem dados diferentes.

### TSK-04 · Demais pacotes TanStack apenas sob demanda real

Adote pacotes complementares do ecossistema TanStack apenas quando houver complexidade concreta que justifique seu uso.

- **Quando adotar cada pacote:**
  - **TanStack Table:** tabelas ricas com ordenação, filtros, paginação ou controle de colunas (mantendo a lógica headless desacoplada da marcação visual e movendo paginação/filtros para o servidor em grandes volumes).
  - **TanStack Virtual:** listas extensas que exigem virtualização de janela no navegador.
  - **TanStack Store / TanStack Pacer:** estado global reativo complexo ou controle fino de fila, debounce e throttle quando recursos nativos do React não bastarem.
- **Verificação:** revisão independente (`WEB-B02`).

> Por quê: evita superengenharia em tabelas simples ou estados locais triviais que o React resolve nativamente.
