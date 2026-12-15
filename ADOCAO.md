# Adoção guiada

Use este roteiro no catálogo. Faça a instalação a partir da sessão principal. Não copie este manual para o projeto.

## Etapa 1 · Reconhecer o destino

Confirme raiz, limites autorizados e estado de trabalho. Leia instruções e decisões existentes, manifestos, versões, estrutura, contratos públicos, testes, automação e documentação operacional. Identifique produtos, pacotes compartilhados, consumidores, comandos reais e superfícies de validação. Não leia segredos. Preserve trabalho local e descreva conflitos específicos antes de substituir qualquer convenção.

- **Projeto novo** — Defina produto mínimo, plataformas, restrições e stack com o humano. Instale só camadas confirmadas. Sem código, marque verificações e QA como pendentes até a primeira fundação executável.
- **Projeto existente** — Faça inventário das convenções e rode a linha de base segura. Preserve comandos, instruções úteis e integrações. Diferencie dívida de decisão vigente. Não reformate o legado.
- **Pipeline anterior** — Compare por obrigação. Migre decisões, mapa, proteções e pendências válidas. Resolva referências e peça autorização para retirar arquivos substituídos.
- **Ampliação** — Identifique o novo escopo e os consumidores atingidos. Reabra apenas decisões alteradas. Preserve perfis, rotas e regras independentes.

A adoção não autoriza criar aplicação, trocar tecnologia, instalar dependências ou migrar dados por conta própria. Se a fundação também foi pedida, faça-a pelo fluxo instalado com executor avançado. A primeira tarefa real já passa pela seleção de equipe. Siga a integração de fundação em `ia/fluxo.md`.

## Etapa 2 · Fechar decisões em conjunto

Apresente um diagnóstico curto e uma recomendação por decisão material. Confirme escopos, dependências aceitas, convenções incompatíveis, efeitos permitidos em QA e limites de compartilhamento. Use [Provedores](PROVEDORES.md) para acordar modelos e esforços recentes por papel em cada provedor. Diferencie seleção durável de perfil e escolha da equipe por conversa.

Agrupe dúvidas que só o humano resolve. Não peça que descubra o que o repositório, a ajuda local ou a documentação oficial já informam. Nunca use API paga ou excedente. Obtenha autorização antes de consumir franquia.

## Etapa 3 · Compor regras técnicas

Comece pelas [regras universais](nucleo/ia/regras/base/universais.md). Consulte o [índice](templates/README.md) e o README de cada camada aplicável. Confira nas fontes primárias a versão real, compatibilidade entre ferramentas e idiomatismo das convenções. Adapte os arquivos normativos e descarte os guias de seleção.

- **Web Next.js isolada** — Universais + TypeScript + Next.js Web.
- **Mobile e API em monorepo TS** — Universais + TypeScript + monorepo na base comum. React Native no mobile e NestJS na API.
- **Pacote compartilhado** — Base compatível e regras próprias de contrato, exportação, consumo e build. Não herda framework do consumidor.
- **Outro ecossistema** — Universais + módulo local de linguagem e ferramentas + módulo idiomático de cada framework.

Em monorepo misto, mantenha só o universal na base global. Aplique TypeScript apenas onde usado. Em cada módulo novo defina uma árvore canônica, fronteiras e sentido de dependências, unidade por arquivo, nomes, imports, erros, validação, dados, testes, bibliotecas autorizadas, referências ao README operacional e UX quando pertinente. Mostre pelo menos um caminho real por papel e como detectar violação. Siga o padrão de [manutenção](nucleo/ia/manutencao.md).

Elimine contradições na origem. Siga os critérios de composição do índice e ajuste referências de regras removidas. Não use o catálogo para justificar uma alteração incompatível com decisão vigente.

## Etapa 4 · Materializar

Use [Manutenção](nucleo/ia/manutencao.md) e [Exemplos](nucleo/ia/exemplos.md) para preencher os modelos. Mantenha os exemplos fictícios somente no guia isolado. Escreva cada registro a partir do projeto. Resolva alternativas de bibliotecas e retire instruções de adoção dos módulos instalados.

Mescle por conteúdo, sem sobrescrita ampla. Todos os caminhos de operação partem da raiz do destino.

- `nucleo/AGENTS.md` e `nucleo/ia/` — `AGENTS.md` e `ia/`.
- `nucleo/CLAUDE.md` — `CLAUDE.md` para Claude.
- `modelos/fatos.md` e `modelos/provedores.md` — `ia/fatos.md` e `ia/provedores.md` preenchidos.
- `modelos/mapa.md` — `ia/mapa.md` ou `ia/mapas/<escopo>.md` por escopo, sem cópia global.
- `modelos/escopo.md` — `AGENTS.md` local em cada app e pacote. Para Claude, adicione a importação local em `CLAUDE.md`.
- `modelos/pendencias.md` — `ia/pendencias.md` só quando existir pendência real.
- **Módulos técnicos selecionados** — `ia/regras/base/` para os comuns e `ia/regras/<escopo>/` para os locais.
- **Perfis e ajustes nativos** — Conforme [Provedores](PROVEDORES.md).

Em projeto único, indique em fatos o módulo técnico da aplicação. Em monorepo, indexe ali cada raiz, regra e mapa. Inclua fluxos de consumo entre pacotes. Evite colisões entre arquivos de mesmo nome. Identifique as pastas responsáveis no mapa inicial pela leitura do código. Não crie diretórios de capacidades futuras.

## Etapa 5 · Demonstrar prontidão

- Confira todos os caminhos relativos, importações locais, precedência de instruções, regras especializadas, nomes dos cinco papéis e ausência de marcadores.
- Execute comandos seguros por escopo e completos. Compare com a linha de base. Confira que uma falha real não fica oculta por filtro, cache ou ausência de testes.
- Registre as rotas configuradas conforme [Provedores](PROVEDORES.md). Deixe a prova de execução e de acesso a cada superfície para o primeiro uso real autorizado.
- Inspecione o diff de adoção e confirme preservação do projeto. Entregue escopos ativos, escolhas aprovadas, verificações executadas, rotas comprovadas e lacunas com condição para resolução.

Só declare pronta a combinação demonstrada. Sem aplicativo, descreva a base como instalada e a validação como pendente. Ao adicionar app, pacote, linguagem ou provedor, repita o roteiro apenas para o impacto identificado e confira novamente a integração.
