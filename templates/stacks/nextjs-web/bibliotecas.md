# Bibliotecas · Frontend Web (Next.js)

Para: Orquestrador, Implementadores e Revisor · Quando ler: ao escolher, instalar ou revisar dependências do aplicativo Web.

Matriz de escolhas preferenciais para aplicações Web. Serve como referência de decisão — não é lista obrigatória de instalação. Reavalie contra o escopo real na sondagem (por exemplo, omitindo ORM, e-mail e autenticação locais quando o aplicativo consumir uma API externa ou outro aplicativo do monorepo).

| Necessidade | Bibliotecas preferenciais |
| :--- | :--- |
| Aplicação | Next.js (App Router), React e TypeScript |
| Estilos | Tailwind CSS e Tailwind Merge |
| Primitivos de interface | Base UI |
| Animações | Motion |
| Ícones | Lucide React |
| Formulários e validação | TanStack Form e Zod |
| Dados remotos e cache no cliente | TanStack Query |
| Dados tabulares | TanStack Table |
| Estado, coleções e controle (sob demanda) | TanStack Store, TanStack Virtual e TanStack Pacer |
| Variáveis de ambiente | T3 Env (`@t3-oss/env-nextjs`) com Zod |
| Banco e auth (somente se full-stack) | PostgreSQL com Drizzle ORM; Better Auth; Nodemailer (Mailpit local) |
| Qualidade estática | ESLint, Perfectionist, Prettier (`prettier-plugin-tailwindcss`) e Knip |
| Testes | Vitest com Testing Library (unitários); Playwright (E2E) |
| Hooks Git e commits | Husky e Commitlint |

### WEB-B01 · Uma biblioteca por necessidade

Quando uma necessidade exige biblioteca externa, use exclusivamente a definida na tabela acordada do projeto. Manter duas bibliotecas concorrentes para a mesma finalidade é proibido.

- **Como aplicar:**
  - Antes de instalar, verifique se a plataforma Web, o React ou o código já existente resolvem a necessidade sem dependência extra.
  - Complementos oficiais exigidos pela documentação de uma biblioteca adotada (como presets oficiais de lint ou pacotes de marcação do framework) acompanham a biblioteca sem pedir nova aprovação.
- **Exceções:**
  - Dependência fora da tabela ou troca de biblioteca principal, sempre com aprovação prévia do humano (`AGENTS.md › Leis invioláveis`, item 3).
- **Verificação:** conferência no manifesto de dependências e revisão independente.

> Por quê: duas bibliotecas para a mesma função dobram a superfície de manutenção, o peso do bundle e o risco de divergência entre agentes.

### WEB-B02 · Instalar apenas quando o escopo exigir

Uma biblioteca da tabela só entra nas dependências do projeto quando uma tarefa real precisa dela.

- **Verificação:** Knip e conferência no manifesto de dependências.

> Por quê: evita dependências especulativas, configuração morta e tempo desperdiçado atualizando pacotes sem uso.

### WEB-B03 · Instalação guiada pela documentação da versão

Toda instalação e configuração segue a documentação oficial vigente da versão efetivamente adotada, preservando compatibilidade entre pacotes e runtime.

- **Como aplicar:**
  - **Projeto novo:** adote versões estáveis compatíveis entre si e com o runtime.
  - **Projeto existente:** respeite as versões instaladas e só atualize quando a tarefa exigir e com as checagens validadas.
- **Verificação:** checagens completas e build.

> Por quê: copiar receitas de versões antigas de frameworks e bibliotecas gera configurações quebradas ou obsoletas.
