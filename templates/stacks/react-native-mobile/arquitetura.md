# Regras de Arquitetura · Mobile (React Native + Expo)

Para: Implementadores e Revisor · Quando ler: toda alteração em rotas, telas, componentes, hooks, listas, configs ou segurança local do aplicativo mobile.

Define organização idiomática, ciclo de vida mobile, desempenho de listas, tratamento de plataforma e segurança local em aplicativos Expo e React Native.

### MOB-01 · Rotas finas no Expo Router, domínio em features e uma unidade por pasta

Arquivos dentro da pasta de rotas do Expo Router apenas declaram navegação, layouts e validação de parâmetros, delegando a renderização às telas de cada domínio. Fora da camada de rotas, todo código autoral organiza-se por papel em subpastas canônicas e segue a regra de uma unidade por pasta com teste colado.

- **Como aplicar:**
  - **Camada de rotas (`src/app/`):** mantenha exclusivamente arquivos de rota e layout do Expo Router, sem regra de negócio nem componentes reutilizáveis.
  - **Camada de domínio (`src/features/<dominio>/`):** crie apenas as subpastas canônicas que o domínio realmente usar:
    - `screens/`: telas finas montadas pelas rotas de `src/app/`.
    - `components/`: componentes visuais exclusivos do domínio.
    - `hooks/`: hooks customizados do domínio (efeitos, assinaturas nativas, queries/mutations e estado coordenado).
    - `contexts/`: contextos React exclusivos do domínio, cada um encapsulando `createContext` (privado), o `<Nome>Provider` e o hook fino de acesso (`use<Nome>`).
    - `domain/`: lógica pura testável sem renderizar (regras de negócio, cálculos, validações, formatações e schemas locais).
    - `data/`: acesso a dados do domínio (fábricas `queryOptions`, clientes HTTP e storage local).
  - **Camada compartilhada (`src/shared/`):** promova código para `shared/` apenas a partir do segundo uso real entre domínios ou para infraestrutura global do aplicativo, usando exclusivamente subpastas canônicas por papel:
    - `ui/`: primitivos e componentes base de interface (design system).
    - `hooks/`: hooks compartilhados ou globais do aplicativo (nunca deixe hooks dentro de `theme/`, `utils/` ou `lib/`).
    - `contexts/`: contextos globais e composição de providers raiz (como `app-providers/`).
    - `utils/`: funções puras utilitárias sem I/O (formatação, datas e helpers genéricos).
    - `lib/`: clientes, adaptadores e configurações de bibliotecas ou infraestrutura externa (HTTP, storage, `QueryClient`).
    - `theme/`: tokens, fontes e constantes estáticas de tema (sem hooks).
    - `schemas/`: schemas Zod reutilizados entre múltiplos domínios do aplicativo fora de `@repo/contracts`.
    - `env/`: leitura e validação centralizada de variáveis de ambiente (`U-03`).
  - **Uma unidade por pasta e um componente por arquivo:**
    - Dentro das subpastas canônicas, cada unidade autoral mora em pasta própria (`<unidade>/`), sem arquivos soltos diretamente na pasta agrupadora.
    - Arquivos permitidos na pasta da unidade: `index.tsx` (quando houver JSX) ou `index.ts` e o teste colado (`index.test.tsx` ou `index.test.ts`).
    - Cada arquivo de interface define no máximo um componente React exportado.
    - Subcomponentes exclusivos de um único componente nascem em subpasta aninhada do pai (`<componente>/<subcomponente>/index.tsx`) e só sobem para `components/` ou `shared/ui/` no segundo uso real.
- **Exceções:**
  - Arquivos cujo nome e local são impostos pelo framework ou ferramenta (rotas em `src/app/`, arquivos de tema global e configurações na raiz).
  - Variantes de plataforma da mesma unidade (`index.ios.tsx` e `index.android.tsx`, conforme `MOB-04`).
  - Recursos estáticos de dados (como JSON embutido) e dublês/fixtures auxiliares de teste em `testing/`.
- **Verificação:** revisão independente.

> Por quê: o Expo Router trata todo arquivo em `app/` como rota; combinar features por domínio com pastas canônicas por papel e uma unidade por pasta impede que agentes espalhem hooks, contextos e utilitários em locais arbitrários e mantém implementação, subcomponentes e testes sempre coesos.

```text
apps/mobile/
├── app.config.ts                        # Configuração tipada do Expo
├── metro.config.ts                      # Quando suportado pelo SDK adotado
└── src/
    ├── app/                             # Apenas rotas e layouts do Expo Router (`_layout.tsx`, `(tabs)/`)
    ├── features/
    │   └── billing/
    │       ├── screens/
    │       │   └── invoice-screen/
    │       │       ├── index.tsx
    │       │       └── index.test.tsx
    │       ├── components/
    │       │   └── plan-card/
    │       │       ├── index.tsx
    │       │       ├── index.test.tsx
    │       │       └── price-badge/     # Subcomponente exclusivo do pai
    │       │           ├── index.tsx
    │       │           └── index.test.tsx
    │       ├── hooks/
    │       │   └── use-invoice-sync/
    │       │       ├── index.ts
    │       │       └── index.test.ts
    │       ├── contexts/
    │       │   └── billing-draft/       # createContext privado + Provider + useBillingDraft
    │       │       ├── index.tsx
    │       │       └── index.test.tsx
    │       ├── domain/
    │       │   └── calculate-total/
    │       │       ├── index.ts
    │       │       └── index.test.ts
    │       └── data/
    │           └── invoice-queries/
    │               └── index.ts
    └── shared/                          # Apenas 2+ consumidores ou infra global
        ├── ui/                          # Design system (`button/index.tsx`, ...)
        ├── hooks/                       # Hooks globais (`use-app-fonts/index.ts`, ...)
        ├── contexts/                    # Providers globais (`app-providers/index.tsx`, ...)
        ├── utils/                       # Funções puras sem I/O (`format-number/index.ts`, ...)
        ├── lib/                         # Clientes e adaptadores (`http-client/index.ts`, ...)
        ├── theme/                       # Tokens e fontes estáticas (`fonts/index.ts`, ...)
        ├── schemas/                     # Schemas Zod compartilhados no app
        └── env/                         # Validação de variáveis de ambiente
```

### MOB-02 · Lógica fora das telas e efeitos nativos em hooks próprios

Telas e componentes visuais apenas compõem interface e conectam eventos. Toda regra de negócio sai para funções puras testáveis sem renderizar, e todo efeito de ciclo de vida, assinatura nativa ou estado coordenado mora em um hook nomeado próprio.

- **Quando se aplica:**
  - **Vai para `domain/`:** regras de negócio, cálculos, transformações e formatações não triviais.
  - **Vai para `hooks/`:** efeitos colaterais (`useEffect`, `useLayoutEffect`), máquinas de estado (`useReducer`) e assinaturas de eventos do sistema (`AppState`, conectividade, teclado e deep links).
- **Exceções:**
  - Expressões simples sobre dados prontos e estado local trivial (`useState`) exclusivo de um único componente.
- **Verificação:** testes unitários da lógica pura e revisão independente.

> Por quê: listeners nativos e lógica soltos em telas provocam vazamentos de assinatura, re-renderizações custosas em aparelhos reais e dificuldade para testar.

### MOB-03 · Listas dinâmicas sempre virtualizadas

Coleções dinâmicas ou de tamanho potencialmente variável usam exclusivamente componentes de lista virtualizada com chaves estáveis — nunca contêineres de rolagem simples iterando elementos em memória.

- **Como aplicar:**
  - **Preferir:** listas virtualizadas (`FlashList`, `LegendList` ou `FlatList` tipado).
  - **Evitar:** `ScrollView` com `.map()` para listas dinâmicas.
- **Exceções:**
  - Listas curtas e estritamente finitas (como poucas opções fixas de menu ou formulário).
- **Verificação:** revisão independente.

> Por quê: renderizar toda a lista de uma vez em um `ScrollView` consome memória nativa em excesso e derruba a fluidez em aparelhos intermediários.

### MOB-04 · Áreas seguras, teclado e diferenças entre iOS e Android tratados explicitamente

Toda tela respeita áreas seguras do dispositivo, comportamento de teclado em formulários e particularidades reais entre iOS e Android — nunca assumindo alturas fixas mágicas para barras do sistema.

- **Como aplicar:**
  - Utilize áreas seguras via `react-native-safe-area-context` e controle de teclado adequado em telas com entrada de texto.
  - Quando a diferença entre plataformas for extensa, separe a implementação em arquivos específicos de plataforma (`.ios.tsx` e `.android.tsx`) em vez de empilhar condicionais complexas.
- **Verificação:** validação de QA em iOS e Android (ou parecer `Parcial.` / pendência quando o ambiente não dispuser de emulador) e revisão independente.

> Por quê: dimensões fixas quebram em dispositivos com entalhes, barras gestuais do Android ou teclados com sugestões.

### MOB-05 · Configurações em TypeScript respeitando exceções reais do Expo

Use arquivos de configuração em TypeScript sempre que o SDK adotado oferecer suporte nativo, removendo arquivos JavaScript concorrentes que mascarariam a versão tipada.

- **Como aplicar:**
  - **Configurações em TypeScript:**
    - `app.config.ts` (adicionando o loader oficial documentado pelo Expo, como `import 'tsx/cjs'`, caso importe módulos TypeScript internos do monorepo);
    - `metro.config.ts` (nas versões do SDK com suporte nativo — remova qualquer `metro.config.js` existente, pois `.js` tem prioridade sobre `.ts`).
  - **Exceção real do Babel:** só crie `babel.config.js` quando o projeto usar plugins customizados que realmente exijam configuração própria.
- **Verificação:** inicialização do Expo/Metro e revisão independente.

> Por quê: evita que um arquivo `.js` antigo anule silenciosamente o `.ts` e elimina arquivos de configuração desnecessários quando o preset padrão do Expo já atende.

### MOB-06 · Segredos exclusivamente em armazenamento criptografado do sistema

Credenciais e dados sensíveis do usuário nunca são gravados em armazenamento local plano nem expostos em logs.

- **Como aplicar:**
  - **Armazenamento seguro (`expo-secure-store`):** tokens de acesso, refresh tokens, chaves privadas e dados sensíveis.
  - **Armazenamento rápido (`react-native-mmkv`):** apenas preferências de interface e cache não sensível.
- **Verificação:** revisão independente de segurança.

> Por quê: armazenamento plano pode ser extraído em backups ou dispositivos comprometidos.

### MOB-07 · Deep links, parâmetros de rota e storage local validados com Zod

Todo dado recebido por canais externos do dispositivo ou recuperado do armazenamento local é validado com Zod antes de entrar no estado do aplicativo.

- **Quando se aplica:**
  - Deep links e URLs recebidas de fora do aplicativo;
  - Parâmetros de navegação (`useLocalSearchParams`);
  - Payloads de notificações push e registros lidos do armazenamento local.
- **Verificação:** testes com entradas malformadas e revisão independente.

> Por quê: links externos e dados persistidos por versões antigas do aplicativo são fronteiras não confiáveis e causam crashes após atualizações.

### MOB-08 · Condicionais e marcação visual inline no JSX

Mantenha verificações condicionais de exibição e blocos de marcação diretamente inline no JSX onde produzem efeito, em vez de espalhar variáveis locais de fragmentos JSX, funções auxiliares de renderização ou flags descartáveis antes do `return`.

- **Como aplicar:**
  - **Preferir:**
    - renderização condicional inline com ternário explícito (`cond ? <Elemento /> : null`) no ponto exato de uso;
    - extração para subcomponente próprio em subpasta aninhada (`<componente>/<subcomponente>/index.tsx`, conforme `MOB-01`) quando a ramificação visual crescer, exigir `switch` entre múltiplos estados ou produzir ternários aninhados.
  - **Evitar:**
    - variáveis locais guardando marcação JSX para uso pontual antes do `return` (como `const footer = <Button ... />` ou `const iconNode = ...`);
    - funções internas de renderização dentro do componente (como `renderStatus()` ou `renderHeader()`);
    - flags booleanas ou ternários de visualização usados uma única vez antes do `return` apenas para renomear uma condição simples;
    - curto-circuito com valores não booleanos no JSX (`count && <Text />` ou `subtitle && <Text />`), pois renderizar `0` ou texto cru fora de `<Text>` causa erro em tempo de execução no React Native.
- **Exceções:**
  - Retornos antecipados de guarda no topo do componente (como redirecionamento ou estado vazio/carregamento da tela inteira).
  - Condição composta ou valor derivado reutilizado em múltiplos pontos do mesmo componente (por exemplo, `isSelected` aplicado em acessibilidade, ícone e estilo), quando repetir a expressão prejudicaria a leitura.
- **Verificação:** revisão independente.

> Por quê: manter cada condição colada ao elemento que ela controla permite entender de imediato por que um trecho aparece, muda ou desaparece sem saltar entre variáveis soltas no topo do componente.
