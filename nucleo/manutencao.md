# Manutenção da Pipeline e Controle Anti-Inchaço

A pipeline é **congelada por padrão** durante o trabalho normal de produto. Regras e documentos só existem para evitar erros reais que o código e as ferramentas estáticas ainda não evitam.

> **Por quê:** arquivos de instrução que crescem a cada tarefa acumulam ruído, elevam o custo de inferência e derrubam a taxa de obediência às regras que realmente importam.

---

## 1. Regra do congelamento

O orquestrador **nunca** cria, amplia ou edita regras, alertas, checklists ou guias por iniciativa própria (por exemplo, "achei útil documentar essa decisão" ou "seria bom adicionar uma recomendação preventiva").

**Documentação espontânea no repositório também é proibida:** não crie guias, documentos de arquitetura ou resumos de implementação sem pedido explícito do humano.

### Únicos gatilhos válidos para alterar `ia/` ou arquivos raiz da pipeline

| Gatilho | Quem aprova | O que pode mudar |
| :--- | :--- | :--- |
| **Instrução duradoura ou correção explícita do humano** ("a partir de agora sempre X", "nunca faça Y") | Já aprovado pelo pedido | A regra ou instrução pedida |
| **Atualização estritamente factual** (novo comando verificado, novo caminho protegido, nova capacidade macro criada, movida ou removida) | Orquestrador, declarando na entrega | `ia/fatos.md` ou 1 linha na seção correspondente do Mapa de Capacidades |
| **Referência quebrada** (link, caminho ou ID alterado em refatoração) | Orquestrador, declarando na entrega | Apenas a correção da referência |
| **Falha recorrente da pipeline** (mesmo erro aconteceu 2+ vezes ou instrução causou quebra comprovada) | **Proposta ao humano** (nunca aplicar em silêncio) | Ajuste proposto após passar pela escada de remédios abaixo |

---

## 2. Escada de remédios (do melhor ao último recurso)

Quando houver um gatilho real de melhoria ou reparo, aplique **o primeiro remédio que resolve a causa raiz**, nesta ordem estrita:

1. **Nada:** foi um erro isolado que as checagens, a revisão ou o QA já pegaram. Não mexa na pipeline.
2. **Menos texto:** a regra já existe, mas estava ambígua, duplicada, obsoleta ou contraditória. Reescreva de forma mais clara ou apague o excesso.
3. **Checagem determinística ou código:** se uma ferramenta estática (linter, compilador ou teste de arquitetura) puder recusar o erro sem exceção caso a caso, proponha criar a checagem e **pode ou remova o texto** da regra.
4. **Reposicionamento:** a regra existia, mas não estava no escopo certo (não foi lida no momento certo). Ajuste o roteamento em `AGENTS.md` (raiz ou do app/pacote), sem duplicar texto.
5. **Texto novo (último recurso):** só entra se passar no **Teste das 3 Perguntas** abaixo.

### Teste das 3 Perguntas para qualquer texto novo

Uma regra nova só entra em `ia/regras/` se responder **sim** às três perguntas:

1. Um implementador competente que lê o código real, a árvore de pastas e a documentação oficial da stack ainda erraria sem esta regra?
2. Nenhuma ferramenta determinística (lint, tipos, teste) consegue bloquear o erro a custo razoável?
3. Nenhuma regra existente já cobre o ponto (podendo apenas ser clarificada)?

---

## 3. Critérios qualitativos de organização, coesão e enxugamento

A pipeline não usa tetos numéricos arbitrários de linhas, pois cortes artificiais truncam o raciocínio e geram texto obscuro. O controle anti-inchaço é guiado por **coesão, escopo e ausência de redundância**:

- **`AGENTS.md` raiz:** concentra apenas papéis, leis invioláveis, precedência e tabela de roteamento. Nenhuma regra específica de linguagem ou framework mora nele.
- **`AGENTS.md` de app ou pacote (em monorepos):** guarda apenas ponteiros para as regras locais, o mapa do escopo e os comandos de verificação daquele pacote.
- **Arquivos em `ia/regras/`:** organizados naturalmente por assunto e escopo coeso — usando múltiplos arquivos finos ou subpastas por app/stack (como `ia/regras/base/`, `ia/regras/api/`, `ia/regras/mobile/`) em vez de fundir camadas diferentes num único arquivo extenso.
- **Poda contínua em mudanças:** sempre que uma regra virar checagem automática sem exceção ou perder objeto, remova-a. Nunca sacrifique clareza para economizar linhas, e nunca mantenha texto redundante.
- **Mapa de Capacidades:** permanece em granularidade macro (seções semânticas com 1 linha por capacidade e sua pasta de entrada), particionado por app ou pacote em monorepos.
- **Consistência entre adaptadores (`.claude/`, `.codex/`, `.agents/`):** todos os adaptadores adotados preservam os mesmos 5 agentes, apontam o `qa` diretamente para a fonte única `ia/qa.md` (sem duplicar o contrato no adaptador) e garantem via operacional ativa verificada para o `qa` (podendo usar meios nativos diferentes por ferramenta, registrados em `ia/fatos.md`). Nunca fixe no texto de um adaptador instruções exclusivas de ferramenta externa que possam divergir de `ia/fatos.md`; qualquer alteração nos meios operacionais do `qa` atualiza `ia/fatos.md` e revisa todos os adaptadores adotados em conjunto.

---

## 4. Padrão obrigatório de escrita das regras

Toda regra escrita ou revisada no repositório segue esta hierarquia visual clara:

- **Título com ID estável:** `### <PREFIXO>-<NN> · <Nome curto>` (ID removido não é reutilizado).
- **Prosa 100% limpa e natural:** escreva o enunciado da regra e os tópicos em português do Brasil fluido e direto, **sem embolar listas de funções, hooks, APIs, extensões, comandos ou caminhos no meio de parágrafos corridos**.
- **Metadados estruturados com subcategorias:** utilize marcadores claros (`**Quando se aplica:**`, `**Como aplicar:**`, `**Exceções:**`, `**Verificação:**`, `**Dívida registrada:**`) apenas quando agregarem valor real. Quando houver listas de itens técnicos, APIs, extensões ou casos específicos, organize-os em **subtópicos estruturados** logo abaixo do metadado correspondente.
- **Justificativa separada visualmente:** sempre em blockquote (`> **Por quê:** ...`) para distinguir de imediato o que é obrigação do que é racional.
- **Blocos visuais isolados:** exemplos de código, árvores de pastas, comandos e comparações curtas (*preferir vs. evitar*) ficam sempre em blocos próprios (`` ``` ``) ou tabelas — nunca misturados dentro de parágrafos corridos.

---

## 5. Mudanças que sempre exigem aprovação explícita do humano

Mesmo em caso de falha recorrente, o orquestrador **leva como proposta na entrega** (e registra em `ia/pendencias.md` até a decisão) qualquer mudança que:

- adicione nova obrigação, altere o rigor de uma regra existente ou remova uma regra;
- transforme em dívida código que hoje cumpre as regras;
- mude as bibliotecas acordadas ou as `Leis invioláveis` de `AGENTS.md`;
- altere modelos, esforços, ferramentas ou permissões nos adaptadores (`.claude/`, `.codex/`, `.agents/`).
