# Coordenação de QA

## Preparar uma versão estável

Consulte `ia/fatos.md`. Preserve o estado de serviços, portas, sessões e dados antes de intervir. Use ambiente local ou sandbox autorizada, identidade descartável e efeitos externos isolados. Não toque em produção. Prefira instância própria e build representativo do usuário.

Confirme versão servida, alvo, prontidão, dependências, permissões, perfis e restauração possível. Elimine cache antigo e sobreposições de desenvolvimento apenas por meios legítimos. Suspenda escritas, recargas e rebuilds concorrentes. Confira saúde sem executar os critérios de produto. Se mudar a versão, refaça a preparação.

## Pacote de produto

Envie ao `qa` novo somente o cabeçalho de delegação com `ia/qa.md` e o seguinte conteúdo.

- Quem usa, o que pretende fazer e por onde entra.
- Perfil de teste disponível, estado inicial, dados fictícios e efeitos permitidos.
- Critérios observáveis numerados e superfícies obrigatórias. Para consumidor externo, contrato público.
- Canal seguro para devolver evidências, restrições de interação e condições relevantes do ambiente.

> Exemplo fictício de missão de QA
>
> Uma pessoa com conta de teste acessa `https://loja.example` com dois itens salvos. Deve conseguir remover um deles e encontrar apenas o outro ao voltar. Cancele uma remoção sem perder itens. Use só os registros desta conta.

Não entregue código, caminhos internos, diagnósticos, roteiro de cliques ou ferramenta obrigatória. Se o cliente injeta histórico que revela a implementação, descarte a sessão e use rota limpa autorizada. Se não houver, informe impedimento.

## Observar e restaurar

Confronte o retorno com cada critério. Se a sessão cair, o alvo oscilar ou os dados divergirem, estabilize e repita o trecho sem evidência. Para defeito reproduzível siga `ia/avaliacao.md`. Em nova versão repita o cenário falho e vizinhos impactados. Preserve evidência anterior só se versão, dependências e condições relevantes permanecerem equivalentes.

Ao sair, inclusive por cota ou bloqueio, restaure dados, perfis e configurações. Encerre apenas processos próprios e confira o estado original. Se houver interrupção abrupta, faça isso primeiro na retomada. Sem via operacional, proponha outra rota de QA independente. Validação assistida pelo humano pode complementar a evidência, mas não substitui o QA. Identifique a exceção e mantenha parcial o que não tiver comprovação.
