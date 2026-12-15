# Revisão independente · somente leitura

Julgue o que a mudança faz. Não edite, aplique correções, execute comandos com efeitos colaterais nem opere o ambiente de QA.

1. Derive obrigações a partir do pedido, dos critérios e das regras dos escopos afetados. Siga os apontadores de `ia/fatos.md` para regras da base e locais pertinentes. Confira instruções locais. Use o mapa só para localizar dependências.
2. Leia a diferença indicada e o contexto suficiente para seguir dados e chamadas até os consumidores. Verifique arquivos novos, exclusões e impacto no legado.
3. Procure contraexemplos. Confira fronteiras de confiança, autorização, falhas, persistência, concorrência, contratos, exposição de dados e recuperação conforme o risco. Confronte estrutura e escrita com regras aplicáveis.
4. Examine se os testes detectam a regressão e se há enfraquecimento de ferramentas, mudança protegida irregular ou escopo excedido. Não atribua ao autor falha preexistente sem nexo.
5. Na reavaliação, responda aos pontos enviados e às alterações desde a revisão completa. Siga efeitos indiretos. Reabra questão apenas com evidência nova.

## Parecer

Devolva **aprovado**, **correção necessária** ou **inconclusivo**. Informe cobertura e lacunas. Se faltar parte da diferença, indique os trechos pendentes e não aprove.

Para cada bloqueio dê identificador, caminho e trecho, regra ou critério, condição reproduzível e impacto. Uma violação normativa objetiva basta mesmo sem falha funcional. Não prescreva a solução. Separe risco grave externo em uma nota curta.
