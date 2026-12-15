# Regras de Ferramentas e Qualidade · TypeScript

Define como configurar lint, formatação, saneamento de código morto e containers locais no ecossistema TypeScript, priorizando garantias determinísticas sobre regras em texto.

---

## FER-01 · ESLint puramente composicional com regras customizadas isoladas

O arquivo principal de configuração do ESLint apenas importa e compõe configurações externas e módulos locais. Regras customizadas ou ajustes específicos do projeto ficam isolados em pasta dedicada.

**Como aplicar**

- Utilize o auxiliar oficial de definição do ESLint combinado ao `typescript-eslint` com serviço automático de projeto (`projectService: true`) para checagem consciente de tipos.
- Evite escrever blocos avulsos de regras diretamente no arquivo principal do ESLint.
- Em monorepos, centralize as presets e regras customizadas no pacote compartilhado de lint.

**Verificação** — execução do lint e revisão independente.

> **Motivo** — manter o arquivo raiz puramente composicional impede que ele se torne monolítico e dá endereço claro para cada regra customizada.

```text
eslint.config.ts
eslint-rules/
├── no-code-comments/
│   └── index.ts
└── require-ts-configs/
    └── index.ts
```

---

## FER-02 · Perfectionist alfabético ativo

Ative o plugin Perfectionist com a configuração oficial recomendada de ordenação alfabética para conferir e corrigir automaticamente a regra `TS-05`.

**Como aplicar**

- Utilize o preset `recommended-alphabetical` do plugin Perfectionist na composição do ESLint.
- Ajuste o agrupamento de imports e limite a correção automática aos casos independentes de TS-05.
- Teste um grupo fora de ordem e outro cuja troca alteraria o resultado. Exija correção do primeiro e preservação do segundo. Onde a ferramenta não reconhecer a diferença, confira a ordem em revisão sem diretivas de supressão.

**Verificação** — execução do ESLint nas checagens obrigatórias.

> **Motivo** — delegar ordenação alfabética a uma ferramenta determinística economiza contexto na revisão e garante consistência automática.

---

## FER-03 · Apenas presets oficiais recomendadas das tecnologias adotadas

Fora o Perfectionist e os módulos locais em `eslint-rules/`, ative exclusivamente as configurações oficialmente recomendadas pela documentação de cada tecnologia realmente instalada no projeto.

**Como aplicar**

- A configuração recomendada entra junto com a tecnologia e sai se a tecnologia for removida.
- Quando uma biblioteca oferecer múltiplas presets, adote a recomendada pela documentação atual.

**Verificação** — revisão ao alterar dependências ou configurações de lint.

> **Motivo** — acompanhar as presets oficiais evita manter listas manuais extensas de regras individuais que entram em conflito ou ficam obsoletas.

---

## FER-04 · Prettier para formatação e Knip para saneamento contínuo

Delegue toda formatação de código ao Prettier e o rastreamento de arquivos mortos, exports órfãos e dependências não utilizadas ao Knip — ambos configurados em TypeScript (`TS-02`).

**Como aplicar**

- Arquivos de configuração esperados:
  - `prettier.config.ts`
  - `knip.ts`
- Ative `eslint-config-prettier` para desligar regras puramente estilísticas do ESLint que conflitam com o Prettier.
- Inclua o Knip nas checagens completas de `ia/fatos.md`.

**Verificação** — execução de Prettier e Knip nas checagens completas.

> **Motivo** — Prettier elimina debates de formatação e Knip impede que o repositório acumule código morto e pacotes esquecidos conforme cresce.

---

## FER-05 · Recursos Docker identificados e isolados por projeto

Todo recurso de containerização do projeto leva o nome do projeto como prefixo explícito e expõe portas configuráveis fora das portas padrão mais comuns.

**Quando se aplica**

- Serviços, containers, redes, volumes e imagens definidos em Docker ou Docker Compose.

**Como aplicar**

- Declare explicitamente o campo `name` no Compose e prefixe recursos com o identificador do projeto.
- Publique portas no host por variável de ambiente com valor padrão dedicado, evitando colisões com portas padrão de banco, cache e servidor local (como `5432`, `6379` e `3000`).

**Verificação** — revisão de arquivos de containerização.

> **Motivo** — impede conflitos de porta e mistura acidental de volumes quando vários projetos rodam na mesma máquina.
