# Pendências Fora de Escopo

Para: Orquestrador · Quando ler: ao registrar itens fora do escopo na entrega ou revisar pendências abertas.

Nada listado aqui entra automaticamente em uma tarefa até que o humano peça ou que o escopo do pedido cubra o assunto.

- **Entra aqui:** defeito grave ou risco real confirmado fora do escopo (inclusive itens de `De passagem:` da revisão e `Observações:` do QA); proposta de mudança na pipeline aguardando decisão do humano; ponto de parada de uma entrega `Parcial.`; migração de dívida solicitada para depois.
- **Não entra aqui:** defeito do trabalho atual (corrija antes de entregar); suspeita sem evidência; funcionalidade não pedida; item já registrado.
- **Sai daqui:** assim que for resolvido, recusado ou perder o objeto.

## Formato de entrada

```markdown
- `<caminho:linha>` ou <assunto> · <problema ou proposta com evidência objetiva> · <próximo passo sugerido>
```

## Itens em aberto

Nenhum item registrado.
