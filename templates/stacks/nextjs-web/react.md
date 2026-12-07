# Regras · React e Organização de Unidades Web

Define organização idiomática de componentes, extração de lógica e controle rigoroso de estado e efeitos no frontend Web.

---

### RCT-01 · Uma unidade por pasta e um componente por arquivo

Cada unidade autoral mora em pasta própria contendo apenas o arquivo de entrada e o respectivo teste, e cada arquivo de interface define no máximo um componente React.

- **Quando se aplica:**
  - Componentes, hooks, contextos, utilitários, schemas e módulos autorais fora das convenções fixas de roteamento do Next.js.
  - Pastas agrupadoras por domínio (contendo apenas subpastas) são permitidas.
- **Como aplicar:**
  - **Arquivos permitidos diretamente na pasta da unidade:**
    - entrada da unidade: `index.tsx` (quando houver JSX) ou `index.ts`;
    - teste colado: `index.test.tsx` ou `index.test.ts`.
  - **Localização e promoção:** toda subunidade nasce em subpasta dentro de quem a consome e só sobe para a camada compartilhada no segundo uso real.
- **Exceções:**
  - Arquivos cujo nome e local são impostos pelo framework ou ferramenta (como rotas em `src/app/` e configurações na raiz).
- **Verificação:** regra de estrutura/lint (quando configurada) e revisão independente.

> **Por quê:** cada unidade ganha endereço previsível, implementação e teste evoluem juntos e a hierarquia entre componentes fica visível na árvore de pastas.

```text
src/
├── app/                              # Rotas finas do Next.js (`page.tsx`, `layout.tsx`, `error.tsx`)
├── features/
│   └── billing/
│       ├── invoice-summary/
│       │   ├── index.tsx             # Componente principal
│       │   ├── index.test.tsx
│       │   ├── format-total/         # Lógica pura local
│       │   │   ├── index.ts
│       │   │   └── index.test.ts
│       │   └── invoice-badge/        # Subcomponente exclusivo do pai
│       │       ├── index.tsx
│       │       └── index.test.tsx
│       └── queries/
│           └── invoice-query/
│               └── index.ts
└── shared/                           # Apenas o que tem 2+ consumidores reais (ui, env, lib, schemas)
```

---

### RCT-02 · Lógica fora de arquivos de interface

Arquivos de interface apenas compõem marcação e conectam eventos e estados. Toda lógica que pode ser testada sem renderizar a interface deve ser extraída para uma unidade pura própria com teste unitário.

- **O que deve sair do arquivo de interface:**
  - funções auxiliares que não retornam marcação visual;
  - cálculos com laços, múltiplos ramos condicionais ou variáveis intermediárias;
  - regras de negócio, formatações não triviais e validações de qualquer tamanho.
- **O que pode permanecer no arquivo de interface:**
  - expressões curtas sobre dados já prontos (transformações diretas de lista, filtros simples ou ternários curtos);
  - manipuladores de evento que apenas acionam uma função ou atualizam estado;
  - ramificações puramente visuais de aparência.
- **Verificação:** testes unitários da lógica extraída e revisão independente.

> **Por quê:** lógica presa em componentes exige renderização para testar, dificulta reuso e oculta o comportamento real da tela.

---

### RCT-03 · Estado mínimo e fonte única

O estado local do React guarda somente o que não pode ser derivado de dados já disponíveis, não pertence à URL e não é gerenciado pela biblioteca de dados ou formulário adotada.

- **Como aplicar:**
  - Derive valores diretamente durante a renderização em vez de duplicá-los em estado sincronizado manualmente.
  - Estado que precisa sobreviver a recarregamento de página ou compartilhamento de link (filtros, aba ativa, página atual, ordenação) mora na URL.
  - Nunca copie dados retornados por bibliotecas de busca remota ou formulário para estado local duplicado.
- **Verificação:** revisão independente.

> **Por quê:** cópias sincronizadas manualmente geram renderizações desnecessárias e divergências sutis na interface.

---

### RCT-04 · Efeitos colaterais e estado coordenado em hooks próprios

Componentes visuais não invocam diretamente hooks de efeito colateral, assinatura externa ou máquina de estado. Cada comportamento desse tipo é encapsulado em um hook nomeado próprio, em subpasta dedicada, expondo ao componente apenas a interface mínima necessária.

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

> **Por quê:** efeitos soltos são a principal fonte de bugs de ciclo de vida; encapsulados em hooks nomeados, ganham intenção explícita e podem ser testados isoladamente.

---

### RCT-05 · Testes unitários colados ao código

Todo teste unitário de unidade Web vive na mesma pasta do arquivo testado e valida comportamento observável em vez de detalhes privados de implementação.

- **Verificação:** execução da suíte Vitest e conferência na revisão.

> **Por quê:** manter implementação e teste lado a lado evita testes esquecidos e mantém ambos sincronizados a cada alteração.
