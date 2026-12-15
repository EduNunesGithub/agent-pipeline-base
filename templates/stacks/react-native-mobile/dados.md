# Regras de Dados, Formulários e Contratos · Mobile

Para: Implementadores e Revisor · Quando ler: ao trabalhar com consultas remotas, formulários, clientes HTTP ou contratos Zod no aplicativo mobile.

Define como o aplicativo React Native consome dados remotos com TanStack Query, gerencia formulários com TanStack Form e compartilha contratos Zod com o backend.

### MOB-D01 · TanStack Query integrado ao ciclo de vida nativo

Na inicialização do aplicativo, conecte explicitamente o TanStack Query aos eventos nativos de foco do aplicativo e estado de conectividade, pois eventos de navegador não existem no React Native.

- **Como aplicar:**
  - **Foco do aplicativo:** conecte `focusManager` aos eventos de mudança de estado de `AppState`.
  - **Conectividade:** conecte `onlineManager` aos eventos de rede via `expo-network` ou `@react-native-community/netinfo`.
  - Centralize essas integrações e a criação do `QueryClient` no módulo de providers raiz.
  - Nunca copie dados retornados por consultas remotas para estado local duplicado ou store.
- **Verificação:** verificação de reconexão e retorno ao primeiro plano + revisão independente.

> Por quê: sem integrar foco e rede nativos, o TanStack Query não pausa mutações offline nem revalida dados quando o usuário retorna ao aplicativo.

```ts
import { focusManager } from '@tanstack/react-query';
import { AppState, Platform } from 'react-native';

export const registerQueryFocusManager = () =>
  focusManager.setEventListener((handleFocus) => {
    const subscription = AppState.addEventListener('change', (status) => {
      if (Platform.OS !== 'web') {
        handleFocus(status === 'active');
      }
    });

    return () => {
      subscription.remove();
    };
  });
```

### MOB-D02 · Fábricas `queryOptions` e invalidação tipada

Toda consulta remota é definida uma única vez em uma fábrica no módulo de dados do domínio. Leituras, prefetch, invalidações e atualizações otimistas consomem exclusivamente essa fábrica — chaves escritas à mão fora dela são proibidas.

- **Verificação:** checagem de tipos e revisão independente.

> Por quê: chaves manuais desalinhadas deixam telas exibindo dados obsoletos após uma mutação sem produzir erro de compilação.

### MOB-D03 · TanStack Form com Zod como fonte única

Formulários mobile usam TanStack Form validando diretamente contra o schema Zod (via suporte nativo a Standard Schema), mantendo validação, submissão e mensagens de erro desacoplados da marcação visual dos campos.

- **Como aplicar:**
  - Em monorepos com backend, reutilize diretamente o schema do pacote de contratos compartilhados (`packages/contracts`) ou derive dele sem duplicar regras no mobile.
- **Verificação:** testes de formulário, checagem de tipos e revisão independente.

> Por quê: TanStack Form é headless e roda nativamente no React Native sem dependências DOM, mantendo paridade exata com a validação da API.

### MOB-D04 · Validação de respostas da API com Zod na fronteira cliente

Todo cliente HTTP do mobile valida as respostas da API contra o schema Zod do contrato correspondente antes de entregá-las à interface ou ao cache do TanStack Query.

- **Como aplicar:**
  - Em monorepos, importe os schemas de resposta do pacote compartilhado (`packages/contracts`).
  - Converta falhas HTTP em erros tipados de domínio para exibir mensagens claras em português do Brasil sem vazar detalhes técnicos crus.
- **Verificação:** testes unitários do cliente HTTP com payloads válidos e inválidos + revisão independente.

> Por quê: aplicativos mobile permanecem instalados em versões antigas por semanas; validar respostas na fronteira evita crashes silenciosos quando a API evolui.
