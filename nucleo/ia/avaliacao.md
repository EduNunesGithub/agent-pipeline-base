# Revisão e convergência

## Pacote de revisão

Abra um `revisor` independente em contexto limpo. Envie o pedido e critérios originais, invariantes, permissões concedidas, escopos e referências comparáveis da tarefa conforme `ia/protecao.md`. Quando houver alterações alheias, delimite-as. Não inclua relato do executor, resultado esperado da auditoria, sugestões, elogios nem explicações de design.

A primeira revisão cobre toda a mudança desde a base, mesmo se exigida só após uma correção. Sem shell, entregue a diferença literal, inclusive exclusões e conteúdo novo. Para diferenças grandes, use partes numeradas por caminho e trecho em Markdown temporário protegido, legível pelo revisor. Confira acesso e cobertura de todas as partes. Resumo ou lista de arquivos não substitui a leitura. Sem entrega íntegra, mantenha a revisão pendente.

## Julgamento de achados

Mantenha no contexto uma linha por achado aberto. Use identificador estável, obrigação, evidência, versão e estado. Separe defeito, preferência e impedimento de ambiente. Não consuma uma rodada com estilo pessoal ou dívida anterior.

- **Violação demonstrada** — Envie ao executor a evidência, obrigação e efeito, sem prescrever solução.
- **Evidência incompleta** — Peça ao avaliador demonstração mínima ou registre lacuna se não observável.
- **Contestação fundamentada** — Compare diretamente requisito, regra, versão e evidências. Havendo dúvida técnica, peça uma verificação independente focada.
- **Conflito real entre obrigações** — Suspenda o ponto e apresente opções com recomendação ao humano.

Em QA mantenha toda arbitragem técnica fora da sessão de teste. Ao QA entregue apenas a divergência observável em linguagem de produto. Uma contestação válida elimina o achado, sem suprir evidência faltante. Registre o fundamento. Nunca escolha por votação.

## Nova rodada

Use contexto novo após integrar ou retomar. Conte também a tentativa interrompida.

- **Revisão** — envie achados abertos, critérios e toda a diferença desde a última versão examinada por inteiro. Se não houver, use a base da tarefa. Uma interrupção nunca avança essa referência. Inclua correções de QA se já houve revisão ou se o risco exigir. Confirme fechamento, regressões e efeitos indiretos. Reabra pontos resolvidos só com nova evidência ou mudança de premissa.
- **QA** — siga `ia/validacao.md`. Envie somente a missão pública, sem diferenças ou achados técnicos.

Exija bloqueios resolvidos e parecer conclusivo sobre a versão cumulativa. Conte separadamente as rodadas iniciadas de revisão e QA, inclusive reaberturas.

Encerre como **Parcial** se houver oscilação, duas rodadas consecutivas sem avanço no mesmo ponto ou pendência após cinco rodadas de uma etapa. Nunca abra uma sexta. Registre pendência, evidência e próximo passo seguro.
