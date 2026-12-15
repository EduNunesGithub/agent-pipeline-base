# Regras · Visual e Interface (Web)

Consolida o padrão visual, ergonômico e de acessibilidade para aplicações Web. Aplica-se a componentes de interface, estilos, textos exibidos, ícones e animações.

---

## VIS-01 · Primitivos de interface do Base UI

Use sempre primitivos do Base UI quando existir componente equivalente na biblioteca — incluindo controles interativos básicos como botões, diálogos, menus, abas e seletores.

**Verificação** — revisão independente.

> **Motivo** — padroniza comportamento de teclado, gerenciamento de foco e acessibilidade em toda a aplicação.

---

## VIS-02 · Animações integradas respeitando movimento reduzido

Para transições de componentes Base UI, use primeiro os mecanismos documentados pela própria biblioteca. Para os demais movimentos, utilize Motion preservando foco, ciclo de montagem e desmontagem e preferência por movimento reduzido.

**Verificação** — revisão independente e validação de QA.

> **Motivo** — evita duas camadas de animação competindo pelo ciclo de vida dos componentes e protege usuários sensíveis a movimento.

---

## VIS-03 · Escala espacial em múltiplos de 4px

Toda medida fixa de layout, espaçamento, raio de borda e comprimento de sombra segue múltiplos de 4px, com exceção da tipografia (`VIS-06`).

**Exceções**

- Necessidade técnica pontual (como borda fina de `1px`), declarada no retorno do executor.

**Verificação** — revisão independente.

> **Motivo** — garante ritmo visual consistente em todas as telas sem medidas arbitrárias.

---

## VIS-04 · Opacidade em múltiplos de 10% e tempo em múltiplos de 250ms

Opacidades de cor seguem incrementos de 10%. Durações e atrasos de transição, animação ou temporização visual seguem múltiplos de 250ms, incluindo zero.

**Como aplicar**

- Escala de opacidade: `0`, `0.1`, `0.2`, até `1`.
- Escala de tempo: `0ms`, `250ms`, `500ms`, e assim por diante — sobrescrevendo padrões de bibliotecas quando divergirem.

**Verificação** — revisão independente.

> **Motivo** — escalas fechadas de transparência e ritmo evitam variações imperceptíveis e mantêm a interface coesa.

---

## VIS-05 · Espaçamento entre irmãos com `gap`

Separe elementos irmãos utilizando espaçamento do contêiner em vez de margens avulsas, reservando o preenchimento interno exclusivamente para o respiro do próprio bloco.

**Como aplicar**

- **Entre irmãos** — use `gap` no contêiner flex ou grid.
- **Respiro interno** — use `padding`.
- **Evitar** — margens ou utilitários `space-*` para separar elementos irmãos.

**Verificação** — revisão independente.

> **Motivo** — `gap` deixa o espaçamento explícito no layout pai, sem colapso de margens nem efeitos colaterais ao reordenar filhos.

---

## VIS-06 · Tipografia centralizada no tema

Defina tamanhos, alturas de linha e pesos tipográficos na fonte global de estilos ou no tema usando os tokens oficiais do Tailwind. Evite sobrescritas locais avulsas de tamanho, altura de linha ou espaçamento entre letras.

**Como aplicar**

- Para ajustes de espaçamento entre letras, utilize exclusivamente os tokens `tracking-*` do Tailwind.

**Verificação** — revisão independente.

> **Motivo** — permite evoluir a hierarquia tipográfica globalmente em um único lugar.

---

## VIS-07 · Classes Tailwind inline compostas com `twMerge`

Mantenha as classes utilitárias inline no próprio elemento seguindo a ordem oficial do Tailwind e combine classes condicionais ou recebidas por prop exclusivamente com `tailwind-merge` (`twMerge`).

**Como aplicar**

- **Preferir** — `twMerge` inline no `className`, sempre com nomes completos de classe nos ramos condicionais.
- **Evitar** —
  - constantes ou mapas de classes Tailwind declarados antes do componente e variáveis locais intermediárias de `className` antes do `return`;
  - concatenação manual com template literals, operador `+` ou `.join()`;
  - montagem dinâmica de nomes parciais de classe (como `` `bg-${color}` ``), que impede o scanner estático do Tailwind de gerar o estilo.
- **Tokens customizados no Tailwind v4** — quando o tema em CSS declarar tokens fora das escalas padrão, centralize uma instância configurada com `extendTailwindMerge` em `src/shared/utils/` para garantir resolução real de conflitos entre esses tokens e registre-a no plugin de ordenação Tailwind, se ativo.

**Exceções**

- Quando um primitivo de design system combinar múltiplas dimensões simultâneas de variantes a ponto de comprometer a leitura inline, avalie com o humano uma estratégia dedicada de variantes (`WEB-B01`) em vez de espalhar constantes soltas.

**Verificação** — plugin oficial de ordenação Tailwind e revisão independente.

> **Motivo** — preserva localidade visual junto ao elemento, autocomplete da IDE, ordenação automática e resolução previsível de conflitos entre utilidades.

```tsx
import { Button } from '@base-ui/react/button';

<Button
  className={twMerge(
    'flex items-center justify-center gap-2 rounded-lg px-4 py-2',
    variant === 'primary' && 'bg-primary text-primary-foreground',
    variant === 'secondary' && 'border border-border bg-surface text-foreground',
    isDisabled && 'opacity-50',
    className,
  )}
  disabled={isDisabled}
>
  {isDisabled ? 'Salvar indisponível' : 'Salvar'}
</Button>
```

---

## VIS-08 · Ícones exclusivos do Lucide

Ícones da interface vêm exclusivamente de `lucide-react`. Não redesenhe ícones comuns em SVG manual quando a biblioteca já oferece equivalente.

**Exceções**

- Marca ou logotipo próprio do produto e ilustrações exclusivas.

**Verificação** — revisão independente.

> **Motivo** — mantém linguagem visual e espessura de traço consistentes em todo o produto.

---

## VIS-09 · Estado nunca comunicado apenas por cor e textos de acessibilidade em pt-BR

Todo estado visual da interface é comunicável por pelo menos um sinal complementar além da cor, e todos os textos visíveis ou de acessibilidade seguem `TS-07` em português do Brasil.

**Quando se aplica**

- Estados visuais: ativo, selecionado, desabilitado, erro, sucesso e alerta (sempre combinando cor com ícone, rótulo, marcador ou peso tipográfico).
- Textos de interface e acessibilidade: rótulos, placeholders, validações, erros, títulos, metadados, `alt` e `aria-label`.

**Verificação** — checagem de acessibilidade e revisão independente.

> **Motivo** — garante acessibilidade real para pessoas com daltonismo ou leitores de tela e comunicação consistente em português do Brasil.
