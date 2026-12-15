# Manutenção da Pipeline e Controle Anti-Inchaço

Para: Orquestrador · Quando ler: apenas quando surgir gatilho real de alteração na pipeline (congelada por padrão).

A pipeline permanece congelada durante o trabalho normal de produto. Regras e documentos só existem para prevenir erros reais que o código e as ferramentas estáticas ainda não evitam.

> Por quê: arquivos de instrução que crescem a cada tarefa acumulam ruído, elevam o custo de contexto e derrubam a obediência às regras que realmente importam.

## 1. Regra do congelamento

Nunca crie, amplie ou edite regras, alertas, checklists ou guias da pipeline por iniciativa própria.

Documentação espontânea no repositório também é proibida: nunca crie guias, documentos de arquitetura ou resumos de implementação sem pedido explícito do humano.

### Únicos gatilhos válidos

- **Instrução duradoura ou correção explícita do humano** ("a partir de agora sempre X", "nunca faça Y"): já aprovada pelo pedido; aplique apenas a regra ou ajuste pedido.
- **Atualização estritamente factual** (novo comando verificado, novo caminho protegido, provedor/modelo ou ambiente de QA atualizado, nova capacidade macro criada, movida ou removida): o orquestrador atualiza apenas `ia/fatos.md` ou 1 linha na seção correspondente do Mapa de Capacidades e declara na entrega.
- **Referência quebrada** (link, caminho, seção ou ID alterado em refatoração): o orquestrador corrige apenas a referência e declara na entrega.
- **Falha recorrente da pipeline** (mesmo erro aconteceu 2+ vezes ou uma instrução causou quebra comprovada): passe pela escada de remédios abaixo e leve como proposta ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`), nunca aplicando em silêncio.

## 2. Escada de remédios

Quando houver um gatilho real de melhoria ou reparo, aplique o primeiro remédio que resolve a causa raiz, nesta ordem estrita:

1. **Nada:** foi erro isolado que as checagens, a revisão ou o QA já pegaram. Não altere a pipeline.
2. **Menos texto:** a regra já existia, mas estava ambígua, duplicada, obsoleta ou contraditória. Reescreva com mais clareza ou remova o excesso.
3. **Checagem determinística ou código:** se linter, compilador ou teste de arquitetura puder bloquear o erro sem exceção caso a caso, proponha criar a checagem e pode ou remova o texto da regra.
4. **Reposicionamento:** a regra existia, mas não estava no escopo certo para ser lida na hora certa. Ajuste o roteamento em `AGENTS.md` (raiz ou de app/pacote), sem duplicar texto.
5. **Texto novo (último recurso):** só entra se passar no Teste das 3 Perguntas abaixo.

### Teste das 3 Perguntas

Uma regra nova só entra em `ia/regras/` se responder sim às três perguntas:

1. Um implementador competente que lê o código real, a árvore de pastas e a documentação oficial da stack ainda erraria sem esta regra?
2. Nenhuma ferramenta determinística (lint, tipos, teste) consegue bloquear o erro a custo razoável?
3. Nenhuma regra existente já cobre o ponto (podendo apenas ser clarificada)?

## 3. Organização, coesão e paridade entre adaptadores

A pipeline não usa tetos numéricos arbitrários de linhas, pois cortes artificiais truncam o raciocínio e obscuram o contrato. O controle anti-inchaço segue coesão, escopo e ausência de redundância:

- **`AGENTS.md` raiz:** concentra apenas papéis, comunicação com o humano, leis invioláveis, precedência e roteamento mínimo. Nenhuma regra específica de linguagem ou framework mora nele.
- **`AGENTS.md` de app ou pacote (em monorepos):** guarda apenas ponteiros por gatilho para as regras locais, o mapa do escopo, fronteira de contexto e comandos de checagem daquele pacote.
- **Arquivos em `ia/regras/`:** organizados por assunto e escopo coeso (por exemplo, `ia/regras/base/`, `ia/regras/api/`, `ia/regras/mobile/`), em arquivos finos em vez de misturar camadas diferentes num único documento extenso.
- **Poda contínua:** sempre que uma regra virar checagem automática sem exceção ou perder objeto, remova-a. Nunca sacrifique clareza para economizar linhas, nem mantenha texto redundante.
- **Mapa de Capacidades:** granularidade macro (1 linha por capacidade e pasta de entrada), particionado por app ou pacote em monorepos.
- **Paridade entre adaptadores (`.claude/`, `.codex/`, `.agents/`):** todos os adaptadores adotados mantêm os mesmos 5 subagentes (`executor-rapido`, `executor-padrao`, `executor-avancado`, `revisor`, `qa`), apontam o `qa` diretamente para a fonte única `ia/qa.md` (sem duplicar o contrato no adaptador), refletem os modelos e esforços registrados em `ia/fatos.md › Provedores configurados` e preservam via operacional verificada e nível efetivo de isolamento do `qa` registrados em `ia/fatos.md › Ambiente de QA`. Nunca fixe no texto de um adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`; qualquer alteração de meio operacional, isolamento efetivo ou configuração revisa todos os adaptadores adotados em conjunto.

## 4. Padrão de escrita em texto puro

Todo documento e toda regra escrita ou revisada no repositório prioriza leitura limpa em texto puro (terminal, editor e agente):

- **ID estável nas regras:** use `### <PREFIXO>-<NN> · <Nome curto>`. Um ID removido nunca é reutilizado.
- **Hierarquia rasa:** limite títulos a `#`, `##` e `###` (evite `####`).
- **Prosa direta e escaneável:** frases curtas em português do Brasil, parágrafos breves e negrito moderado. Nunca embole listas de funções, APIs, extensões, comandos ou caminhos no meio de parágrafos corridos.
- **Sem tabelas largas:** use tabelas apenas quando todas as células forem curtas; para descrições ricas, prefira listas estruturadas com marcadores claros.
- **Metadados sob demanda:** em regras, use marcadores (`Quando se aplica:`, `Como aplicar:`, `Exceções:`, `Verificação:`, `Dívida registrada:`) somente quando agregarem valor real, com subtópicos para listas técnicas.
- **Justificativa separada:** use `> Por quê: ...` apenas quando a razão não for óbvia, separando obrigação de racional.
- **Blocos isolados:** exemplos de código, árvores de pastas e comandos ficam sempre em blocos cercados próprios.
- **Fonte única:** defina cada contrato em um único lugar e referencie por `arquivo › seção`, sem repetir o texto em outros documentos.

## 5. Mudanças que exigem aprovação do humano

Mesmo diante de falha recorrente, leve como proposta ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`) e registre em `ia/pendencias.md` até a decisão qualquer mudança que:

- adicione nova obrigação, altere o rigor de uma regra existente ou remova uma regra;
- transforme em dívida código que hoje cumpre as regras;
- altere as bibliotecas acordadas ou `AGENTS.md › Leis invioláveis`;
- altere provedores, modelos, esforços, ferramentas, permissões ou o nível efetivo de isolamento do `qa` nos adaptadores (`.claude/`, `.codex/`, `.agents/`) ou em `ia/fatos.md` fora de acordo explícito.
