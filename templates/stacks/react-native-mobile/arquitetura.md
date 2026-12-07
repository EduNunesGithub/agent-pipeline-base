# Regras de Arquitetura · Mobile (React Native + Expo)

Define organização idiomática, ciclo de vida mobile, desempenho de listas, tratamento de plataforma e segurança local em aplicativos Expo e React Native.

---

### MOB-01 · Rotas finas no Expo Router, domínio em features e uma pasta por componente

Arquivos dentro da pasta de rotas do Expo Router apenas declaram navegação, layouts e validação de parâmetros, delegando a renderização às telas de cada domínio. Componentes visuais seguem uma pasta dedicada por componente com teste colado.

- **Como aplicar:**
  - **Camada de rotas (`src/app/`):** mantenha exclusivamente arquivos de rota e layout do Expo Router, sem regra de negócio nem componentes reutilizáveis.
  - **Camada de domínio (`src/features/<dominio>/`):** separe claramente telas (`screens/`), componentes (`components/`), hooks (`hooks/`) e lógica pura (`domain/`).
  - **Convenção de `components/`:** cada componente mora em pasta própria (`<componente>/index.tsx` e `<componente>/index.test.tsx`), com subcomponentes exclusivos aninhados em subpastas do pai.
  - **Camada compartilhada (`src/shared/`):** promova código para `shared/` apenas a partir do segundo uso real entre domínios.
- **Verificação:** revisão independente.

> **Por quê:** o Expo Router trata todo arquivo dentro de `app/` como rota; manter pastas dedicadas por componente preserva descoberta clara e testes sempre colados à interface.

```text
apps/mobile/
├── app.config.ts                        # Configuração tipada do Expo
├── metro.config.ts                      # Quando suportado pelo SDK adotado
└── src/
    ├── app/                             # Apenas rotas e layouts do Expo Router (`_layout.tsx`, `(tabs)/`)
    ├── features/
    │   └── billing/
    │       ├── screens/                 # Telas finas montadas pelas rotas
    │       │   ├── invoice-screen.tsx
    │       │   └── invoice-screen.test.tsx
    │       ├── components/              # Uma pasta por componente + teste colado
    │       │   └── plan-card/
    │       │       ├── index.tsx
    │       │       ├── index.test.tsx
    │       │       └── price-badge/
    │       │           └── index.tsx
    │       ├── hooks/                   # Efeitos, assinaturas nativas e queries/mutations
    │       └── domain/                  # Lógica pura testável sem renderizar
    └── shared/                          # Apenas o que tem 2+ consumidores (ui, api, theme, storage, env)
```

---

### MOB-02 · Lógica fora das telas e efeitos nativos em hooks próprios

Telas e componentes visuais apenas compõem interface e conectam eventos. Toda regra de negócio sai para funções puras testáveis sem renderizar, e todo efeito de ciclo de vida, assinatura nativa ou estado coordenado mora em um hook nomeado próprio.

- **Quando se aplica:**
  - **Vai para `domain/`:** regras de negócio, cálculos, transformações e formatações não triviais.
  - **Vai para `hooks/`:** efeitos colaterais (`useEffect`, `useLayoutEffect`), máquinas de estado (`useReducer`) e assinaturas de eventos do sistema (`AppState`, conectividade, teclado e deep links).
- **Exceções:**
  - Expressões simples sobre dados prontos e estado local trivial (`useState`) exclusivo de um único componente.
- **Verificação:** testes unitários da lógica pura e revisão independente.

> **Por quê:** listeners nativos e lógica soltos em telas provocam vazamentos de assinatura, re-renderizações custosas em aparelhos reais e dificuldade para testar.

---

### MOB-03 · Listas dinâmicas sempre virtualizadas

Coleções dinâmicas ou de tamanho potencialmente variável usam exclusivamente componentes de lista virtualizada com chaves estáveis — nunca contêineres de rolagem simples iterando elementos em memória.

- **Como aplicar:**
  - **Preferir:** listas virtualizadas (`FlashList`, `LegendList` ou `FlatList` tipado).
  - **Evitar:** `ScrollView` com `.map()` para listas dinâmicas.
- **Exceções:**
  - Listas curtas e estritamente finitas (como poucas opções fixas de menu ou formulário).
- **Verificação:** revisão independente.

> **Por quê:** renderizar toda a lista de uma vez em um `ScrollView` consome memória nativa em excesso e derruba a fluidez em aparelhos intermediários.

---

### MOB-04 · Áreas seguras, teclado e diferenças entre iOS e Android tratados explicitamente

Toda tela respeita áreas seguras do dispositivo, comportamento de teclado em formulários e particularidades reais entre iOS e Android — nunca assumindo alturas fixas mágicas para barras do sistema.

- **Como aplicar:**
  - Utilize áreas seguras via `react-native-safe-area-context` e controle de teclado adequado em telas com entrada de texto.
  - Quando a diferença entre plataformas for extensa, separe a implementação em arquivos específicos de plataforma (`.ios.tsx` e `.android.tsx`) em vez de empilhar condicionais complexas.
- **Verificação:** validação em iOS e Android (ou declaração de pendência visual quando o terminal não tiver emulador) e revisão independente.

> **Por quê:** dimensões fixas quebram em dispositivos com entalhes, barras gestuais do Android ou teclados com sugestões.

---

### MOB-05 · Configurações em TypeScript respeitando exceções reais do Expo

Use arquivos de configuração em TypeScript sempre que o SDK adotado oferecer suporte nativo, removendo arquivos JavaScript concorrentes que mascarariam a versão tipada.

- **Como aplicar:**
  - **Configurações em TypeScript:**
    - `app.config.ts` (adicionando o loader oficial documentado pelo Expo, como `import 'tsx/cjs'`, caso importe módulos TypeScript internos do monorepo);
    - `metro.config.ts` (nas versões do SDK com suporte nativo — remova qualquer `metro.config.js` existente, pois `.js` tem prioridade sobre `.ts`).
  - **Exceção real do Babel:** só crie `babel.config.js` quando o projeto usar plugins customizados que realmente exijam configuração própria.
- **Verificação:** inicialização do Expo/Metro e revisão independente.

> **Por quê:** evita que um arquivo `.js` antigo anule silenciosamente o `.ts` e elimina arquivos de configuração desnecessários quando o preset padrão do Expo já atende.

---

### MOB-06 · Segredos exclusivamente em armazenamento criptografado do sistema

Credenciais e dados sensíveis do usuário nunca são gravados em armazenamento local plano nem expostos em logs.

- **Como aplicar:**
  - **Armazenamento seguro (`expo-secure-store`):** tokens de acesso, refresh tokens, chaves privadas e dados sensíveis.
  - **Armazenamento rápido (`react-native-mmkv`):** apenas preferências de interface e cache não sensível.
- **Verificação:** revisão independente de segurança.

> **Por quê:** armazenamento plano pode ser extraído em backups ou dispositivos comprometidos.

---

### MOB-07 · Deep links, parâmetros de rota e storage local validados com Zod

Todo dado recebido por canais externos do dispositivo ou recuperado do armazenamento local é validado com Zod antes de entrar no estado do aplicativo.

- **Quando se aplica:**
  - Deep links e URLs recebidas de fora do aplicativo;
  - Parâmetros de navegação (`useLocalSearchParams`);
  - Payloads de notificações push e registros lidos do armazenamento local.
- **Verificação:** testes com entradas malformadas e revisão independente.

> **Por quê:** links externos e dados persistidos por versões antigas do aplicativo são fronteiras não confiáveis e causam crashes após atualizações.
