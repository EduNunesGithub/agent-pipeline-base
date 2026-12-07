# Regras de Interface, Tokens e Acessibilidade · Mobile

Define princípios visuais e de acessibilidade nativos para React Native, independentes da biblioteca de estilização escolhida na sondagem.

---

### MOB-V01 · Tokens de tema e escalas visuais fechadas

Cores, tipografia, raios, sombras e espaçamentos vêm exclusivamente dos tokens do tema — nunca de valores crus espalhados pelos componentes.

- **Como aplicar:**
  - **Espaçamentos e raios:** múltiplos de `4px`.
  - **Opacidades:** múltiplos de `10%` (`0.1`).
  - **Durações e atrasos de animação:** múltiplos de `250ms` (`0.25s`, incluindo `0`).
- **Exceções:**
  - Linha fina técnica (`StyleSheet.hairlineWidth` ou `1px`), declarada nas escolhas da entrega.
- **Verificação:** revisão independente.

> **Por quê:** mantém consistência visual entre telas, facilita tema claro/escuro e elimina números mágicos espalhados pelo código.

---

### MOB-V02 · Acessibilidade nativa obrigatória e área tocável adequada

Todo controle interativo e elemento relevante declara propriedades nativas de acessibilidade, respeita área mínima de toque e acompanha o escalonamento dinâmico de fonte do sistema.

- **Como aplicar:**
  - Propriedades nativas esperadas conforme o papel do elemento: `accessibilityRole`, `accessibilityLabel`, `accessibilityState` e `accessibilityHint` (quando agregar contexto real).
  - Garanta área mínima tocável equivalente a `44x44pt` (usando dimensões reais ou `hitSlop`).
- **Verificação:** testes com Testing Library consultando por role/label e revisão independente.

> **Por quê:** garante usabilidade real com VoiceOver e TalkBack e evita controles pequenos difíceis de acionar com o toque.

---

### MOB-V03 · Estado nunca comunicado apenas por cor

Estados visuais da interface sempre combinam cor com outro sinal perceptível (como ícone, rótulo, marcador, borda ou peso tipográfico).

- **Quando se aplica:**
  - Estados como selecionado, ativo, desabilitado, erro, sucesso e alerta.
- **Verificação:** revisão independente.

> **Por quê:** pessoas com daltonismo ou usando o aparelho sob luz solar forte precisam distinguir estados com segurança.

---

### MOB-V04 · Texto exibido ao usuário em português do Brasil

Todo texto visível ou lido por tecnologias assistivas é escrito em português do Brasil natural e direto.

- **Quando se aplica:**
  - Rótulos, botões, mensagens de validação, estados vazios, erros, alertas nativos e descrições de acessibilidade (`accessibilityLabel`).
- **Verificação:** revisão independente.

> **Por quê:** mantém comunicação natural e coerente com o público, mesmo com identificadores de código em inglês.

---

### MOB-V05 · Consistência na estilização escolhida e animações na UI thread

Siga exclusivamente a biblioteca de estilização definida na sondagem de adoção (`MOB-B01`), sem misturar estilos inline avulsos fora do padrão acordado. Para animações e gestos interativos, utilize recursos nativos na UI thread respeitando movimento reduzido.

- **Como aplicar:**
  - Prefira `gap` no layout flexbox para separar elementos irmãos em vez de margens assimétricas repetidas.
  - Construa animações e gestos com `react-native-reanimated` e `react-native-gesture-handler`, respeitando a preferência do sistema por movimento reduzido (`useReducedMotion`).
- **Verificação:** validação em emulador/dispositivo (quando disponível) e revisão independente.

> **Por quê:** misturar estratégias de estilo fragmenta o design system, e animações na UI thread garantem fluidez nativa sem travar a thread JavaScript.
