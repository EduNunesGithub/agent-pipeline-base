# Regras de Interface, Tokens e Acessibilidade · Mobile

Para: Implementadores e Revisor · Quando ler: ao criar ou alterar componentes visuais, temas, estilos, animações ou acessibilidade no aplicativo mobile.

Define princípios visuais e de acessibilidade nativos para React Native, independentes da biblioteca de estilização escolhida na sondagem.

### MOB-V01 · Tokens de tema e escalas visuais fechadas

Cores, tipografia, raios, sombras e espaçamentos vêm exclusivamente dos tokens do tema — nunca de valores crus espalhados pelos componentes.

- **Como aplicar:**
  - **Espaçamentos e raios:** múltiplos de `4px`.
  - **Opacidades:** múltiplos de `10%` (`0.1`).
  - **Durações e atrasos de animação:** múltiplos de `250ms` (`0.25s`, incluindo `0`).
- **Exceções:**
  - Linha fina técnica (`StyleSheet.hairlineWidth` ou `1px`), declarada nas escolhas da entrega.
- **Verificação:** revisão independente.

> Por quê: mantém consistência visual entre telas, facilita tema claro/escuro e elimina números mágicos espalhados pelo código.

### MOB-V02 · Acessibilidade nativa obrigatória e área tocável adequada

Todo controle interativo e elemento relevante declara propriedades nativas de acessibilidade, respeita área mínima de toque e acompanha o escalonamento dinâmico de fonte do sistema.

- **Como aplicar:**
  - Propriedades nativas esperadas conforme o papel do elemento: `accessibilityRole`, `accessibilityLabel`, `accessibilityState` e `accessibilityHint` (quando agregar contexto real), em português do Brasil (`TS-07` e `MOB-V04`).
  - Garanta área mínima tocável equivalente a `44x44pt`.
- **Área tocável maior que o visual:**
  - O tamanho visual do controle segue o design, mesmo abaixo de `44pt` (como controles de `40pt`). Nunca aumente o visual só para atingir a área mínima.
  - Complete a diferença com `hitSlop`, sem alterar layout nem espaçamentos do design.
  - No Android, o toque fora dos limites do pai não chega ao filho: a área expandida precisa caber dentro do contêiner pai.
- **Verificação:** testes com Testing Library consultando por role/label e revisão independente.

> Por quê: garante usabilidade real com VoiceOver e TalkBack e ergonomia de toque sem distorcer as proporções do design.

### MOB-V03 · Estado nunca comunicado apenas por cor

Estados visuais da interface sempre combinam cor com outro sinal perceptível (como ícone, rótulo, marcador, borda ou peso tipográfico).

- **Quando se aplica:**
  - Estados como selecionado, ativo, desabilitado, erro, sucesso e alerta.
- **Verificação:** revisão independente.

> Por quê: pessoas com daltonismo ou usando o aparelho sob luz solar forte precisam distinguir estados com segurança.

### MOB-V04 · Texto exibido ao usuário, alertas nativos e acessibilidade em pt-BR

Todo texto visível ou lido por tecnologias assistivas no aplicativo mobile é escrito em português do Brasil natural e direto, alinhado a `TS-07`.

- **Quando se aplica:**
  - Rótulos, botões, mensagens de validação, estados vazios, erros, alertas nativos e descrições de acessibilidade (`accessibilityLabel` e `accessibilityHint`).
- **Verificação:** revisão independente.

> Por quê: assegura comunicação natural e coerente no aplicativo e em leitores de tela nativos mesmo com identificadores de código em inglês.

### MOB-V05 · Consistência na estilização escolhida e animações na UI thread

Siga exclusivamente a biblioteca de estilização definida na sondagem de adoção (`MOB-B01`), sem misturar estilos inline avulsos fora do padrão acordado. Para animações e gestos interativos, utilize recursos nativos na UI thread respeitando movimento reduzido.

- **Como aplicar:**
  - Prefira `gap` no layout flexbox para separar elementos irmãos em vez de margens assimétricas repetidas.
  - Construa animações e gestos com `react-native-reanimated` e `react-native-gesture-handler`, respeitando a preferência do sistema por movimento reduzido (`useReducedMotion`).
- **Verificação:** validação de QA em emulador/dispositivo (quando disponível) e revisão independente.

> Por quê: misturar estratégias de estilo fragmenta o design system, e animações na UI thread garantem fluidez nativa sem travar a thread JavaScript.

### MOB-V06 · Classes Tailwind inline compostas com `twMerge`

Em projetos que adotam estilização baseada em Tailwind (`Uniwind` ou `NativeWind`), mantenha as classes utilitárias inline no próprio elemento seguindo a ordem oficial do Tailwind e combine classes condicionais ou recebidas por prop exclusivamente com `tailwind-merge` (`twMerge`).

- **Quando se aplica:**
  - Todo componente estilizado com `className` em projetos mobile que adotam `Uniwind` ou `NativeWind`.
  - Remova esta regra durante a sondagem se o projeto optar por `StyleSheet` tipado ou `react-native-unistyles`.
- **Como aplicar:**
  - **Preferir:** `twMerge` inline no `className`, sempre com nomes completos de classe nos ramos condicionais.
  - **Evitar:**
    - constantes ou mapas de classes Tailwind declarados antes do componente e variáveis locais intermediárias de `className` antes do `return`;
    - concatenação manual com template literals, operador `+` ou `.join()`;
    - montagem dinâmica de nomes parciais de classe (como `` `bg-${color}` ``), que impede o scanner estático do Tailwind/Uniwind de gerar o estilo em tempo de build.
  - **Tokens customizados no tema:** quando o tema em CSS da versão instalada do Tailwind declarar tokens fora das escalas padrão, centralize uma instância configurada com `extendTailwindMerge` em `src/shared/utils/` para garantir resolução real de conflitos entre esses tokens.
  - **Ordenação automática (`prettier-plugin-tailwindcss`):** configure o plugin no Prettier conforme a documentação oficial vigente da versão instalada do Tailwind — apontando `tailwindStylesheet` para o CSS global do tema (quando baseado em CSS), registrando `twMerge` (ou o wrapper em `src/shared/utils/`) em `tailwindFunctions` e listando em `tailwindAttributes` os atributos `*ClassName` customizados da biblioteca (como `contentContainerClassName`).
- **Exceções:**
  - Quando um primitivo de design system combinar múltiplas dimensões simultâneas de variantes a ponto de comprometer a leitura inline, avalie com o humano uma estratégia dedicada de variantes (`MOB-B01`) em vez de espalhar constantes soltas.
- **Verificação:** `prettier-plugin-tailwindcss` no Prettier e revisão independente.

> Por quê: `Uniwind` e `NativeWind` não deduplicam classes conflitantes pela ordem na string; manter as classes inline com `twMerge` preserva a localidade visual junto ao elemento, o autocomplete da IDE, a ordenação automática e a precedência previsível de overrides.

```tsx
<Pressable
  className={twMerge(
    'min-h-control-lg flex-row items-center justify-center rounded-lg px-5',
    variant === 'primary' && 'bg-accent active:bg-accent-hover',
    variant === 'secondary' &&
      'border border-border-subtle bg-bg-surface-subtle',
    isDisabled && 'opacity-50',
    className,
  )}
/>
```
