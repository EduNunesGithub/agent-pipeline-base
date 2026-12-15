# Regras · React e Organização de Unidades Web

Para: Implementadores e Revisor · Quando ler: toda alteração em componentes, hooks, contextos, domínio ou utilitários do aplicativo Web.

Define organização idiomática de componentes, extração de lógica e controle rigoroso de estado e efeitos no frontend Web.

### RCT-01 · Uma unidade por pasta e um componente por arquivo

Fora das rotas finas do Next.js em `src/app/`, todo código autoral organiza-se por papel em subpastas canônicas de domínio ou compartilhadas, com cada unidade em pasta própria contendo apenas sua entrada e teste colado, e no máximo um componente React por arquivo.

- **Quando se aplica:**
  - Componentes, hooks, contextos, regras de domínio, queries, Server Actions, utilitários, clientes, schemas e módulos autorais fora das convenções fixas de roteamento do Next.js.
- **Como aplicar:**
  - **Camada de rotas (`src/app/`):** mantenha exclusivamente rotas e arquivos especiais do Next.js (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `route.ts`), compondo componentes e dados dos domínios sem concentrar regra de negócio.
  - **Camada de domínio (`src/features/<dominio>/`):** crie apenas as subpastas canônicas que o domínio realmente usar:
    - `components/`: componentes visuais do domínio (Server e Client Components).
    - `hooks/`: hooks customizados do domínio (efeitos, assinaturas externas, estado coordenado e hooks de cliente).
    - `contexts/`: contextos React exclusivos do domínio, cada um encapsulando `createContext` (privado), o `<Nome>Provider` e o hook fino de acesso (`use<Nome>`).
    - `domain/`: lógica pura testável sem renderizar (regras de negócio, cálculos, formatações, validações e schemas locais).
    - `queries/`: fábricas `queryOptions` (`TSK-02`) e leituras de dados do domínio (marcando com `server-only` o que for exclusivo de servidor, `NXT-02`).
    - `actions/`: Server Actions de mutação do domínio (`NXT-05`), quando a aplicação usar mutações de servidor.
  - **Camada compartilhada (`src/shared/`):** promova código para `shared/` apenas a partir do segundo uso real entre domínios ou para infraestrutura global da aplicação, usando exclusivamente subpastas canônicas por papel:
    - `ui/`: primitivos e componentes base de interface (design system).
    - `hooks/`: hooks compartilhados ou globais de cliente (nunca deixe hooks dentro de `utils/` ou `lib/`).
    - `contexts/`: contextos globais e composição de providers cliente (como `app-providers/`).
    - `utils/`: funções puras utilitárias sem I/O (formatação, datas e helpers genéricos).
    - `lib/`: clientes, adaptadores e integrações de infraestrutura ou bibliotecas (HTTP, `QueryClient`, banco/auth quando full-stack, com `server-only` nos módulos de servidor).
    - `schemas/`: schemas Zod reutilizados entre múltiplos domínios do aplicativo fora de `@repo/contracts`.
    - `env/`: leitura e validação centralizada de variáveis de ambiente (`U-03`).
  - **Uma unidade por pasta e um componente por arquivo:**
    - Dentro das subpastas canônicas, cada unidade autoral mora em pasta própria (`<unidade>/`), sem arquivos soltos diretamente na pasta agrupadora.
    - Arquivos permitidos na pasta da unidade: `index.tsx` (quando houver JSX) ou `index.ts` e o teste colado (`index.test.tsx` ou `index.test.ts`).
    - Cada arquivo de interface define no máximo um componente React exportado.
    - Subcomponentes exclusivos de um único componente nascem em subpasta aninhada do pai (`<componente>/<subcomponente>/index.tsx`) e só sobem para `components/` ou `shared/ui/` no segundo uso real.
- **Exceções:**
  - Arquivos cujo nome e local são impostos pelo framework ou ferramenta (rotas em `src/app/`, estilos globais e configurações na raiz).
  - Recursos estáticos de dados (como JSON embutido) e dublês/fixtures auxiliares de teste em `testing/`.
- **Verificação:** regra de estrutura/lint (quando configurada) e revisão independente.

> Por quê: combinar features por domínio com subpastas canônicas por papel e uma unidade por pasta dá endereço previsível a cada artefato, impede que agentes espalhem hooks, contextos e utilitários em locais arbitrários e mantém implementação, subcomponentes e testes sempre coesos.

```text
src/
├── app/                                 # Apenas rotas e layouts do Next.js (`page.tsx`, `layout.tsx`, `error.tsx`)
├── features/
│   └── billing/
│       ├── components/
│       │   └── invoice-summary/
│       │       ├── index.tsx
│       │       ├── index.test.tsx
│       │       └── invoice-badge/       # Subcomponente exclusivo do pai
│       │           ├── index.tsx
│       │           └── index.test.tsx
│       ├── hooks/
│       │   └── use-invoice-filters/
│       │       ├── index.ts
│       │       └── index.test.ts
│       ├── contexts/
│       │   └── billing-draft/           # createContext privado + Provider + useBillingDraft
│       │       ├── index.tsx
│       │       └── index.test.tsx
│       ├── domain/
│       │   └── format-total/
│       │       ├── index.ts
│       │       └── index.test.ts
│       ├── queries/
│       │   └── invoice-queries/
│       │       └── index.ts
│       └── actions/                     # Quando o app usar Server Actions
│           └── update-invoice/
│               ├── index.ts
│               └── index.test.ts
└── shared/                              # Apenas 2+ consumidores ou infra global
    ├── ui/                              # Design system (`button/index.tsx`, ...)
    ├── hooks/                           # Hooks globais (`use-media-query/index.ts`, ...)
    ├── contexts/                        # Providers globais (`app-providers/index.tsx`, ...)
    ├── utils/                           # Funções puras sem I/O (`format-currency/index.ts`, ...)
    ├── lib/                             # Clientes e adaptadores (`http-client/index.ts`, ...)
    ├── schemas/                         # Schemas Zod compartilhados no app
    └── env/                             # Validação de variáveis de ambiente
```

### RCT-02 · Lógica fora de arquivos de interface

Arquivos de interface apenas compõem marcação e conectam eventos e estados. Toda lógica que pode ser testada sem renderizar a interface deve ser extraída para uma unidade pura própria em `domain/` (ou `shared/utils/` no segundo uso real) com teste unitário.

- **O que deve sair do arquivo de interface:**
  - funções auxiliares que não retornam marcação visual;
  - cálculos com laços, múltiplos ramos condicionais ou variáveis intermediárias;
  - regras de negócio, formatações não triviais e validações de qualquer tamanho.
- **O que pode permanecer no arquivo de interface:**
  - expressões curtas sobre dados já prontos (transformações diretas de lista, filtros simples ou ternários curtos);
  - manipuladores de evento que apenas acionam uma função ou atualizam estado;
  - ramificações puramente visuais de aparência.
- **Verificação:** testes unitários da lógica extraída e revisão independente.

> Por quê: lógica presa em componentes exige renderização para testar, dificulta reuso e oculta o comportamento real da tela.

### RCT-03 · Estado mínimo e fonte única

O estado local do React guarda somente o que não pode ser derivado de dados já disponíveis, não pertence à URL e não é gerenciado pela biblioteca de dados ou formulário adotada.

- **Como aplicar:**
  - Derive valores diretamente durante a renderização em vez de duplicá-los em estado sincronizado manualmente.
  - Estado que precisa sobreviver a recarregamento de página ou compartilhamento de link (filtros, aba ativa, página atual, ordenação) mora na URL.
  - Nunca copie dados retornados por bibliotecas de busca remota ou formulário para estado local duplicado.
- **Verificação:** revisão independente.

> Por quê: cópias sincronizadas manualmente geram renderizações desnecessárias e divergências sutis na interface.

### RCT-04 · Efeitos colaterais e estado coordenado em hooks próprios

Componentes visuais não invocam diretamente hooks de efeito colateral, assinatura externa ou máquina de estado. Cada comportamento desse tipo é encapsulado em um hook nomeado próprio em `hooks/<use-nome>/index.ts` (no domínio ou em `shared/hooks/`, conforme `RCT-01`), expondo ao componente apenas a interface mínima necessária.

- **Quando se aplica:**
  - Hooks proibidos diretamente em componentes visuais:
    - efeitos de ciclo de vida (`useEffect`, `useLayoutEffect`);
    - assinaturas externas (`useSyncExternalStore`);
    - máquinas de estado locais (`useReducer`).
  - Conjuntos de estado e manipuladores que se repetem em dois ou mais componentes.
- **Como aplicar:**
  - Antes de criar um efeito, verifique `RCT-03`: valor derivado e reação direta a ação do usuário não precisam de efeito.
- **Exceções:**
  - Estado simples (`useState`) e manipuladores exclusivos de um único componente podem permanecer nele.
- **Verificação:** regra customizada do ESLint e revisão independente.

> Por quê: efeitos soltos são a principal fonte de bugs de ciclo de vida; encapsulados em hooks nomeados, ganham intenção explícita e podem ser testados isoladamente.

### RCT-05 · Testes unitários colados focados em comportamento observável

Todo teste unitário de unidade Web vive na mesma pasta do arquivo testado (`RCT-01`) e valida obrigatoriamente comportamento observável em vez de detalhes privados de implementação.

- **Como aplicar:**
  - Interaja com componentes pela interface pública e pelos papéis acessíveis (como usuário real), nunca inspecionando estado interno ou chamadas privadas de implementação.
  - Em funções puras de `domain/` e `shared/utils/`, valide contratos de entrada, saída e bordas relevantes.
- **Verificação:** execução da suíte Vitest e revisão independente.

> Por quê: testes focados em comportamento observável sobrevivem a refatorações internas sem falsos negativos e realmente falham quando o comportamento quebra.

### RCT-06 · Condicionais e marcação visual inline no JSX

Mantenha verificações condicionais de exibição e blocos de marcação diretamente inline no JSX onde produzem efeito, em vez de espalhar variáveis locais de fragmentos JSX, funções auxiliares de renderização ou flags descartáveis antes do `return`.

- **Como aplicar:**
  - **Preferir:**
    - renderização condicional inline com ternário explícito (`cond ? <Elemento /> : null`) ou expressão estritamente booleana no ponto exato de uso;
    - extração para subcomponente próprio em subpasta aninhada (`<componente>/<subcomponente>/index.tsx`, conforme `RCT-01`) quando a ramificação visual crescer, exigir `switch` entre múltiplos estados ou produzir ternários aninhados.
  - **Evitar:**
    - variáveis locais guardando marcação JSX para uso pontual antes do `return` (como `const footer = <Button ... />` ou `const iconNode = ...`);
    - funções internas de renderização dentro do componente (como `renderStatus()` ou `renderHeader()`);
    - flags booleanas ou ternários de visualização usados uma única vez antes do `return` apenas para renomear uma condição simples;
    - curto-circuito com valores numéricos no JSX (`count && <Badge />`), que renderizam `"0"` no DOM.
- **Exceções:**
  - Retornos antecipados de guarda no topo do componente (como redirecionamento ou estado vazio/carregamento da página inteira).
  - Condição composta ou valor derivado reutilizado em múltiplos pontos do mesmo componente (por exemplo, `isSelected` aplicado em acessibilidade, ícone e estilo), quando repetir a expressão prejudicaria a leitura.
- **Verificação:** revisão independente.

> Por quê: manter cada condição colada ao elemento que ela controla permite entender de imediato por que um trecho aparece, muda ou desaparece sem saltar entre variáveis soltas no topo do componente.
