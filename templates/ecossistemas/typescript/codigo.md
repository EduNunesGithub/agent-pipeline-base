# Regras de Código · TypeScript

Aplique estas regras ao código TypeScript junto com os princípios universais.

---

## TS-01 · Tipagem estrita sem escapes silenciosos

Mantenha a verificação de tipos no modo estrito e proíba escapes que desligam ou contornam o verificador de tipos para mascarar incompatibilidades reais.

**Quando se aplica**

- Todo código autoral do projeto, incluindo testes e arquivos de configuração.

**Como aplicar**

- Ative as opções rígidas no `tsconfig.json`:
  - `strict: true`
  - `noUncheckedIndexedAccess: true`
- Escapes proibidos no código:
  - tipo `any` explícito ou implícito;
  - diretivas de silenciamento (`@ts-ignore`, `@ts-nocheck`);
  - `@ts-expect-error`, mesmo para erro de biblioteca;
  - conversões forçadas com `as` para contornar tipos incompatíveis.

**Exceções**

- Estreitamento de tipo após validação real em tempo de execução (como parsing via Zod ou *type guard* verificado).
- Uso de `as const` para inferência de tipos literais.

**Verificação** — checagem de tipos e regras do `typescript-eslint`.

> **Motivo** — escapes de tipo anulam a principal barreira estática contra defeitos em tempo de execução e escondem quebras durante refatorações.

---

## TS-02 · Configurações em TypeScript por padrão

Todo arquivo de configuração executável usa extensão TypeScript. É proibido criar configurações em JavaScript para ferramentas cuja versão instalada suporta TypeScript.

**Quando se aplica**

- Configurações de qualidade e testes:
  - `eslint.config.ts`
  - `prettier.config.ts`
  - `vitest.config.ts`
  - `knip.ts`
- Configurações de framework e bundler cuja versão instalada ofereça suporte nativo a TypeScript.

**Exceções**

- Ferramentas cuja documentação oficial da versão instalada exige formato estático (arquivos JSON puros como `tsconfig.json`) ou JavaScript obrigatório (detalhado na camada da stack adotada, quando houver).
- Quando uma ferramenta aceitar apenas JavaScript, prefira `.mjs` sobre `.js`, salvo se exigir CommonJS.

**Verificação** — checagem estática de extensões de configuração e revisão independente.

> **Motivo** — agentes costumam criar arquivos JavaScript por hábito antigo, perdendo validação de tipos, autocomplete e consistência no ecossistema TypeScript.

---

## TS-03 · Exportação padrão por constante tipada em configurações

Em arquivos de configuração e módulos de regras customizadas, a exportação padrão sempre referencia uma constante previamente declarada e tipada — nunca um objeto literal ou chamada direta na instrução de exportação.

**Quando se aplica**

- arquivos de configuração na raiz ou em pacotes e módulos locais de regras de lint.

**Verificação** — checagem de tipos e revisão independente.

> **Motivo** — dar nome e tipo explícito à constante garante verificação estática completa das opções da ferramenta e padroniza todas as configurações.

```ts
import type { KnipConfig } from 'knip';

const config: KnipConfig = {
  entry: ['src/main.ts'],
  project: ['src/**/*.ts'],
};

export default config;
```

---

## TS-04 · Imports obrigatórios por alias sem caminhos relativos

Toda importação interna usa obrigatoriamente o alias configurado no aplicativo ou o nome oficial do pacote interno no workspace. Qualquer importação relativa (`./` ou `../`) é estritamente proibida.

**Quando se aplica**

- Importações e reexportações estáticas (`import`, `export ... from`);
- Importações e reexportações somente de tipo (`import type`, `export type ... from`);
- Carregamentos dinâmicos (`import()`).

**Como aplicar**

- **Obrigatório** — alias local configurado no `tsconfig.json` (ex.: `@/features/auth`, `@/modules/billing/billing.service`) ou nome oficial do pacote interno no workspace (ex.: `@repo/contracts`).
- **Proibido** — qualquer caminho relativo, tanto subindo diretórios (`../...`) quanto referenciando arquivos na mesma pasta ou em subpastas (`./...`).

**Exceções**

- Pacotes externos (sempre importados pelo nome oficial do pacote).

**Verificação**

- Confirme o bloqueio de caminhos relativos no ESLint e rode a checagem de tipos.
- Exercite os aliases nos testes e no artefato de produção pelo ponto de entrada real.
- Se houver declarações distribuídas, valide a entrada pública e seus tipos em um consumidor do pacote gerado, sem depender de aliases privados ou redirecionamentos para o código-fonte.

> **Motivo** — aliases estabilizam imports internos. O `paths` do TypeScript orienta a resolução de tipos, mas não reescreve os caminhos emitidos.

---

## TS-05 · Ordem alfabética em elementos sem ordem semântica

Ordene alfabeticamente todo elemento cuja posição não altera o comportamento nem o significado da lógica.

**Quando se aplica**

- Blocos de importação e exportação (pacotes externos antes de pacotes internos do workspace e aliases locais).
- Propriedades de objetos, tipos, interfaces, chaves de configuração, membros de uniões e listas independentes.

**Exceções**

- Ordem de execução, imports com efeitos colaterais, inicialização, sobrecargas, sobrescrita por spread e enumeração observável de chaves.
- Precedência funcional (middlewares, filtros, cascatas de estilo).
- Ordem de exibição ao usuário (campos de formulário, colunas de tabela, itens de menu).
- Ordem determinada por ferramenta oficial (como ordenação de classes do Tailwind).

**Verificação** — ESLint com Perfectionist alfabético e revisão independente.

> **Motivo** — uma ordem única elimina escolhas arbitrárias, acelera a leitura e reduz ruído desnecessário nos diffs.

---

## TS-06 · Zero comentários no código

Não escreva comentários de nenhum tipo em código autoral. Esta restrição especializa apenas a política de comentários de `U-05`.

**Quando se aplica**

- Comentários de linha e de bloco;
- Blocos de documentação no código (JSDoc);
- Código antigo deixado comentado.

**Exceções**

- Diretivas estritamente exigidas por ferramenta ou compilador quando não houver alternativa via configuração, sem suprimir tipos, lint ou testes. Prólogos como `"use client"` são instruções de código e mantêm sua posição obrigatória.

**Verificação** — regra customizada do ESLint e revisão independente.

> **Motivo** — nomes expressivos, tipos precisos e funções pequenas explicam o código sem gerar texto paralelo que envelhece e mente.

---

## TS-07 · Arquivos em kebab-case e separação clara de idiomas

Arquivos e pastas autorais usam exclusivamente letras minúsculas separadas por hífen. O idioma de cada artefato segue estritamente o seu público-alvo.

**Como aplicar**

- **Nomes de arquivos e pastas** — formato `kebab-case`.
- **Identificadores no código** (variáveis, funções, classes, tipos, chaves e rotas técnicas): inglês.
- **Documentação e textos exibidos ao usuário ou tecnologias assistivas** — português do Brasil.

**Exceções**

- Nomes impostos por ferramenta, framework ou contrato externo (como `README.md`, `AGENTS.md`, `Dockerfile` ou chaves de APIs de terceiros).

**Verificação** — regra de nomenclatura no linter e revisão independente.

> **Motivo** — `kebab-case` evita conflitos entre sistemas de arquivos com sensibilidade diferente a maiúsculas, e um idioma por destino impede vocabulário misturado.

---

## TS-08 · Contratos e validação com Zod como fonte única

Quando Zod for adotado no projeto, valide entradas externas com schemas Zod e derive todos os tipos estáticos diretamente desses schemas — nunca reescreva manualmente uma interface que espelha um schema existente.

**Como aplicar**

- **Derivação de tipos** — use os utilitários de inferência e composição do Zod (`z.infer`, `z.input`, `z.output`, `pick`, `omit`, `extend`).
- **APIs da versão instalada** — consulte a documentação da versão em uso; no Zod v4, prefira formatos de topo, o parâmetro unificado de erro e os formatadores dedicados em vez de APIs legadas.

**Verificação** — checagem de tipos e revisão independente.

> **Motivo** — um único schema valida em tempo de execução e gera o tipo estático, eliminando divergências silenciosas entre validação e tipagem.

```ts
import { z } from 'zod';

export const createAccountSchema = z.object({
  email: z.email({ error: 'Informe um e-mail válido.' }),
  name: z.string().min(2, { error: 'Informe pelo menos 2 caracteres.' }),
});

export type CreateAccountInput = z.infer<typeof createAccountSchema>;
```
