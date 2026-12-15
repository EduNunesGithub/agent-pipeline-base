# Stack · Mobile (React Native + Expo)

Para: Orquestrador na adoção · Quando ler: ao adotar a pipeline em aplicativos mobile React Native com Expo.

Template especializado para aplicações mobile em React Native com Expo (New Architecture e Expo Router), Zod e TanStack Query / TanStack Form, respeitando ergonomia, ciclo de vida e desempenho nativos.

Componha sempre com `nucleo/` e `templates/ecossistemas/typescript/` (além de `templates/ecossistemas/monorepo-ts/` quando fizer parte de um monorepo com backend).

## Arquivos deste template

- `bibliotecas.md`: matriz de bibliotecas mobile (com biblioteca de estilização em aberto para sondagem) e regras de adoção (`MOB-B01` a `MOB-B03`).
- `arquitetura.md`: Expo Router fino em `app/`, features e `shared/` com subpastas canônicas e uma unidade por pasta (com árvore visual de referência), hooks de efeito, listas virtualizadas, SafeArea/teclado, configs em TypeScript, segurança local e condicionais inline no JSX (`MOB-01` a `MOB-08`).
- `dados.md`: TanStack Query integrado ao ciclo mobile, fábrica de queries, TanStack Form com Zod e validação de contratos (`MOB-D01` a `MOB-D04`).
- `visual.md`: tokens e escalas visuais, acessibilidade nativa e área tocável com `hitSlop`, estado nunca só por cor, textos e acessibilidade em pt-BR, animações nativas, consistência de estilo e `twMerge` com `prettier-plugin-tailwindcss` quando usar Tailwind (`MOB-V01` a `MOB-V06`).

## Organização idiomática

Rotas do Expo Router vivem em `src/app/` de forma fina. Cada domínio mora em `features/<dominio>/` e o código reutilizável em `shared/`, ambos organizados em subpastas canônicas por papel com uma unidade por pasta (`<unidade>/index.ts(x)` e teste colado) — a árvore visual completa de referência está em `arquitetura.md › MOB-01` para ser carregada diretamente no projeto destino.

## Pontos para reavaliar na sondagem de adoção

- **Estilização (decisão aberta obrigatória na sondagem):** escolher explicitamente entre abordagem nativa tipada (`StyleSheet` com tema ou `react-native-unistyles`) e utilitária (`Uniwind` ou `NativeWind` com `tailwind-merge` e `prettier-plugin-tailwindcss`), registrando a escolha em `bibliotecas.md`, ajustando `MOB-V05` e mantendo `MOB-V06` apenas quando adotar estilização baseada em Tailwind.
- **Suporte nativo de configurações em TypeScript no SDK vigente do Expo:** confirmar se o SDK adotado carrega `metro.config.ts` nativamente e se `babel.config.js` sequer é necessário (em setups padrão modernos do Expo, `babel.config.js` só existe quando há plugins customizados).
- **Offline e persistência:** confirmar se o aplicativo precisa de cache persistido offline ou apenas cache em memória com revalidação de foco e rede.
- **Segurança local:** confirmar uso de armazenamento criptografado do sistema para tokens e segredos, reservando armazenamento local rápido apenas para preferências e cache não sensível.
