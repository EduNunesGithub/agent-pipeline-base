# Regras · Visual e Interface (Web)

Consolida o padrão visual, ergonômico e de acessibilidade para aplicações Web. Aplica-se a componentes de interface, estilos, textos exibidos, ícones e animações.

---

### VIS-01 · Primitivos de interface do Base UI

Use sempre primitivos do Base UI quando existir componente equivalente na biblioteca — incluindo controles interativos básicos como botões, diálogos, menus, abas e seletores.

- **Verificação:** revisão independente.

> **Por quê:** padroniza comportamento de teclado, gerenciamento de foco e acessibilidade em toda a aplicação.

---

### VIS-02 · Animações integradas respeitando movimento reduzido

Para transições de componentes Base UI, use primeiro os mecanismos documentados pela própria biblioteca. Para os demais movimentos, utilize Motion preservando foco, ciclo de montagem e desmontagem e preferência por movimento reduzido.

- **Verificação:** revisão independente e validação visual.

> **Por quê:** evita duas camadas de animação competindo pelo ciclo de vida dos componentes e protege usuários sensíveis a movimento.

---

### VIS-03 · Escala espacial em múltiplos de 4px

Toda medida fixa de layout, espaçamento, raio de borda e comprimento de sombra segue múltiplos de 4px, com exceção da tipografia (`VIS-06`).

- **Exceções:**
  - Necessidade técnica pontual (como borda fina de `1px`), declarada nas escolhas da entrega.
- **Verificação:** revisão independente.

> **Por quê:** garante ritmo visual consistente em todas as telas sem medidas arbitrárias.

---

### VIS-04 · Opacidade em múltiplos de 10% e tempo em múltiplos de 250ms

Opacidades de cor seguem incrementos de 10%. Durações e atrasos de transição, animação ou temporização visual seguem múltiplos de 250ms, incluindo zero.

- **Como aplicar:**
  - Escala de opacidade: `0`, `0.1`, `0.2`, até `1`.
  - Escala de tempo: `0ms`, `250ms`, `500ms`, e assim por diante — sobrescrevendo padrões de bibliotecas quando divergirem.
- **Verificação:** revisão independente.

> **Por quê:** escalas fechadas de transparência e ritmo evitam variações imperceptíveis e mantêm a interface coesa.

---

### VIS-05 · Espaçamento entre irmãos com `gap`

Separe elementos irmãos utilizando espaçamento do contêiner em vez de margens avulsas, reservando o preenchimento interno exclusivamente para o respiro do próprio bloco.

- **Como aplicar:**
  - **Entre irmãos:** use `gap` no contêiner flex ou grid.
  - **Respiro interno:** use `padding`.
  - **Evitar:** margens ou utilitários `space-*` para separar elementos irmãos.
- **Verificação:** revisão independente.

> **Por quê:** `gap` deixa o espaçamento explícito no layout pai, sem colapso de margens nem efeitos colaterais ao reordenar filhos.

---

### VIS-06 · Tipografia centralizada no tema

Defina tamanhos, alturas de linha e pesos tipográficos na fonte global de estilos ou no tema usando os tokens oficiais do Tailwind. Evite sobrescritas locais avulsas de tamanho, altura de linha ou espaçamento entre letras.

- **Como aplicar:**
  - Para ajustes de espaçamento entre letras, utilize exclusivamente os tokens `tracking-*` do Tailwind.
- **Verificação:** revisão independente.

> **Por quê:** permite evoluir a hierarquia tipográfica globalmente em um único lugar.

---

### VIS-07 · Classes Tailwind inline compostas com `twMerge`

Mantenha as classes utilitárias inline no próprio elemento seguindo a ordem oficial do Tailwind, e combine classes dinâmicas exclusivamente com o utilitário de mesclagem da biblioteca.

- **Como aplicar:**
  - **Preferir:** `twMerge` diretamente no `className` (ex.: `twMerge('flex gap-4', isActive && 'bg-primary', className)`).
  - **Evitar:** concatenação manual com template literals, operador `+` ou `.join()`.
- **Verificação:** plugin oficial de ordenação Tailwind e revisão independente.

> **Por quê:** preserva autocomplete, mantém a aparência visível junto ao elemento e resolve conflitos de utilidades de forma previsível.

---

### VIS-08 · Ícones exclusivos do Lucide

Ícones da interface vêm exclusivamente de `lucide-react`. Não redesenhe ícones comuns em SVG manual quando a biblioteca já oferece equivalente.

- **Exceções:**
  - Marca ou logotipo próprio do produto e ilustrações exclusivas.
- **Verificação:** revisão independente.

> **Por quê:** mantém linguagem visual e espessura de traço consistentes em todo o produto.

---

### VIS-09 · Texto em português do Brasil e estado nunca só por cor

Todo texto exibido ao usuário é escrito em português do Brasil, e todo estado visual da interface é comunicável por pelo menos um sinal complementar além da cor.

- **Quando se aplica:**
  - Textos visíveis e de acessibilidade: rótulos, placeholders, validações, erros, títulos, metadados, `alt` e `aria-label`.
  - Estados visuais: ativo, selecionado, desabilitado, erro, sucesso e alerta (sempre combinando cor com ícone, rótulo, marcador ou peso tipográfico).
- **Verificação:** checagem de acessibilidade e revisão independente.

> **Por quê:** garante comunicação consistente com o público e acessibilidade real para pessoas com daltonismo ou leitores de tela.
