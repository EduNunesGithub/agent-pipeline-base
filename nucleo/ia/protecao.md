# Fronteira da escrita

## Antes da delegação

Na raiz, registre HEAD quando existir, estado do índice, arquivos novos, removidos e alterações locais. Separe por trecho o que já pertencia ao humano. Não interrompa por trabalho não relacionado. Conflito direto sem conciliação segura exige decisão.

```text
git status --short --untracked-files=all
git diff --cached
git diff
```

Use HEAD como referência apenas com árvore limpa. Para estado sujo, repositório sem commit ou rodada intermediária, compare conteúdos em dois instantes. No Git, se permitido, use um índice alternativo temporário exclusivo fora do projeto. Defina `GIT_INDEX_FILE` só no processo de captura, apontando a um caminho ainda inexistente. Inicie com `git read-tree HEAD` ou `git read-tree --empty` sem commit. Registre apenas caminhos autorizados para captura com `git add -A -- <caminhos>` e obtenha a árvore com `git write-tree`. Use a mesma cobertura entre instantes, incluindo novos caminhos detectados pelo status. Descarte apenas o índice temporário criado.

Isso grava objetos locais no Git. Nunca inclua segredos, arquivos privados ou material sujeito a filtros inseguros. Se inadequado, use comparação local de conteúdo em memória ou cópias temporárias protegidas dos arquivos permitidos, incluindo ausências. Trate submódulos e arquivos ignorados relevantes separadamente. Se não puder isolar a autoria, bloqueie o aceite.

Retenha as referências e os conteúdos necessários à retomada até o encerramento. Um rótulo de versão ou hash sem conteúdo recuperável não basta. Se a memória puder se perder na compactação, preserve antes uma cópia autorizada protegida fora do projeto. Não descarte a base ao trocar de escritor.

## Depois de cada escrita

Compare o estado anterior, o atual e a origem da tarefa, inclusive nomes antigos e novos, permissões, links, binários e arquivos não rastreados. Para árvores use `git diff --find-renames <antes> <depois>`. Confira que o índice real permanece intacto.

- Confronte cada protegido com `ia/fatos.md` e a autorização expressa na delegação. O coordenador pode autorizar mudança rotineira dentro do acordo. A lei 3 prevalece.
- Detecte supressões, filtros, redução de cobertura, testes debilitados, atalhos de configuração e alterações fora do escopo. Checagem comprovadamente defeituosa exige correção protegida com evidência de rigor equivalente ou superior.
- Devolva desvio ao autor para correção seletiva. Não faça limpeza ampla nem reverta mudanças de autoria incerta. Se o estado mudar durante uma avaliação, invalide a evidência afetada.

A manutenção factual autorizada em `ia/manutencao.md` é do coordenador. Confira o diff desse registro separadamente. Não permita que uma edição posterior altere o produto já avaliado.
