# Protocolo de Validação Caixa-Preta (QA) e Convergência

Para: Orquestrador · Quando ler: sempre que a entrega criar ou alterar comportamento observável por usuário final ou consumidor externo.

Governa quando acionar o `qa`, preparo e restauração do ambiente vivo, composição do Charter cego em linguagem de produto, tratamento de contingência, cobertura parcial, interrupção, arbitragem de defeitos e convergência em até 3 ciclos.

---

## 1. Gatilho, independência e pré-requisitos

### Gatilho de acionamento

Acione o `qa` sempre que a entrega criar ou alterar comportamento observável:

- nova funcionalidade, tela, fluxo interativo ou mudança visual/UX;
- correção de defeito percebido no uso do produto;
- novo endpoint ou contrato público de API, mudança de validação/erro observável ou comportamento de CLI.

**Dispensa:** mudanças estritamente internas sem efeito observável externo (refatoração interna pura, lint/formato/tipos, testes unitários isolados, CI ou documentação).

### Independência do QA

A independência do `qa` apoia-se em três pilares obrigatórios, sem travas físicas que paralisem a operação viva:

1. **Contexto limpo:** instância nova (nativa ou em outro provedor via `ia/delegacao-externa.md`) que recebe apenas o Charter de produto, sem histórico de implementação, diffs ou revisão.
2. **Fonte única do contrato (`ia/qa.md`):** o `qa` lê diretamente `ia/qa.md`, mantém acesso às ferramentas necessárias para operar a aplicação real (meios por provedor registrados em `ia/fatos.md › Ambiente de QA`) e cumpre o Véu Caixa-Preta — nunca consultando código-fonte, diffs, testes ou outros arquivos de `ia/`.
3. **Bloqueios técnicos compatíveis com a operação viva:** sempre que o provedor e a superfície suportarem proteções técnicas contra mutação acidental do repositório ou acesso indevido sem impedir a leitura de `ia/qa.md` nem a operação da aplicação real (como bloquear ferramentas de escrita onde o provedor oferecer essa opção), ative-as. Nunca imponha restrições que travem a operação viva. Registre o nível efetivo de isolamento por provedor em `ia/fatos.md › Ambiente de QA` (`técnico + contextual + contratual` ou `contextual + contratual`).

### Pré-requisitos obrigatórios (nesta ordem)

1. **Portão determinístico verde:** após o encerramento definitivo da escrita do implementador, todas as checagens completas de `ia/fatos.md` passaram.
2. **Revisão caixa-branca aprovada (quando aplicável):** se a tarefa ativou algum sinal de risco de `ia/fluxo.md › 7. Validar, revisar e acionar QA`, o `revisor` emitiu `Aprovado.` antes do QA.
3. **Ambiente vivo limpo ou restaurável (Orquestrador):** prepare e confirme a aplicação atualizada rodando em estado limpo, descartável ou restaurável (conforme `ia/fatos.md` e `README.md`), preservando dados pré-existentes. O `qa` nunca compila código nem sobe infraestrutura. Ao encerrar qualquer sessão de QA (inclusive `Parcial.` ou `Interrompido:`), **restaure o ambiente ao estado inicial**.
4. **Indisponibilidade de ambiente ou do perfil `qa`:** a prontidão do ambiente e do perfil já deve ser conferida na abertura da tarefa (`ia/fluxo.md › 2. Entender o pedido`); se surgir bloqueio antes ou durante a etapa de QA:
   - **Ambiente inoperável:** se a aplicação não puder ser operada por nenhum meio disponível (ex.: hardware físico ausente ou integração externa sem sandbox), nunca simule aprovação — registre a pendência de QA com motivo objetivo e o que exige conferência humana.
   - **Perfil `qa` indisponível (com aplicação operável):** nunca desista silenciosamente nem improvise validação sem aviso. Pergunte ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`):
     1. **Contingência autorizada:** rodar o mesmo Charter e o contrato `ia/qa.md` em instância limpa alternativa disponível, declarando de antemão ao humano o nível efetivo de isolamento (`contextual + contratual`, sem as garantias técnicas do perfil especializado) e destacando a autorização e esse nível na entrega;
     2. **Ajustar adaptador ou ambiente** antes de validar (com aprovação prévia se tocar arquivo da pipeline);
     3. **Registrar pendência de QA** e entregar como `Parcial.`.
5. **Instância nova, neutra e cega.**

---

## 2. Charter de QA

Envie exclusivamente o modelo abaixo em linguagem 100% de produto e uso externo, sem prescrever qual ferramenta operacional o `qa` deve usar:

```markdown
Charter de QA · Ciclo <1 a 3>

Objetivo para o usuário:
<o que passou a funcionar ou mudou sob a ótica de quem usa o produto, em 1 a 3 frases>

Ambiente e ponto de entrada:
- Superfície: <Web | Mobile | API pública | CLI>
- Acesso: <URL rodando, app/emulador, URL base + contrato público/OpenAPI, ou comando do binário>
- Perfis ou credenciais de teste: <contas locais não sensíveis ou perfis descartáveis, se houver>
- Contextos relevantes: <ex.: viewports desktop/mobile, tema claro/escuro, perfis de acesso — se aplicável>
- Interferências conhecidas do build: <ex.: sobreposições de desenvolvimento no build local — se houver>

Critérios de aceitação observáveis:
- <comportamento verificável pelo usuário ou consumidor externo>

Fluxos prioritários e riscos de produto:
- <jornadas principais, bordas relevantes e áreas vizinhas>

Limitações conhecidas / fora do escopo:
- <apenas o que intencionalmente não faz parte desta entrega, para evitar falsos bloqueios>

Defeitos anteriores para reteste:
- <apenas nos ciclos 2 e 3, ou cenários pendentes de retomada/desbloqueio>
```

### Proibições absolutas no Charter

- **Nunca** inclua caminhos de arquivos, nomes de componentes, funções, hooks, tabelas, schemas internos ou trechos de diff.
- **Nunca** referencie `ia/regras/`, `ia/mapa.md`, `ia/fatos.md`, achados de revisão ou o que o implementador mudou por dentro.
- **Nunca** sugira onde o bug "pode estar", dite qual ferramenta operacional o `qa` deve escolher nem justifique defensivamente escolhas técnicas.

> Por quê: vazar detalhes internos ou hipóteses técnicas contamina o QA com o viés do implementador e anula a validação caixa-preta.

---

## 3. Cobertura parcial, interrupção e arbitragem

Sempre restaure o ambiente ao estado inicial ao encerrar cada sessão de QA (ou antes de iniciar nova rodada limpa).

### Cobertura parcial (`Parcial.`)

- Confira se o limite listado em `Não observado / bloqueado:` pode ser removido pelo orquestrador (ex.: gerar build sem sobreposição de desenvolvimento ou ajustar serviço local).
- Se removível: ajuste o ambiente e rode verificação focada apenas nos cenários bloqueados.
- Se irremovível no ambiente atual (ex.: hardware/sensor ausente ou integração externa sem sandbox): preserve integralmente `Cobertura executada:` e declare os critérios não observados na entrega — nunca usando `Concluído.` irrestrito quando houver critério obrigatório sem evidência viva.

### Interrupção (`Interrompido:` ou corte por limite de uso/tempo)

- Nunca converta interrupção em `Aprovado.` nem em `Reprovar:` (não conta como ciclo).
- Preserve versão/build testada, estado inicial, evidências válidas já coletadas e ponto de parada (cenários concluídos vs. pendentes).
- Retome em nova instância limpa com escopo fechado nos cenários pendentes (após restaurar o ambiente, se necessário) ou entregue `Parcial.` declarando exatamente o comprovado e o pendente.
- Achados anteriores a uma interrupção ou de versão antiga precisam ser reproduzidos na versão vigente antes de bloquear.

### Tratamento de defeitos (`Reprovar:`)

Ao receber `Reprovar:`, atue como árbitro técnico e de produto:

1. **Descarte apenas com prova objetiva verificada:** só descarte um defeito antes de enviá-lo ao implementador se comprovar que:
   - está coberto por decisão aprovada pelo humano, consta em `Limitações conhecidas / fora do escopo` ou decorre de interferência de build declarada;
   - enquadra-se literalmente em não bloqueio de `ia/qa.md › 3. Protocolo anti-viés` (Trava 3); ou
   - decorreu comprovadamente apenas de latência ou limite da ferramenta de interação (neste caso, o cenário vai para `Não observado / bloqueado:` se não puder ser observado com fidelidade).
   - Na dúvida, não descarte: envie ao implementador para corrigir ou contestar.
2. **Snapshot prévio e envio ao implementador:** antes de enviar a correção ao implementador, se a tarefa já passou por revisão ou a correção puder tocar área de risco de `ia/fluxo.md › 7. Validar, revisar e acionar QA`, capture `<tree-anterior>` (`ia/revisao.md › 2. Snapshot limpo entre ciclos`). Em seguida, repasse ao implementador apenas os sintomas comportamentais (ID, onde, passos, esperado, observado e evidência), sem ditar causa raiz nem alteração em código. O implementador corrige pela causa raiz e cobre com teste automatizado de regressão sempre que testável (`ia/implementador.md › 6. Revisão, defeitos de QA e contestação fundamentada`).
3. **Contestação fundamentada:** confira a prova do implementador na fonte citada:
   - prova sólida: aceite a contestação e encerre o item;
   - ambiguidade real de produto: pergunte ao humano em múltipla escolha com recomendação em vez de forçar novo ciclo;
   - defesa insuficiente: devolva apontando o ponto não resolvido.
4. **Validação pós-correção e reauditoria:** após encerramento definitivo da escrita da correção, execute Diff Gate, checagens completas (`ia/fatos.md`) e, quando aplicável, capture `<tree-atual>` e acione a reauditoria cirúrgica sobre `git diff <tree-anterior> <tree-atual>` com trava anti-ping-pong definida em `ia/revisao.md › 5.3 Reauditoria cirúrgica após correção de QA`.
5. **Ambiente atualizado antes do reteste:** confirme que o ambiente rodando reflete a build corrigida em estado limpo antes de abrir o ciclo seguinte.
6. **Itens `Observações:`:** confirme defeito real grave fora do escopo e registre em `ia/pendencias.md`, levando ao humano na entrega em múltipla escolha com recomendação. Melhorias legítimas de UX fora do escopo podem aparecer em uma linha breve na entrega, sem bloquear.

---

## 4. Limite de ciclos, triagem pós-ciclo 2 e anti-oscilação

O limite máximo é de **3 ciclos de QA** por tarefa (`Inconclusivo:` e `Interrompido:` não contam como ciclo; trate o ambiente ou retome do ponto de parada e, se persistir, reporte na entrega conforme o risco).

| Ciclo | Escopo do QA | Controle |
| :--- | :--- | :--- |
| Ciclo 1 | Exploração e validação completas pelo Charter | Baseline comportamental vivo |
| Ciclo 2 | Reteste dos bloqueios do Ciclo 1 + smoke afetado | Proibido explorar áreas intactas |
| Gate pós-ciclo 2 | Alerta obrigatório ao Orquestrador | Triagem de causa raiz (seção 4.1) |
| Ciclo 3 | Convergência final dos bloqueios pendentes | Teto absoluto (seção 4.2) |

### 4.1 Triagem obrigatória após o Ciclo 2

Se a entrega não for aprovada ao fim do Ciclo 2, interrompa o ritmo automático e diagnostique a causa raiz antes de abrir o Ciclo 3:

1. **Ambiente instável ou obsoleto:** build não atualizada, cache/estado residual ou serviço externo falhando?
2. **Oscilação ou conflito `Revisor ↔ QA`:** corrigir um fluxo quebra outro ou colide com regra técnica?
3. **Ambiguidade de produto:** falta decisão de negócio não fechada com o humano?
4. **Deriva de critério do QA:** bloqueios restantes são preferências subjetivas ou itens fora do escopo?
5. **Subdimensionamento do executor:** o implementador remediou o sintoma sem atacar a causa raiz?

Ação obrigatória após a triagem:

- **Oscilação real, conflito `Revisor ↔ QA` ou ambiguidade de produto:** pare imediatamente e escale ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`) — não queime o Ciclo 3.
- **Causa técnica ou ambiental acionável** (como build não reiniciada ou subida para `executor-avancado`): corrija, prossiga para o Ciclo 3 e sinalize obrigatoriamente na entrega final que o QA ultrapassou 2 ciclos, informando quantidade e motivo.

### 4.2 Convergência monotônica e teto absoluto

- **Corte imediato de loop:** se exatamente o mesmo defeito permanecer aberto sem progresso real por 2 ciclos consecutivos (Ciclos 1 e 2), ou se a correção quebrar fluxo já aprovado no ciclo anterior, interrompa antes do Ciclo 3 e entregue `Parcial.` com diagnóstico e opções em múltipla escolha ao humano.
- **Teto absoluto (Ciclo 3):** se ainda restar defeito confirmado após o Ciclo 3, encerre sem tentar um 4º ciclo, registre o ponto de parada em `ia/pendencias.md` e entregue `Parcial.` com causa raiz e recomendação.
