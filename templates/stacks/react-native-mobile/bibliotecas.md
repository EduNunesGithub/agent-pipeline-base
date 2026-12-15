# Bibliotecas · Mobile (React Native + Expo)

Para: Orquestrador, Implementadores e Revisor · Quando ler: ao escolher, instalar ou revisar dependências do aplicativo mobile.

Matriz de referência para aplicativos mobile. Reavalie contra a versão vigente do Expo SDK e do React Native na sondagem — nunca force bibliotecas Web dependentes de DOM em ambiente nativo.

| Necessidade | Bibliotecas preferenciais |
| :--- | :--- |
| Aplicação e navegação | Expo (New Architecture), React Native, Expo Router e TypeScript |
| Estilização | Definir na sondagem: `StyleSheet` tipado / `react-native-unistyles` ou `Uniwind` / `NativeWind` com `tailwind-merge` |
| Animações e gestos | `react-native-reanimated` e `react-native-gesture-handler` |
| Listas performáticas | `@shopify/flash-list` (ou `@legendapp/list`, conforme benchmark e SDK vigente) |
| Ícones | `lucide-react-native` (ou biblioteca vetorial acordada na sondagem) |
| Formulários e validação | TanStack Form (`@tanstack/react-form`) e Zod |
| Dados remotos e cache | TanStack Query (`@tanstack/react-query`) |
| Estado global leve (sob demanda) | TanStack Store (ou Context fino quando trivial) |
| Conectividade e ciclo de vida | `expo-network` (ou `@react-native-community/netinfo`) e `AppState` nativo |
| Armazenamento seguro e local | `expo-secure-store` (tokens/segredos) e `react-native-mmkv` (preferências/cache não sensível) |
| Áreas seguras e teclado | `react-native-safe-area-context` e `react-native-keyboard-controller` |
| Qualidade estática | ESLint, Perfectionist, Prettier (com `prettier-plugin-tailwindcss` quando usar Tailwind) e Knip |
| Testes | Vitest / Jest (conforme suporte vigente do Expo) com React Native Testing Library; Maestro (E2E mobile, sob demanda) |

### MOB-B01 · Uma biblioteca por necessidade e zero dependências DOM

Cada necessidade usa exclusivamente a biblioteca definida na tabela acordada do projeto. É proibido importar bibliotecas dependentes de navegador ou DOM no código mobile.

- **Como aplicar:**
  - Priorize módulos oficiais compatíveis com o Expo SDK e com a New Architecture (JSI, Fabric e TurboModules) antes de adotar módulos nativos legados.
  - Exemplos de bibliotecas Web proibidas no mobile: Base UI Web, Motion Web e `lucide-react` Web.
- **Exceções:**
  - Dependência fora da tabela exige aprovação prévia do humano (`AGENTS.md › Leis invioláveis`, item 3).
- **Verificação:** manifesto de dependências, build nativo/Metro e revisão independente.

> Por quê: dependências com código DOM ou incompatíveis com a New Architecture quebram o bundler Metro ou falham em tempo de execução no dispositivo.

### MOB-B02 · Instalar apenas sob demanda real

Instale uma biblioteca da tabela apenas quando o escopo de uma tarefa realmente precisar dela.

- **Verificação:** Knip e manifesto de dependências.

> Por quê: cada módulo nativo no mobile impacta diretamente o tamanho do binário, o tempo de build nativo e a compatibilidade entre iOS e Android.

### MOB-B03 · Instalação alinhada ao Expo SDK adotado

Instale dependências nativas respeitando estritamente a matriz de compatibilidade do Expo SDK vigente e consulte a documentação oficial da versão instalada antes de configurar plugins nativos.

- **Como aplicar:**
  - Utilize o instalador do Expo (`expo install`) para pacotes gerenciados pelo ecossistema Expo e configure plugins nativos em `app.config.ts`.
- **Verificação:** diagnóstico do Expo (como `expo-doctor`, quando disponível) e checagens completas.

> Por quê: incompatibilidades sutis de versão entre módulos nativos causam falhas em tempo de execução no Android ou iOS que não aparecem na checagem de tipos.
