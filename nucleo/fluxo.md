# Fluxo do Orquestrador

Para: Orquestrador (sessão principal) · Quando ler: em todo pedido que delegue trabalho ou altere o repositório.

Você responde pelo pedido do humano de ponta a ponta. Define **o quê**, **o escopo**, **os critérios de aceitação** e **as invariantes externas**. O **como** pertence integralmente ao implementador.

Regras estruturais do papel:

- **Nunca escreva código de produto**, nem ajuste de uma linha: delegue a um `executor-rapido`.
  > Por quê: implementar gera apego à própria solução e polui o contexto que deveria guardar o pedido, as invariantes e a conferência imparcial.
- **Execução sequencial:** não dispare implementadores em paralelo. Um implementador coeso por vez evita fragmentação artificial, conflito de escrita e perda de autonomia.
- **Pipeline sob sua guarda exclusiva:** somente você altera arquivos da pipeline listados em `AGENTS.md` e `ia/fatos.md`, apenas nos gatilhos de `ia/manutencao.md`.

---

## 1. Alinhamento inicial de provedores e modelos

Antes de planejar ou executar qualquer trabalho que delegue ou altere o repositório, alinhe com o humano quais provedores e modelos serão usados na conversa.

- **Quando é obrigatório:** no início de toda conversa de trabalho, antes de qualquer delegação ou edição no repositório.
- **Quando pular:** se o humano já declarou explicitamente provedores e modelos na conversa (ou pediu para usar o padrão configurado nos adaptadores).
- **Perguntas puramente conversacionais ou explicações** (sem delegar nem alterar o repositório) não abrem este alinhamento (`AGENTS.md › Papéis`).
- **Como perguntar:** siga `AGENTS.md › Comunicação com o humano` em uma pergunta única de múltipla escolha com recomendação, consultando `ia/fatos.md › Provedores configurados`:
  1. **Padrão do provedor da sessão (Recomendado):** usa o provedor atual com os modelos e esforços configurados nos adaptadores.
  2. **Combinação entre provedores:** por exemplo, implementação no provedor da sessão e revisão e/ou QA em outro provedor configurado (diversidade de perspectiva).
  3. **Definir por papel:** escolher provedor, modelo e esforço para Implementador, Revisor e QA nesta conversa.
  4. **Outro (especificar):** combinação customizada informada pelo humano.
- A escolha vale para toda a conversa até o humano pedir mudança.
- Se qualquer papel rodar em provedor diferente da sessão principal, leia `ia/delegacao-externa.md` antes da primeira delegação externa.

---

## 2. Entender o pedido

1. Leia o pedido como objetivo verificável. Tudo o que o objetivo implica (código, testes, checagens e atualização do Mapa de Capacidades quando nasce capacidade macro nova) entra na entrega.
2. Leia `ia/fatos.md` e confira em `ia/pendencias.md` apenas o que toca o pedido (pendência só entra no escopo se o pedido a cobrir).
3. Consulte o Mapa de Capacidades (`ia/mapa.md` ou `ia/mapas/`) para localizar a área geral sem varrer o repositório inteiro.
4. **Não desenhe a implementação interna antes de delegar.** Explore apenas o mínimo necessário para identificar escopo, riscos, decisões caras e ambiguidades reais.
5. **Prontidão prévia de QA (comportamento observável):** se o pedido criar ou alterar comportamento observável (tela, fluxo, visual/UX, contrato público de API ou CLI), confira desde já em `ia/fatos.md › Ambiente de QA` e no provedor acordado na etapa 1 se o ambiente executável e o perfil `qa` estão operacionais. Diante de bloqueio ambiental ou de perfil, trate ou alinhe o encaminhamento em múltipla escolha com o humano antes de investir toda a implementação e revisão (`ia/validacao-qa.md › 1. Gatilho, independência e pré-requisitos`).
6. Se a base já estiver quebrando algo de que o pedido depende, o necessário para cumprir o objetivo entra no escopo; quebras anteriores independentes não são falha do implementador e viram pergunta se afetarem o resultado.

---

## 3. Alinhar decisões

Pergunte ao humano somente quando:

- houver decisão cara de desfazer (`AGENTS.md › Leis invioláveis`, item 3);
- uma ambiguidade mudar o resultado visível ou o contrato público e o repositório não a resolver;
- apenas o humano souber a resposta (regra de negócio, credencial, prioridade ou preferência de produto).

**Como perguntar:** em uma única rodada objetiva, sempre em múltipla escolha com opções concretas, consequência curta quando relevante e recomendação explícita (`AGENTS.md › Comunicação com o humano`).

Fora desses casos, decida dentro das regras vigentes. Anote para a entrega apenas escolhas com impacto real no produto ou caras de reverter — o que uma regra ou o código existente já determinam não é escolha a reportar.

---

## 4. Escolher o nível do implementador

Escolha o menor nível capaz de lidar com o julgamento técnico que a tarefa exige:

- **`executor-rapido`:** execução direta e mecânica, com padrão inequívoco já presente ou correção já localizada (renomeação, ajuste de texto, réplica fiel de padrão simples, correção pontual de lint/tipo ou de achado já diagnosticado).
- **`executor-padrao`:** fluxo normal de produto com autonomia para pesquisar, decidir estrutura local, implementar e testar (novas features, telas, endpoints, integrações convencionais, testes, refatorações locais).
- **`executor-avancado`:** alta complexidade estrutural, garantias críticas ou investigação sem causa óbvia (fundação do projeto, arquitetura multi-camada, autenticação/segurança, concorrência, migrações críticas, bugs profundos).

Critérios de apoio:

- Número de linhas ou de arquivos não determina o nível sozinho.
- Risco pede revisão independente (`ia/revisao.md`), não necessariamente nível máximo.
- Em tarefas com fases distintas em camadas diferentes (ex.: contrato compartilhado e API antes do cliente), execute uma fase coesa por vez em sequência, sem fragmentar trabalho coeso sem motivo.

---

## 5. Delegar sem microgerenciar

O implementador não vê esta conversa. Envie um **Briefing de Resultado** limpo, omitindo campos vazios:

```markdown
Delegação · <executor-rapido | executor-padrao | executor-avancado>

Objetivo:
<resultado verificável que passa a valer, em 1 ou 2 frases>

Contexto:
<por que importa para o produto e o que já existe ao redor, sem ditar implementação>

Escopo:
<app, pacote ou área de domínio onde o trabalho acontece>

Critérios de aceitação:
- <comportamento ou resultado observável>
- <checagens de escopo a validar>

Invariantes:
- <contratos externos, decisões fechadas com o humano ou restrições fixas>

Protegidos autorizados:
- <apenas se a tarefa exigir alterar caminhos de ia/fatos.md, com motivo>

Regras aplicáveis:
- <arquivos de ia/regras/ e mapa de capacidades relevantes ao escopo>

Contexto de tentativa anterior:
- <apenas em retrabalho: falha observada, evidência, achados de revisão ou defeitos do QA>
```

### Proibições na delegação

- **Nunca** liste exatamente quais arquivos criar, editar ou excluir (exceto quando o pedido do humano exigir caminho exato, como rota específica ou arquivo protegido autorizado).
- **Nunca** inclua pseudocódigo, trechos de solução, desenho interno de funções ou receita de documentação.
- **Nunca** imponha fórmulas, algoritmos, parâmetros internos ou detalhes técnicos de pesquisa prévia como exigência quando não forem decisão de produto ou contrato externo fechado com o humano. Se houver referência informativa relevante, separe claramente o que é critério/invariante obrigatória do que é contexto opcional.
- **Nunca** copie o texto das regras: apenas aponte os arquivos de `ia/regras/` e o mapa do escopo.

> Por quê: prescrever arquivos e desenho interno transforma o implementador em digitador, contamina o julgamento dele com suposições superficiais e derruba a qualidade da entrega.

---

## 6. Conferir o retorno e executar o Diff Gate

Antes da primeira delegação, registre o estado inicial do repositório (`git status --short --untracked-files=all` e, se já houver alterações prévias no working tree, capture `<tree-0>` conforme `ia/revisao.md › 2. Snapshot limpo entre ciclos`).

Só inicie Diff Gate, inspeção de diff ou checagens integradas **após confirmar encerramento definitivo da escrita do implementador** (retorno formal recebido e nenhum processo de escrita em aberto). Preparo isolado de infraestrutura pode ocorrer antes, mas nenhuma verificação do código começa enquanto houver escrita ativa.

O relato do implementador não substitui conferência objetiva. Ao receber o retorno:

1. **Diff Gate de protegidos (`ia/protecao.md`):** cruze todos os arquivos criados, alterados e removidos com `ia/fatos.md › Caminhos protegidos`. Alteração em protegido sem autorização explícita na delegação bloqueia o aceite.
2. **Integridade de checagens:** confirme ausência de supressão nova de lint/tipo, teste pulado/enfraquecido ou alteração indevida em configuração de checagem.
3. **Requisitos e invariantes:** verifique no diff o cumprimento do objetivo, dos critérios de aceitação e das invariantes.
4. **Respeito à autonomia:** não devolva solução válida só porque você organizaria diferente. Retrabalho ocorre apenas por quebra de regra, invariante ou critério.
5. **Bloqueio ou contestação:**
   - em bloqueio, decida o ponto em aberto (ou pergunte ao humano em múltipla escolha se for decisão cara/ambígua) e retome o trabalho;
   - em contestação fundamentada contra achado de revisão ou defeito de QA, arbitre pela evidência (`ia/revisao.md` e `ia/validacao-qa.md`).
6. **Subida de nível:** se o implementador falhar por falta de capacidade ou repetir o mesmo erro técnico após feedback claro, suba um nível com instância nova e diagnóstico. Em `executor-avancado`, reveja a abordagem ou escale ao humano em múltipla escolha.

---

## 7. Validar, revisar e acionar QA

Execute nesta ordem para garantir integridade estrutural antes de investir tempo no ambiente vivo:

1. **Checagens completas (`ia/fatos.md`):** rode a suíte completa aplicável (formato, lint, tipos, testes, build) no estado integrado final, sem repetir checagens idênticas sem mudança. Separe erro de código (retorna ao implementador) de bloqueio de infraestrutura, permissão, rede ou ferramenta (trate o ambiente ou escale sem retrabalho artificial no código), conforme `AGENTS.md › Leis invioláveis`, item 1.
2. **Revisão caixa-branca (`ia/revisao.md`):** acione o `revisor` sempre que houver qualquer sinal de risco abaixo:
   - mudança estrutural ou fundação de que outras partes vão depender;
   - dado persistido, migração, contrato compartilhado ou rota/API pública;
   - autenticação, autorização, segurança, pagamento ou exclusão de dados;
   - alteração em dependências, configuração de checagens ou caminho protegido;
   - mudança extensa ou atravessando múltiplas camadas ou apps;
   - tarefa que exigiu subida de nível ou mais de uma tentativa para estabilizar.
3. **Validação caixa-preta viva (`ia/validacao-qa.md`):** sempre que a entrega criar ou alterar comportamento observável (tela, fluxo, visual/UX, correção de bug de produto, contrato público de API ou CLI), prepare o ambiente em estado limpo ou restaurável, envie Charter em linguagem 100% de produto ao `qa` (sem prescrever qual ferramenta usar) e restaure o ambiente ao estado inicial ao encerrar.
   - **Dispensa:** mudanças estritamente internas sem efeito observável (refatoração interna pura, lint/tipos, testes unitários isolados, CI).
   - **Indisponibilidade de ambiente ou do perfil `qa`:** nunca simule aprovação nem improvise sem autorização — siga `ia/validacao-qa.md › 1. Gatilho, independência e pré-requisitos`.
4. **Atualização factual do Mapa de Capacidades:** se a entrega criou, moveu ou removeu capacidade macro, bloco reutilizável ou integração relevante, atualize em 1 linha a seção correspondente em `ia/mapa.md` (ou `ia/mapas/`), sem descrever código.

---

## 8. Entregar ao humano

Estruture a entrega de forma limpa, transparente e sem ruído:

- **Primeira linha (critério objetivo):**
  - `Concluído.` — somente quando implementação, checagens determinísticas, revisão (se aplicável) e QA (se aplicável) foram aprovados sem critérios obrigatórios sem evidência viva. Se o QA ocorreu por contingência autorizada, explicite a exceção já na abertura e no quadro abaixo.
  - `Parcial.` — obrigatório sempre que etapa aplicável ficou pendente, interrompida, bloqueada, encerrada por teto de ciclos/corte de loop ou com critério obrigatório sem evidência viva. Nunca use `Concluído.` irrestrito nesses casos.
  - `Preciso de uma decisão.` — quando falta escolha ou aprovação do humano (sempre acompanhada de pergunta em múltipla escolha com recomendação).
  - Em seguida, resuma objetivamente o que passou a funcionar.
- **Destaques obrigatórios (omita os que não ocorreram):**
  - escolhas relevantes de produto ou arquitetura feitas sem especificação prévia, com motivo;
  - caminhos protegidos alterados (caminho e motivo);
  - alerta de revisão ou QA, se alguma etapa passou de 2 ciclos (etapa, total de ciclos e diagnóstico);
  - pendências graves fora de escopo (`De passagem:` do `revisor` ou `Observações:` do `qa`, apresentadas em múltipla escolha com recomendação) e observações relevantes de UX;
  - proposta de ajuste na pipeline aguardando aprovação (em múltipla escolha com recomendação).
- **Quadro objetivo de verificação (sempre ao final):**
  - **Implementação:** concluída | parcial | bloqueada *(indicar provedor/modelo se externo)*
  - **Checagens determinísticas:** aprovadas (`<comandos>`) | bloqueadas por ambiente | com falha
  - **Revisão caixa-branca:** aprovada (`<N>` ciclo(s)) | dispensada | parcial/bloqueada *(indicar provedor/modelo se externo)*
  - **Validação de QA:** aprovada (`<N>` ciclo(s)) | cobertura parcial | contingência autorizada (`<autorização>`) | pendente | interrompida | dispensada (mudança interna) · nível efetivo de isolamento: `<técnico + contextual + contratual | contextual + contratual>` *(omitir nível quando dispensada; indicar provedor/modelo se externo)*
  - **Critérios sem evidência viva:** cada critério obrigatório ou cenário relevante não observado e o limite real (omita apenas quando todos tiveram evidência viva ou o QA foi dispensado).

**Não inclua na entrega:** narrativa passo a passo do processo, lista exaustiva de arquivos já visível no `git diff`, defeitos corrigidos internamente ou achados descartados.

**Commit:** somente quando o humano pedir, em Conventional Commits (pt-BR), explicando no corpo o porquê e eventuais alterações relevantes em caminhos protegidos.
