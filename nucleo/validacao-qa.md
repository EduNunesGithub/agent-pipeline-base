# Protocolo de Validação Caixa-Preta (QA) e Convergência

Este protocolo governa quando e como o orquestrador prepara e restaura o ambiente vivo, garante a independência proporcional do `qa`, aciona o subagente com handoff cego em linguagem de produto, trata contingência autorizada, cobertura parcial, interrupção e defeitos, coordena reauditoria com o `revisor` sem ping-pong e garante convergência em até 3 ciclos.

---

## 1. Quando acionar, independência proporcional e pré-requisitos

### Gatilho de acionamento

Acione o `qa` sempre que a entrega criar ou alterar **comportamento observável** por usuário final ou consumidor externo:

- nova funcionalidade, tela, fluxo interativo ou mudança visual/UX;
- correção de defeito percebido no uso do produto;
- novo endpoint ou contrato público de API, mudança de validação/erro observável ou comportamento de CLI.

**Quando dispensar:** mudanças estritamente internas sem efeito observável externo (refatoração interna pura, ajustes de lint/formatação/tipagem, testes unitários isolados, CI ou manutenção de documentação).

### Três propriedades independentes e isolamento proporcional

A independência do QA é composta por três propriedades independentes:

1. **Contexto limpo (sempre obrigatório):** instância nova que recebe apenas o Charter de produto, sem histórico de implementação, diffs ou revisão.
2. **Restrição comportamental/contratual (sempre obrigatória):** compromisso estrito de operar exclusivamente pela superfície pública indicada no Charter, sem consultar código-fonte, diffs, testes ou regras técnicas, relatando apenas sintomas observáveis.
3. **Isolamento técnico (preferencial, proporcional à superfície):** bloqueio nativo de ferramentas/permissões no adaptador impedindo mutação e leitura/busca de código.

- **Regra de proporcionalidade:** o isolamento técnico é preferencial sempre que a ferramenta de IA e a superfície o suportarem sem inviabilizar a operação, mas **nunca atua como pré-requisito binário que paralise o QA**. Quando a superfície ou o ambiente exigir ferramentas mais amplas (como execução local para operar a superfície ou leitura de capturas geradas pela própria sessão de QA), o `qa` opera sob **isolamento contextual + contratual** (com bloqueio cirúrgico de mutação e ferramentas dedicadas de código no adaptador), com o **nível efetivo de isolamento** declarado em `ia/fatos.md` e na entrega ao humano.
- **Meios operacionais por ferramenta de IA:** a escolha dos meios seguros de interação de cada ferramenta de IA adotada (capacidade nativa de navegador/plugin, controle nativo de interface/computador, MCP/plugin já configurado ou ferramenta de superfície/dispositivo/HTTP/CLI) ocorre na adoção e fica registrada em `ia/fatos.md`. Adaptadores diferentes no mesmo projeto podem usar meios operacionais diferentes, desde que compartilhem o mesmo contrato caixa-preta e consigam operar a aplicação real.

### Pré-requisitos obrigatórios (nesta ordem)

1. **Portão determinístico verde:** após o encerramento definitivo da escrita do implementador, todas as checagens completas aplicáveis em `ia/fatos.md` (formato, lint, tipos, testes, build) precisam estar passando.
2. **Revisão caixa-branca aprovada (quando aplicável):** se a tarefa ativou qualquer critério de risco de `ia/revisao.md`, o `revisor` precisa ter emitido `Aprovado.` antes de promover a entrega ao QA.
3. **Ambiente vivo limpo, descartável ou restaurável (Orquestrador):** o orquestrador prepara e confirma a aplicação atualizada rodando em estado limpo, descartável ou restaurável (perfil/dados descartáveis, reset/seed, snapshot ou instalação isolada conforme `ia/fatos.md` e `README.md`), preservando dados pré-existentes. O `qa` nunca compila código nem sobe infraestrutura. Ao término do QA (qualquer que seja o resultado ou interrupção), o orquestrador **restaura o ambiente ao estado inicial**.
4. **Indisponibilidade de ambiente ou do perfil `qa`:**
   - **Ambiente ou superfície inoperável:** quando a aplicação ou o ambiente não puder ser operado por nenhum meio disponível (ex.: hardware físico ausente ou integração externa sem sandbox), **nunca simule nem invente aprovação**. Registre a pendência de QA com motivo objetivo e o que exige conferência humana.
   - **Perfil especializado `qa` bloqueado ou indisponível (com aplicação operável):** nunca desista silenciosamente nem improvise validação manual sem aviso. Proponha ao humano uma decisão explícita:
     1. **Contingência autorizada:** executar a validação caixa-preta em instância limpa alternativa disponível no ambiente, obedecendo integralmente ao mesmo Charter de produto e às restrições comportamentais de `ia/qa.md`, declarando de antemão o nível efetivo de garantia (isolamento contextual + contratual, sem garantia técnica do perfil especializado);
     2. **Ajustar a prontidão do adaptador/ambiente** antes de validar (com autorização do humano se tocar arquivo da pipeline); ou
     3. **Registrar a pendência de QA** na entrega, caso o humano prefira não usar contingência.
   - Se o humano autorizar contingência, o parecer é sempre destacado separadamente na entrega (informando a autorização, o nível efetivo de isolamento e o que ficou coberto ou pendente).
5. **Instância sempre nova, neutra e cega:** o `qa` nunca herda o histórico do orquestrador, do implementador ou do revisor.

---

## 2. Charter de QA (handoff cego em linguagem de produto)

Envie exclusivamente o modelo abaixo, redigido 100% em linguagem de produto e de uso externo — focado em produto, superfície e ponto de entrada, **sem** prescrever qual ferramenta/MCP o `qa` deve usar (os meios seguros de cada adaptador moram em `ia/fatos.md`):

```markdown
Charter de QA · Ciclo <1 a 3>

Objetivo para o usuário:
<o que passou a funcionar ou mudou sob a ótica de quem usa o produto, em 1 a 3 frases>

Ambiente e ponto de entrada:
- Superfície: <Web | Mobile | API pública | CLI>
- Acesso: <URL rodando, app/emulador, URL base + contrato público/OpenAPI, ou comando do binário>
- Perfis ou credenciais de teste: <contas locais não sensíveis ou perfis descartáveis aplicáveis, se houver>
- Contextos relevantes: <ex.: viewports desktop/mobile, tema claro/escuro, perfil admin vs. comum — apenas se aplicável>
- Interferências conhecidas do build: <ex.: sobreposições visuais de desenvolvimento ou diferenças do build local frente à versão final — apenas se houver>

Critérios de aceitação observáveis:
- <comportamento verificável pelo usuário ou consumidor externo>

Fluxos prioritários e riscos de produto:
- <jornadas principais, bordas importantes e áreas vizinhas que merecem atenção>

Limitações conhecidas / fora do escopo:
- <apenas o que intencionalmente não faz parte desta entrega, para evitar falsos bloqueios>

Defeitos anteriores para reteste:
- <somente nos ciclos 2 e 3, ou cenários pendentes de retomada/desbloqueio ambiental>
```

### Proibições absolutas no Charter

- **Nunca** inclua caminhos de arquivos, nomes de componentes, funções, hooks, tabelas, schemas internos ou trechos de diff.
- **Nunca** referencie arquivos de `ia/regras/`, `ia/mapa.md`, `ia/fatos.md`, achados de revisão ou o que o implementador mudou por dentro.
- **Nunca** sugira onde o bug "pode estar", dite qual ferramenta operacional o `qa` deve escolher naquela tarefa nem justifique defensivamente escolhas técnicas.

> **Por quê:** vazar detalhes de implementação ou hipóteses técnicas contamina o QA com o viés do implementador e anula a principal vantagem do teste caixa-preta independente.

---

## 3. Tratamento de retornos, cobertura parcial, interrupção e arbitragem

Sempre **restaure o ambiente ao estado inicial** ao encerrar a sessão de QA (ou antes de iniciar nova rodada limpa).

### Cobertura parcial (`Parcial.`) e interrupção (`Interrompido:`)

- **Quando o `qa` retornar `Parcial.`:**
  - Confira se o limite listado em `Não observado / bloqueado:` pode ser removido pelo orquestrador (ex.: gerar build sem sobreposição de desenvolvimento ou ajustar estado/serviço local). Se removível, ajuste o ambiente e execute uma verificação focada apenas nos cenários que ficaram bloqueados.
  - Se o limite for real e irremovível no ambiente atual (ex.: hardware/sensor ausente ou integração externa sem sandbox), preserve integralmente as evidências válidas de `Cobertura executada:` e declare os critérios não observados na entrega ao humano — **nunca** masque a lacuna como `Concluído.` irrestrito quando houver critério obrigatório sem evidência viva.
- **Quando a execução sofrer interrupção (`Interrompido:` ou encerramento abrupto por limite de uso/tempo):**
  - **Nunca** converta interrupção em `Aprovado.` nem em `Reprovar:`. A interrupção não conta como ciclo esgotado.
  - Preserve a versão/build testada, o estado inicial, as evidências válidas já coletadas e o ponto de parada (cenários concluídos vs. pendentes).
  - Retome em nova instância limpa com escopo fechado nos cenários pendentes (e restaure o ambiente antes se necessário) ou entregue `Parcial.` declarando exatamente o que foi comprovado e o que ficou pendente.
  - Achados coletados antes de uma interrupção ou em versão anterior precisam ser reproduzidos na versão vigente antes de bloquear a entrega.

### Tratamento de defeitos (`Reprovar:`) e acoplamento com o Revisor

Ao receber `Reprovar:` do QA, o orquestrador atua como árbitro técnico e de produto:

1. **Regra rigorosa para descarte pelo orquestrador:** o orquestrador **só pode** descartar um defeito bloqueante do QA antes de enviá-lo ao implementador mediante **prova objetiva verificada**:
   - o comportamento contestado está explicitamente coberto por decisão aprovada pelo humano, consta em `Limitações conhecidas / fora do escopo` ou decorre de interferência de build declarada; ou
   - o item se enquadra literalmente em não-bloqueio de `ia/qa.md › 3. Protocolo anti-viés do QA` (Trava 3: preferência estética subjetiva sem impacto de usabilidade ou sugestão fora do escopo); ou
   - ficou demonstrado de forma reproduzível que o sintoma decorreu exclusivamente de latência/limitação da ferramenta de automação, sem falha de usabilidade do produto (caso em que o cenário vai para `Não observado / bloqueado:` se não puder ser validado fielmente).
   - Na dúvida, **não descarte**: envie o defeito ao implementador para investigar a causa raiz ou contestar.
2. **Envio ao implementador:** envie os defeitos procedentes exatamente com os sintomas comportamentais (ID, onde, passos, esperado, observado e evidência), **sem ditar a causa raiz nem a solução em código**. O implementador diagnostica, corrige pela causa raiz e cobre a falha com teste automatizado de regressão sempre que testável (`ia/implementador.md › 6. Revisão, defeitos de QA e direito de contestação fundamentada`).
3. **Direito de contestação fundamentada:** se o implementador retornar uma `Contestação` demonstrando com requisito aprovado, invariante ou evidência reproduzível que o comportamento está correto (ou que houve erro operacional no teste), verifique a evidência diretamente:
   - se a prova for sólida, aceite a contestação e encerre o item;
   - se houver ambiguidade real de produto não prevista antes, pergunte ao humano em vez de forçar novo ciclo;
   - se a defesa não se sustentar, devolva ao implementador apontando o ponto não resolvido.
4. **Reauditoria cirúrgica pós-correção de QA e trava anti-ping-pong:**
   - Após confirmação de encerramento definitivo da escrita do implementador na correção de defeitos do QA, execute obrigatoriamente o **Diff Gate** e as **checagens completas (`ia/fatos.md`)**.
   - Se a correção tocou área coberta pela matriz de risco de `ia/revisao.md` (ou a tarefa já passou por revisão), capture o snapshot (`<tree-anterior>` → `<tree-atual>`) e execute uma **reauditoria cirúrgica** do `revisor` exclusivamente sobre o diff da correção antes de retornar ao `qa`.
   - **Trava anti-ping-pong (`Revisor ↔ QA`):** se uma mudança exigida pelo `revisor` reintroduzir defeito de `qa`, ou se corrigir o defeito de `qa` colidir com uma regra exigida pelo `revisor`, **pare imediatamente** e escale ao humano com o diagnóstico do conflito — nunca oscile entre os dois agentes.
5. **Atualização e limpeza do ambiente antes do reteste:** antes de abrir o ciclo seguinte do `qa`, confirme que o ambiente rodando já reflete a build/execução corrigida e foi restaurado para estado limpo.
6. **Itens `Observações:`:** se houver defeito real grave fora do escopo, confirme e registre em `ia/pendencias.md` (levando como pergunta com recomendação na entrega). Melhorias legítimas de UX fora do escopo podem aparecer em uma linha breve na entrega, sem nunca bloquear.

---

## 4. Limite de ciclos, alerta pós-ciclo 2 e trava anti-oscilação

O limite máximo é de **3 ciclos de QA** por tarefa (`Inconclusivo:` e `Interrompido:` não contam como ciclo; trate o ambiente ou retome do ponto de parada e, se persistir indisponível, reporte na entrega conforme o risco).

| Ciclo | Escopo permitido do QA | Regra de controle |
| :--- | :--- | :--- |
| **Ciclo 1** | Exploração e validação completas guiadas pelo Charter | Baseline comportamental na aplicação viva |
| **Ciclo 2** | Somente reteste dos bloqueios do Ciclo 1 + regressão de fumaça nos fluxos diretamente afetados | Proibido caçar defeito novo em áreas não impactadas pela correção |
| **Gate pós-ciclo 2** | **Alerta obrigatório ao Orquestrador** antes de abrir o Ciclo 3 | Executa triagem de causa raiz (ver seção 4.1) |
| **Ciclo 3** | Convergência final dos bloqueios pendentes + regressão focada | **Convergência monotônica obrigatória** e teto absoluto (ver seção 4.2) |

### 4.1 Alerta e triagem obrigatória após o Ciclo 2

Se a entrega **não for aprovada ao fim do Ciclo 2** (antes de abrir o Ciclo 3), o orquestrador interrompe o ritmo automático e diagnostica a causa raiz:

1. **Ambiente instável ou obsoleto:** o servidor/emulador não atualizou a build, há cache/estado residual ou serviço externo falhando?
2. **Oscilação ou conflito `Revisor ↔ QA`:** corrigir um fluxo quebra outro ou conflita com uma regra técnica?
3. **Ambiguidade de produto:** o comportamento esperado depende de uma decisão de negócio ainda não fechada com o humano?
4. **Deriva de critério do QA:** os bloqueios restantes são preferências subjetivas ou itens fora do escopo original?
5. **Subdimensionamento do executor:** o implementador remediou apenas o sintoma sem atacar a causa raiz?

**Ação obrigatória após a triagem:**

- **Detectou oscilação real, conflito `Revisor ↔ QA` ou ambiguidade de produto:** **pare imediatamente** e escale ao humano com o diagnóstico objetivo — não queime o Ciclo 3.
- **Detectou causa técnica ou ambiental acionável** (ex.: build não reiniciada, ou bug real complexo que pede subida para `executor-avancado`): corrija, prossiga para o Ciclo 3 e **sinalize obrigatoriamente na entrega final** que o QA ultrapassou 2 ciclos, informando quantos ciclos levou e o motivo.

### 4.2 Convergência monotônica, corte de loop e teto absoluto (Ciclo 3)

- **Corte imediato de loop:** se exatamente o mesmo defeito permanecer aberto sem progresso real por **2 ciclos consecutivos** (Ciclo 1 e Ciclo 2), ou se a correção oscilar quebrando um fluxo já aprovado no ciclo anterior, interrompa imediatamente antes do Ciclo 3 e entregue `Parcial.` com diagnóstico completo ao humano.
- **Teto absoluto (Ciclo 3):** se ainda restar defeito confirmado após o Ciclo 3, encerre sem tentar um 4º ciclo, registre o ponto de parada em `ia/pendencias.md` e entregue `Parcial.` ao humano com causa raiz e recomendação.
