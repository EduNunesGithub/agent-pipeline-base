# Protocolo de Adoção da Pipeline

Este protocolo guia a IA que vai adotar a pipeline em um projeto destino — novo ou existente, usando templates prontos ou partindo do modo genérico para qualquer stack.

**Regra de ouro da adoção:** nunca copie arquivos cegamente. Sempre sonde o projeto, pesquise a documentação oficial atual das stacks envolvidas, questione se cada regra faz sentido para o ecossistema e valide o plano com o humano antes de gerar arquivos no destino.

---

## Etapa 1 · Inspeção inicial do destino

Antes de fazer perguntas ao humano, inspecione o repositório destino (sem modificar nada):

1. Verifique se é um **projeto novo** (repositório vazio ou apenas com metadados iniciais) ou um **projeto existente** (já há código, manifestos ou configurações).
2. Se for existente, identifique rapidamente: linguagens, frameworks, versões instaladas nos manifestos, gerenciador de pacotes, estrutura de pastas (app único vs. monorepo), ferramentas de lint/formatação/testes, como a aplicação roda localmente (servidor, Docker, emulador, contrato público/CLI), CI e instruções, capacidades nativas de interação, plugins ou MCPs de agentes já existentes (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.codex/`, `.agents/`).
3. Não faça ao humano perguntas que o repositório já responde.

---

## Etapa 2 · Sondagem estruturada com o humano

Conduza **uma rodada objetiva** de perguntas agrupadas (com opções e recomendação quando couber), cobrindo apenas o que ainda está em aberto:

| Bloco | O que precisa ficar claro |
| :--- | :--- |
| **Produto e escopo** | O que o projeto resolve, se é app único ou monorepo, e quais módulos ou apps nascem agora |
| **Stacks e arquitetura** | Linguagens, frameworks, bancos/ORMs, bibliotecas-chave (como estilização no Mobile, adapter HTTP e ORM no NestJS) e restrições de plataforma |
| **Qualidade e convenções** | Preferências fortes de estilo, ferramentas de lint/formatação/testes, idioma do código vs. interface/documentação, ambiente local (como Docker) e como a aplicação é executada/acessada para validação viva de QA (Web, Mobile, API ou CLI) |
| **Ferramentas de IA** | Quais ferramentas o humano usa no projeto (Claude Code, Codex, Antigravity ou outra), quais modelos atuais devem mapear para `executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor` e `qa`, e quais meios seguros de interação com a aplicação rodando já estão disponíveis nativamente em cada ferramenta adotada (capacidade nativa de navegador/plugin, controle nativo de interface/computador, MCP/plugin já configurado ou ferramenta de superfície/dispositivo/HTTP/CLI) — sondando sempre os meios nativos antes de propor a instalação de MCPs ou ferramentas extras |
| **Restrições críticas** | Requisitos de segurança, compliance, integrações sensíveis ou partes legadas intocáveis |

- Se o humano já respondeu parte disso no pedido inicial, não repita a pergunta.
- Não omita decisões importantes só para encurtar a sondagem: uma escolha arquitetural mal definida aqui se replica em todas as tarefas futuras.

---

## Etapa 3 · Pesquisa atual e senso crítico vivo

Esta etapa é **obrigatória nos dois modos** — tanto na adoção genérica quanto na adoção com templates prontos.

1. **Consulte a documentação oficial atual** de cada framework, runtime e ferramenta principal na versão que será adotada (ou já instalada no projeto existente).
2. **Consulte também a documentação atual das ferramentas de IA escolhidas** (Claude Code, Codex, Antigravity ou outra) para confirmar formato de configuração, carregamento hierárquico de `AGENTS.md`, subagentes, capacidades nativas de interação, bloqueio cirúrgico de ferramentas para isolamento proporcional do `qa` (sem paralisar sua via operacional) e nomes válidos de modelos.
3. **Se estiver usando templates de `templates/`:** leia `templates/README.md` e cada camada aplicável, mas **reavalie criticamente** toda regra e convenção:
   - Alguma biblioteca recomendada evoluiu, mudou API ou foi substituída por recurso nativo do framework?
   - Alguma ferramenta passou a suportar `.ts` (ou perdeu suporte) na versão atual?
   - Alguma regra conflita com as convenções idiomáticas do framework ou com as escolhas da sondagem?
4. **Se for adoção genérica (stack fora de `templates/`):**
   - Use `templates/` como **referência de rigor, organização e padrão de escrita** — nunca copiando regras específicas de TypeScript, React ou NestJS para outra linguagem.
   - Pesquise as melhores práticas idiomáticas da stack alvo: organização de pastas, tipagem, tratamento de erros, validação nas fronteiras, variáveis de ambiente, checagens estáticas determinísticas (linter, formatador, verificador de tipos, analisador de código morto, testes) e segurança.
5. **Mesclagem inteligente e princípio "Contexto vs. Lei":**
   - **Substituição sem empilhamento:** quando uma camada específica endurecer ou especializar uma regra universal (por exemplo, `TS-06` de zero comentários sobre `U-05`), a regra específica **substitui** a universal no destino — nunca mantenha duas regras concorrentes ou redundantes lado a lado.
   - **Poda pelo linter:** toda regra que ficar 100% garantida de forma determinística por linter, compilador ou checagem automática, sem necessidade de julgamento caso a caso, deve ser **podada do texto** ao materializar `ia/regras/` no destino. Mantenha em texto apenas o que exige critério humano/arquitetural ou exceções explícitas.

---

## Etapa 4 · Plano de adoção (validação com o humano)

Antes de criar ou alterar qualquer arquivo no destino, apresente um resumo objetivo para aprovação do humano contendo:

1. **Arquitetura da pipeline no destino:** quais camadas e arquivos/subpastas de `ia/regras/` serão materializados e como o contexto será isolado (projeto único vs. `AGENTS.md` aninhados em monorepo).
2. **Adaptações, mesclagens e revisões críticas:** ajustes feitos em relação aos templates (por evolução de versão, substituição de regras universais ou poda pelo linter) — ou, no modo genérico, o conjunto de regras e ferramentas propostas.
3. **Checagens determinísticas e caminhos protegidos:** quais comandos entram como portão obrigatório e quais caminhos ficam declarados como protegidos em `ia/fatos.md`.
4. **Mapeamento de agentes, modelos e prontidão operacional de QA:** os 3 níveis de executores (`executor-rapido`, `executor-padrao`, `executor-avancado`), o `revisor` (caixa-branca) e o `qa` (caixa-preta) nos adaptadores das ferramentas escolhidas, com modelos/esforços confirmados, meios seguros de interação escolhidos **por adaptador** (priorizando capacidades nativas já disponíveis antes de propor MCPs ou ferramentas extras; adaptadores diferentes podem usar meios diferentes sob o mesmo contrato), bloqueios cirúrgicos aplicados e o **nível efetivo de isolamento** (`técnico + contextual + contratual` ou `contextual + contratual`) a registrar em `ia/fatos.md`.
5. **Em projeto existente — choques de convenção:** lista de padrões consistentes já presentes no código que divergem das regras propostas, pedindo escolha para cada um:
   - adotar a regra e registrar o código antigo como dívida; ou
   - adaptar a regra ao padrão já consolidado no projeto.

Só avance para a Etapa 5 após aprovação do humano.

---

## Etapa 5 · Materialização no projeto destino

### 5.1 O que sempre vai para o destino

Materialize **apenas** o que o projeto usa (nunca copie templates de stacks não adotadas nem o `ADOCAO.md` para dentro do projeto destino):

```text
<projeto-destino>/
├── AGENTS.md                  # Adaptado de `nucleo/AGENTS.md`
├── CLAUDE.md                  # Adaptado de `nucleo/CLAUDE.md` (se usar Claude Code)
├── .claude/                   # Adaptado de `nucleo/adaptadores/claude/` (se usar Claude Code)
├── .codex/                    # Adaptado de `nucleo/adaptadores/codex/` (se usar Codex)
├── .agents/                   # Adaptado de `nucleo/adaptadores/antigravity/` (se usar Antigravity)
└── ia/
    ├── README.md              # Adaptado de `nucleo/README-pipeline.md`
    ├── fluxo.md               # De `nucleo/fluxo.md`
    ├── implementador.md       # De `nucleo/implementador.md`
    ├── revisor.md             # De `nucleo/revisor.md`
    ├── revisao.md             # De `nucleo/revisao.md`
    ├── qa.md                  # De `nucleo/qa.md`
    ├── validacao-qa.md        # De `nucleo/validacao-qa.md`
    ├── protecao.md            # De `nucleo/protecao.md`
    ├── manutencao.md          # De `nucleo/manutencao.md`
    ├── fatos.md               # Preenchido com fatos, checagens, ambiente de QA e protegidos do destino
    ├── pendencias.md          # Começa vazio (ou com migrações de dívida aprovadas)
    ├── mapa.md                # (ou `ia/mapas/<escopo>.md` em monorepos)
    └── regras/                # Arquivos ou subpastas coesas por assunto/escopo
```

### 5.2 Organização em monorepos (ou projetos multi-stack)

- Organize `ia/regras/` em **arquivos ou subpastas coesas por escopo e assunto** (por exemplo, `ia/regras/base/`, `ia/regras/api/` e `ia/regras/mobile/`), sem fundir assuntos distintos em um único arquivo extenso apenas para reduzir o número de arquivos.
- Crie um Mapa de Capacidades por escopo em `ia/mapas/` (por exemplo, `compartilhado.md`, `api.md`, `mobile.md`), estruturado em seções semânticas conforme `nucleo/modelos/mapa.md`.
- Crie `AGENTS.md` (e `CLAUDE.md` importando `@AGENTS.md`, se usar Claude Code) na raiz de cada app ou pacote relevante a partir de `nucleo/modelos/subescopo-AGENTS.md`, apontando apenas para as regras, o mapa e os comandos daquele escopo.

### 5.3 Cuidados em projeto novo

- Configure primeiro a base do projeto (manifestos, lock, lint, formatação, tipos, checagens estáticas e estrutura inicial) seguindo a documentação das versões escolhidas.
- Quando geradores ou CLIs de framework criarem arquivos, impeça que sobrescrevam `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.agents/` ou `ia/` — e revise a saída antes de aceitar.
- Escreva um `README.md` na raiz focado **exclusivamente** em pré-requisitos, instalação, execução local, produção local e checagens (fonte única para humanos e agentes).
- Mantenha `ia/pendencias.md` vazio e o Mapa de Capacidades apenas com as capacidades já existentes (removendo integralmente a seção `## Modelo de referência` com exemplos fictícios).

### 5.4 Cuidados em projeto existente

- Faça o inventário do código existente antes de começar novas tarefas de produto:
  1. **Fatos reais:** confira comandos de build, lint, tipo e teste no `README.md` e em `ia/fatos.md`; nunca presuma comando sem testar.
  2. **Checagens ausentes:** se faltar checagem essencial (tipo, lint, formato), proponha instalá-la ou registre como pendência aprovada.
  3. **Dívida registrada:** onde o humano optou por adotar uma regra nova que o código antigo ainda descumpre, registre a pasta ou área no campo de dívida da regra (agrupando por pasta quando houver muitos arquivos). Nunca migre dívida fora do escopo automaticamente.
  4. **Formas duplicadas:** se o projeto já faz a mesma coisa de duas maneiras, defina com o humano qual é a oficial e marque a antiga como dívida.
  5. **Mapa de Capacidades inicial:** popule `ia/mapa.md` (ou `ia/mapas/<escopo>.md`) agrupado por seções semânticas (como funcionalidades, blocos reutilizáveis e integrações), removendo a seção `## Modelo de referência` com exemplos fictícios e listando cada capacidade macro real em 1 linha com sua pasta de entrada, sem descrever código.

---

## Etapa 6 · Verificação final da adoção

Antes de dar a adoção como concluída, confira todos os itens:

- [ ] `AGENTS.md` raiz contém apenas governança global e roteamento de contexto, sem regras específicas de uma única stack.
- [ ] `ia/regras/` está organizado por assuntos coesos, sem regras duplicadas entre camadas e sem repetir regras 100% garantidas por linter sem exceção.
- [ ] Nenhum template de stack não utilizada foi copiado para o destino.
- [ ] Todos os caminhos, títulos e IDs de regras citados entre os arquivos existem e batem exatamente.
- [ ] `.claude/settings.json` (se adotado) não contém regras `Edit(...)` em `permissions.ask`.
- [ ] Os adaptadores adotados (`.claude/`, `.codex/`, `.agents/`) estão espelhados nos mesmos 5 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`), com modelos válidos confirmados e sem fixar no texto dos adaptadores instruções de ferramenta externa que divirjam de `ia/fatos.md`.
- [ ] Em cada adaptador adotado, o agente `qa` aplica bloqueio cirúrgico (mutação do repositório bloqueada e busca/leitura dedicada de código bloqueada onde suportado sem quebrar a operação ou a inspeção de capturas próprias), mantém via operacional ativa e tem o espelho operacional do contrato sincronizado com `ia/qa.md`.
- [ ] **Verificação operacional viva mínima do QA:** em cada adaptador adotado, foi confirmado na prática (sem depender de scripts de validação) que o perfil `qa` consegue observar e interagir com a superfície alvo — ou, em projeto novo ainda sem superfície executável, ficou registrado o compromisso de executar essa verificação assim que a superfície inicial subir.
- [ ] O Mapa de Capacidades materializado no destino contém apenas capacidades reais (sem a seção `## Modelo de referência` com exemplos fictícios).
- [ ] `ia/fatos.md` lista apenas comandos testados, os dados reais de `Ambiente de QA (validação viva)` — incluindo meios de interação por adaptador, nível efetivo de isolamento, preparação/restauração de estado e eventuais interferências de build ou limitações de ambiente (sem segredos) — e os caminhos protegidos do projeto (incluindo as pastas das ferramentas de IA adotadas), e teve `Estado da pipeline` atualizado de `em adoção` para `em uso`.
- [ ] As checagens completas do projeto passam no estado final.
