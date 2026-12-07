# Escopo Local · <nome-do-app-ou-pacote>

Complementa o `AGENTS.md` da raiz apenas para arquivos dentro deste diretório. Mantenha este arquivo focado exclusivamente em ponteiros de regras, mapa e comandos locais.

## Regras e mapa deste escopo

- **Regras da stack:** `ia/regras/<escopo>/` (ou `ia/regras/<arquivo-da-stack>.md`)
- **Regras base compartilhadas:** `ia/regras/base/` (ou `ia/regras/base.md`)
- **Mapa de capacidades local:** `ia/mapas/<escopo>.md`
- **Mapa de módulos compartilhados:** `ia/mapas/compartilhado.md`

## Fronteira de contexto

- Ao trabalhar apenas neste escopo, **não leia** regras nem mapas de outros apps do repositório.
- Para dependências compartilhadas com outros apps, consulte os contratos públicos no módulo ou pacote correspondente.

## Checagens rápidas deste escopo

```bash
# Substitua pelos comandos conferidos deste app ou pacote na adoção
# <comando-de-tipos-ou-compilacao-do-escopo>
# <comando-de-lint-do-escopo>
# <comando-de-testes-do-escopo>
```
