# Escopo Local · <nome-do-app-ou-pacote>

Para: Orquestrador, Implementadores e Revisor · Quando ler: ao trabalhar em arquivos dentro deste app ou pacote.

Complementa o `AGENTS.md` da raiz apenas para arquivos dentro deste diretório. Mantenha este arquivo focado exclusivamente em ponteiros de regras, mapa, fronteira de contexto e comandos locais.

## Regras e mapa deste escopo

Leia apenas os arquivos aplicáveis ao gatilho da tarefa (não carregue arquivos especializados fora do escopo alterado):

| Gatilho | Arquivo |
| :--- | :--- |
| Toda alteração de código neste escopo | `ia/regras/base/` (ou `ia/regras/base.md`) + `ia/regras/<escopo>/<arquitetura-ou-codigo>.md` |
| Descoberta antes de criar ou alterar módulo | `ia/mapas/<escopo>.md` e `ia/mapas/compartilhado.md` |
| <!-- Separe arquivos especializados por gatilho na adoção — ex.: visual.md, bibliotecas.md, ferramentas.md --> | |

## Fronteira de contexto

- Ao trabalhar apenas neste escopo, não leia regras nem mapas de outros apps do repositório.
- Para dependências compartilhadas com outros apps, consulte os contratos públicos no módulo ou pacote correspondente.

## Checagens rápidas deste escopo

```bash
# Substitua pelos comandos conferidos deste app ou pacote na adoção
# <comando-de-tipos-ou-compilacao-do-escopo>
# <comando-de-lint-do-escopo>
# <comando-de-testes-do-escopo>
```
