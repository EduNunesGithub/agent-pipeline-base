# Protocolo de Adoção da Pipeline

Para: Orquestrador · Quando ler: ao instalar a pipeline em um projeto novo ou existente.

Regra de ouro: nunca copie arquivos às cegas. Inspecione o destino, sonde em múltipla escolha com recomendação, consulte a documentação oficial vigente das stacks e dos provedores escolhidos, configure modelos e esforços por provedor e só materialize após aprovação do humano.

Toda pergunta ao humano neste protocolo segue `nucleo/AGENTS.md › Comunicação com o humano`: múltipla escolha com opções concretas, recomendação explícita e, quando couber personalização, opção "Outro (especificar)". Nunca pergunte em texto livre aberto.

---

## Etapa 1 · Inspeção do destino

Antes de perguntar qualquer coisa ao humano, inspecione o repositório destino sem modificar nada:

1. Identifique se é projeto novo (vazio ou apenas metadados iniciais) ou existente (com código, manifestos ou configurações).
2. Em projeto existente, levante: linguagens, frameworks, versões nos manifestos, gerenciador de pacotes, layout (app único ou monorepo), checagens já configuradas (lint, formato, tipos, testes, build), modo de execução local para QA (Web, Mobile, API pública ou CLI), `.gitattributes`, CI e configurações de agentes já presentes (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.codex/`, `.agents/`, `.agent/`, `ia/`).
3. Não pergunte ao humano nada que o repositório ou o pedido inicial já tenham respondido.

---

## Etapa 2 · Sondagem em múltipla escolha

Conduza uma rodada objetiva agrupando apenas os pontos ainda em aberto. Cada pergunta apresenta opções concretas (com base no que foi inspecionado na Etapa 1), uma recomendação marcada e, onde fizer sentido abrir customização, uma última opção "Outro (especificar)":

- **Produto e escopo:** categoria do projeto (API, Web, Mobile, Monorepo multi-app, CLI/biblioteca ou Outro), estrutura (app único ou monorepo) e módulos que nascem agora.
- **Stacks e escolhas abertas:** linguagens, frameworks, bancos/ORMs, bibliotecas-chave em aberto (como estratégia de estilização no Mobile ou adapter HTTP e ORM no backend) e restrições de plataforma.
- **Qualidade e ambiente vivo de QA:** ferramentas de lint/formato/testes, idioma de código vs. interface/documentação, ambiente local (como containers) e superfície alvo para validação viva de QA (Web, Mobile, API pública ou CLI).
- **Provedores de IA adotados:** quais provedores serão configurados no repositório (Claude Code, Codex, Antigravity ou combinação deles) e se o projeto pretende usar delegação entre provedores.
- **Meios nativos de interação para QA:** para cada provedor adotado, priorizar meios seguros já disponíveis nativamente no ambiente (navegador/plugin nativo, controle de interface, MCP já configurado ou cliente de dispositivo/HTTP/CLI) antes de propor ferramentas extras.
- **Restrições críticas:** requisitos de segurança, compliance, integrações sensíveis ou áreas legadas intocáveis.

Não encurte decisões arquiteturais importantes: uma escolha mal fechada na adoção se repete em toda tarefa futura.

---

## Etapa 3 · Pesquisa vigente e senso crítico

Etapa obrigatória tanto no modo genérico quanto no modo por templates:

1. **Documentação oficial das stacks:** consulte a documentação oficial vigente de cada framework, runtime e ferramenta principal na versão adotada (ou já instalada).
2. **Documentação oficial dos provedores de IA escolhidos:** consulte a documentação oficial vigente (e a ajuda da CLI instalada, quando disponível) de cada provedor adotado para confirmar:
   - formato e chaves aceitas nos arquivos de configuração e de subagentes;
   - carregamento hierárquico de `AGENTS.md` e eventual wrapper exigido pelo provedor;
   - modelos e níveis de esforço realmente disponíveis na versão vigente;
   - nomes exatos de ferramentas e regras de bloqueio de escrita (evitando listas fechadas rígidas que quebrem diferenças de SO ou travem subagentes);
   - mecanismo oficial de execução não interativa para delegação entre provedores (`nucleo/delegacao-externa.md`);
   - meios nativos de interação com a aplicação rodando para o `qa`.
3. **Se usar `templates/`:** leia `templates/README.md` e cada camada aplicável, reavaliando criticamente cada regra contra a documentação oficial vigente (APIs que evoluíram, suporte a configuração em TypeScript, conflitos com escolhas da sondagem).
4. **Se for adoção genérica (fora de `templates/`):** use `templates/` apenas como referência de rigor e organização, pesquisando as convenções idiomáticas oficiais da stack alvo (pastas, tipagem, erros, validação de fronteiras, ambiente, checagens estáticas e segurança).
5. **Mesclagem sem empilhamento e poda pelo linter:**
   - quando uma camada específica endurece uma regra universal (como `TS-06` sobre `U-05` ou `NST-06` sobre `U-03`), a regra específica substitui a universal no destino;
   - toda regra garantida 100% de forma determinística por linter, compilador ou checagem automática sem exceção caso a caso é podada do texto ao materializar `ia/regras/`.

---

## Etapa 4 · Configuração de modelos e esforços por provedor

Com a lista real de modelos e níveis de esforço levantada na Etapa 3, configure explicitamente com o humano o **modelo e o esforço de cada um dos 5 subagentes** (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`) para **cada provedor adotado**.

Para cada provedor adotado, faça uma pergunta em múltipla escolha com recomendação:

1. **Perfil equilibrado (Recomendado):** exibe o mapeamento completo sugerido de modelo + esforço para os 5 papéis daquele provedor.
2. **Perfil de máxima profundidade:** prioriza modelos e esforços mais altos nos papéis críticos.
3. **Perfil econômico/rápido:** prioriza menor latência e custo nos executores.
4. **Personalizar papel a papel:** abre perguntas em múltipla escolha individuais para definir modelo e esforço de cada um dos 5 subagentes.

Sobre assimetrias entre provedores:

- Onde o formato de arquivo do subagente suporta campos separados de modelo e esforço (confirmado na Etapa 3), grave ambos diretamente nos arquivos do adaptador substituindo `<modelo-...>` e `<esforco-...>`.
- Onde o formato de arquivo do subagente não oferecer campo separado de esforço, registre o esforço acordado em `ia/fatos.md › Provedores configurados` (ou no identificador de modelo quando o provedor embutir o esforço nele) para uso na sessão e em delegações externas. Nunca invente chaves não documentadas.

---

## Etapa 5 · Plano de adoção

Antes de criar ou alterar qualquer arquivo no destino, apresente um resumo objetivo e peça confirmação em múltipla escolha com recomendação (aprovar e materializar / ajustar pontos específicos / cancelar):

1. **Arquitetura de `ia/`:** camadas e arquivos/subpastas de `ia/regras/`, isolamento de contexto (app único vs. `AGENTS.md` aninhados em monorepo) e mapeamento por gatilho.
2. **Revisões críticas e podas:** ajustes em relação aos templates por evolução da stack, substituições entre camadas e regras podadas por checagem determinística.
3. **Checagens e protegidos:** comandos do portão obrigatório, normalização LF em `.gitattributes` e lista inicial de caminhos protegidos em `ia/fatos.md`.
4. **Provedores, modelos, esforços e QA:** mapeamento final dos 5 agentes em cada provedor adotado, meios seguros de interação e nível efetivo de isolamento do `qa` por provedor (`técnico + contextual + contratual` ou `contextual + contratual`, priorizando meios nativos e ativando bloqueios técnicos compatíveis com a operação viva).
5. **Choques de convenção (projeto existente):** para cada padrão consolidado no código que diverge de uma regra proposta, apresente pergunta em múltipla escolha com recomendação: adotar a regra e registrar o código antigo como dívida, ou adaptar a regra ao padrão já consolidado.

Só avance para a Etapa 6 após aprovação explícita do humano.

---

## Etapa 6 · Materialização no destino

### 6.1 Estrutura base no destino

Materialize apenas o que o projeto usa. Nunca copie `ADOCAO.md` nem templates de stacks não adotadas para dentro do projeto destino:

```text
<projeto-destino>/
├── .gitattributes             # Normalização `* text=auto eol=lf` (evita falhas CRLF/Prettier)
├── AGENTS.md                  # Adaptado de `nucleo/AGENTS.md`
├── CLAUDE.md                  # De `nucleo/CLAUDE.md` (se adotar Claude Code)
├── .claude/                   # De `nucleo/adaptadores/claude/` (se adotar Claude Code)
├── .codex/                    # De `nucleo/adaptadores/codex/` (se adotar Codex)
├── .agents/                   # De `nucleo/adaptadores/antigravity/` (se adotar Antigravity)
└── ia/
    ├── README.md              # Adaptado de `nucleo/README-pipeline.md`
    ├── fluxo.md               # De `nucleo/fluxo.md`
    ├── delegacao-externa.md   # De `nucleo/delegacao-externa.md`
    ├── implementador.md       # De `nucleo/implementador.md`
    ├── revisor.md             # De `nucleo/revisor.md`
    ├── revisao.md             # De `nucleo/revisao.md`
    ├── qa.md                  # De `nucleo/qa.md` (fonte única lida pelo `qa`)
    ├── validacao-qa.md        # De `nucleo/validacao-qa.md`
    ├── protecao.md            # De `nucleo/protecao.md`
    ├── manutencao.md          # De `nucleo/manutencao.md`
    ├── fatos.md               # Preenchido com provedores, checagens, QA e protegidos
    ├── pendencias.md          # Começa vazio (ou com migrações de dívida aprovadas)
    ├── mapa.md                # Ou `ia/mapas/<escopo>.md` em monorepos
    └── regras/                # Princípios universais + camadas aplicáveis mescladas e podadas
```

### 6.2 Monorepos e projetos multi-stack

- Organize `ia/regras/` em arquivos ou subpastas coesas por escopo e assunto (como `base/`, `api/`, `mobile/`), sem fundir assuntos desconexos num único arquivo extenso.
- Crie um Mapa de Capacidades por escopo em `ia/mapas/`, seguindo `nucleo/modelos/mapa.md`.
- Crie `AGENTS.md` (e `CLAUDE.md` importando `@AGENTS.md`, se usar Claude Code) na raiz de cada app ou pacote relevante a partir de `nucleo/modelos/subescopo-AGENTS.md`, roteando arquivos especializados (UI, dependências, ferramentas, dados) por gatilho explícito.

### 6.3 Projeto novo

- Configure primeiro a base do projeto (manifestos, lockfile, `.gitattributes`, lint, formato, tipos, testes e estrutura inicial) seguindo a documentação vigente.
- Impeça geradores ou CLIs de sobrescreverem `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.agents/` ou `ia/`, conferindo a saída antes de aceitar.
- Escreva o `README.md` raiz focado exclusivamente em pré-requisitos, instalação, execução local e checagens (`U-09`).
- Deixe `ia/pendencias.md` vazio e remova integralmente a seção `## Modelo de referência` do Mapa de Capacidades materializado.

### 6.4 Projeto existente

1. **Fatos conferidos:** teste os comandos reais de lint, formato, tipo, teste e build antes de registrá-los em `README.md` e `ia/fatos.md`.
2. **Checagens ausentes:** se faltar checagem essencial, proponha instalá-la em múltipla escolha ou registre em `ia/pendencias.md` se adiada.
3. **Dívida registrada:** onde uma regra nova divergir do legado aprovado como dívida, registre a pasta ou área em `Dívida registrada:` na regra (agrupando por pasta). Nunca migre dívida fora do escopo automaticamente.
4. **Formas duplicadas:** se duas formas convivem para a mesma necessidade, feche em múltipla escolha qual é a oficial e marque a antiga como dívida.
5. **Mapa de Capacidades inicial:** preencha apenas capacidades reais existentes em 1 linha cada, removendo a seção `## Modelo de referência`.

---

## Etapa 7 · Verificação final

Confira todos os itens antes de concluir a adoção:

- [ ] `.gitattributes` garante finais de linha `LF` compatíveis com o formatador e consta em `ia/fatos.md › Caminhos protegidos`.
- [ ] `AGENTS.md` raiz contém apenas governança global, regra de comunicação e roteamento por gatilho, sem regras específicas de stack.
- [ ] `ia/regras/` está dividido por assuntos coesos, sem regras duplicadas entre camadas e sem repetir regras 100% garantidas por ferramenta estática.
- [ ] Nenhum template de stack não utilizada nem `ADOCAO.md` foi copiado para o destino.
- [ ] Todos os caminhos, títulos, seções (`arquivo › seção`) e IDs de regras citados existem e batem exatamente.
- [ ] Nenhuma configuração de permissão de provedor adiciona prompts interativos de aprovação para edição de arquivos de configuração (`ia/protecao.md`).
- [ ] Todos os adaptadores adotados espelham os mesmos 5 agentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`), com modelos e esforços confirmados com o humano, sem chaves ignoradas pelo provedor e sem instruções fixas de ferramenta externa divergentes de `ia/fatos.md`.
- [ ] Em cada adaptador adotado, o `qa` aponta diretamente para a fonte única `ia/qa.md` e mantém acesso operacional funcional para ler `ia/qa.md` e operar a aplicação real.
- [ ] **Verificação operacional viva mínima do QA:** confirmado na prática em cada adaptador adotado que o `qa` lê `ia/qa.md` e consegue observar/interagir com a superfície alvo — ou, em projeto novo ainda sem superfície executável, registrado o compromisso de executar essa conferência assim que a superfície inicial subir.
- [ ] O Mapa de Capacidades lista apenas capacidades reais (sem `## Modelo de referência`).
- [ ] `ia/fatos.md` registra apenas comandos testados, provedores configurados (por provedor e por papel), dados reais de `Ambiente de QA` (meios verificados e nível efetivo de isolamento por provedor, sem segredos) e caminhos protegidos, com `Estado da pipeline` atualizado de `em adoção` para `em uso`.
- [ ] As checagens completas do projeto passam no estado final.
