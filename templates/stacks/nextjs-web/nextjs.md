# Regras · Next.js (App Router)

Para: Implementadores e Revisor · Quando ler: ao criar ou alterar rotas, Server Components, Server Actions, Route Handlers ou cache no Next.js.

Cobre as garantias arquiteturais do Next.js que linters padrão não garantem sozinhos. O restante segue a documentação oficial vigente da versão instalada (`WEB-B03`).

### NXT-01 · Server Components por padrão e fronteira mínima de cliente

Páginas, layouts e componentes são Server Components por padrão. A marcação de cliente fica isolada no menor componente folha que realmente precisa de interatividade ou APIs do navegador.

- **Como aplicar:**
  - Nunca coloque a diretiva `"use client"` no topo de arquivos de rota ou layout (`page.tsx`, `layout.tsx`).
  - Extraia apenas a parte interativa para um componente cliente dedicado e passe o conteúdo renderizado no servidor por composição (`children` ou props serializáveis).
- **Exceções:**
  - Arquivos especiais que o próprio Next.js exige como componentes cliente (como `error.tsx`).
- **Verificação:** revisão independente e inspeção de build.

> Por quê: marcar o topo da árvore como cliente envia lógica e dependências desnecessárias ao navegador e impede acesso direto a dados no servidor.

```text
Preferir:  page.tsx (Server) ──► InteractiveFilter (Client) + ServerContent (children)
Evitar:    page.tsx ("use client") puxando toda a árvore para o bundle do navegador
```

### NXT-02 · Código exclusivo de servidor marcado explicitamente

Todo módulo que acessa banco de dados, sessão, segredos ou integrações privadas de servidor deve declarar uma barreira de importação que impeça seu uso no cliente.

- **Como aplicar:**
  - Importe o pacote `server-only` no topo de cada módulo restrito ao servidor.
- **Verificação:** falha determinística no build caso qualquer módulo cliente tente importá-lo.

> Por quê: sem essa barreira, um import acidental vindo de um componente cliente pode vazar lógica sensível ou credenciais no bundle do navegador.

### NXT-03 · Primeira leitura de dados no servidor

Dados necessários para a renderização inicial são lidos diretamente no servidor antes da entrega da página. Nunca busque dados iniciais fazendo requisição HTTP para uma rota da própria aplicação nem disparando efeito ao montar no cliente.

- **Como aplicar:**
  - Chame diretamente a camada de acesso a dados ou o cliente de API a partir do Server Component.
  - Crie Route Handlers apenas para consumidores externos (como webhooks e integrações de terceiros) ou quando uma biblioteca exigir um endpoint HTTP próprio.
- **Exceções:**
  - Quando a arquitetura definida na adoção delegar dados autenticados exclusivamente a uma API externa cuja sessão existe apenas no cliente.
- **Verificação:** revisão independente.

> Por quê: elimina cascatas de rede no navegador, evita telas piscando carregamento desnecessário e reduz a superfície pública de endpoints.

### NXT-04 · Cache explícito e invalidação direcionada

Não dependa de cache implícito. Sempre que um dado ou fragmento de interface puder ser reutilizado em cache, opte explicitamente pelos mecanismos documentados na versão instalada do Next.js e invalide de forma direcionada após mutações.

- **Como aplicar:**
  - **Marcação explícita:** use a diretiva `'use cache'` combinada a políticas de duração e marcação (`cacheLife`, `cacheTag`) quando o modo de cache por componente estiver ativo na versão instalada.
  - **Invalidação pós-mutação:** invalide imediatamente por tag ou rota (`revalidateTag`, `revalidatePath`) ao alterar dados persistidos.
  - **Carregamento progressivo:** isole fragmentos dinâmicos lentos sob `<Suspense>` para preservar a entrega rápida do restante da página.
- **Verificação:** testes de mutação e invalidação + revisão independente.

> Por quê: cache implícito produz dados obsoletos difíceis de diagnosticar; cache explícito com invalidação declarada torna o comportamento previsível.

### NXT-05 · Toda entrada de servidor valida dados e autorização internamente

Cada ação de servidor e cada endpoint HTTP da aplicação valida sua entrada com schema e verifica autenticação e autorização dentro da própria função — nunca confiando apenas na proteção da página, do layout ou do middleware.

- **Quando se aplica:**
  - Server Actions;
  - Route Handlers.
- **Como aplicar:**
  - Reutilize o mesmo schema Zod do formulário (`TSK-03`) para validar a entrada.
  - Retorne erros estruturados e seguros sem expor detalhes internos.
- **Verificação:** testes de entrada inválida e acesso não autorizado + revisão independente.

> Por quê: Server Actions e Route Handlers são pontos de entrada públicos invocáveis diretamente fora da tela que os consome.
