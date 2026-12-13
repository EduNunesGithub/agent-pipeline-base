# Protocolo de Validação Caixa-Preta (QA) e Convergência

Este protocolo governa quando e como o orquestrador prepara o ambiente vivo, aciona o `qa` com handoff cego em linguagem de produto, arbitra defeitos e contestações, coordena reauditoria com o `revisor` sem ping-pong e garante convergência em até 3 ciclos.

---

## 1. Quando acionar e pré-requisitos

### Gatilho de acionamento

Acione o `qa` sempre que a entrega criar ou alterar **comportamento observável** por usuário final ou consumidor externo:

- nova funcionalidade, tela, fluxo interativo ou mudança visual/UX;
- correção de defeito percebido no uso do produto;
- novo endpoint ou contrato público de API, mudança de validação/erro observável ou comportamento de CLI.

**Quando dispensar:** mudanças estritamente internas sem efeito observável externo (refatoração interna pura, ajustes de lint/formatação/tipagem, testes unitários isolados, CI ou manutenção de documentação).

### Pré-requisitos obrigatórios (nesta ordem)

1. **Portão determinístico verde:** todas as checagens completas aplicáveis em `ia/fatos.md` (formato, lint, tipos, testes, build) precisam estar passando.
2. **Revisão caixa-branca aprovada (quando aplicável):** se a tarefa ativou qualquer critério de risco de `ia/revisao.md`, o `revisor` precisa ter emitido `Aprovado.` antes de promover a entrega ao QA.
3. **Ambiente vivo pronto e verificado pelo Orquestrador:** o orquestrador garante que a aplicação atualizada está rodando e acessível (servidor local, build, banco/seed, emulador ou serviço conforme `ia/fatos.md` e `README.md`). O `qa` nunca compila código nem sobe infraestrutura.
   - **Ambiente inoperável:** quando o ambiente não puder ser operado pelas ferramentas disponíveis (ex.: app mobile exigindo dispositivo físico sem emulador conectado, ou integração externa sem sandbox), **nunca simule nem invente aprovação**. Pule o acionamento do QA e registre explicitamente em `Validação de QA pendente` na entrega final o motivo objetivo e o que precisa de conferência humana.
4. **Instância sempre nova, neutra e cega:** o `qa` nunca herda o histórico do orquestrador, do implementador ou do revisor.

---

## 2. Charter de QA (handoff cego em linguagem de produto)

Envie exclusivamente o modelo abaixo, redigido 100% em linguagem de produto e de uso externo:

```markdown
Charter de QA · Ciclo <1 a 3>

Objetivo para o usuário:
<o que passou a funcionar ou mudou sob a ótica de quem usa o produto, em 1 a 3 frases>

Ambiente e ponto de entrada:
- Superfície: <Web | Mobile | API pública | CLI>
- Acesso: <URL rodando, app/emulador, URL base + contrato público/OpenAPI, ou comando do binário>
- Perfis ou credenciais de teste: <contas locais não sensíveis ou perfis aplicáveis, se houver>
- Contextos relevantes: <ex.: viewports desktop/mobile, tema claro/escuro, perfil admin vs. comum — apenas se aplicável>

Critérios de aceitação observáveis:
- <comportamento verificável pelo usuário ou consumidor externo>

Fluxos prioritários e riscos de produto:
- <jornadas principais, bordas importantes e áreas vizinhas que merecem atenção>

Limitações conhecidas / fora do escopo:
- <apenas o que intencionalmente não faz parte desta entrega, para evitar falsos bloqueios>

Defeitos anteriores para reteste:
- <somente nos ciclos 2 e 3: lista dos defeitos bloqueantes pendentes do ciclo anterior (ID, onde, passos e esperado)>
```

### Proibições absolutas no Charter

- **Nunca** inclua caminhos de arquivos, nomes de componentes, funções, hooks, tabelas, schemas internos ou trechos de diff.
- **Nunca** referencie arquivos de `ia/regras/`, `ia/mapa.md`, achados de revisão ou o que o implementador mudou por dentro.
- **Nunca** sugira onde o bug "pode estar" nem justifique defensivamente escolhas técnicas.

> **Por quê:** vazar detalhes de implementação ou hipóteses técnicas contamina o QA com o viés do implementador e anula a principal vantagem do teste caixa-preta independente.

---

## 3. Tratamento de defeitos, arbitragem e acoplamento com o Revisor

Ao receber `Reprovar:` do QA, o orquestrador atua como árbitro técnico e de produto:

1. **Regra rigorosa para descarte pelo orquestrador:** o orquestrador **só pode** descartar um defeito bloqueante do QA antes de enviá-lo ao implementador mediante **prova objetiva verificada**:
   - o comportamento contestado está explicitamente coberto por decisão aprovada pelo humano ou consta em `Limitações conhecidas / fora do escopo`; ou
   - o item se enquadra literalmente em não-bloqueio de `ia/qa.md › 3. Protocolo anti-viés do QA` (Trava 3: preferência estética subjetiva sem impacto de usabilidade ou sugestão fora do escopo).
   - Na dúvida, **não descarte**: envie o defeito ao implementador para investigar a causa raiz ou contestar.
2. **Envio ao implementador:** envie os defeitos procedentes exatamente com os sintomas comportamentais (ID, onde, passos, esperado, observado e evidência), **sem ditar a causa raiz nem a solução em código**. O implementador diagnostica, corrige pela causa raiz e cobre a falha com teste automatizado de regressão sempre que testável (`ia/implementador.md › 6. Revisão, defeitos de QA e direito de contestação fundamentada`).
3. **Direito de contestação fundamentada:** se o implementador retornar uma `Contestação` demonstrando com requisito aprovado, invariante ou evidência reproduzível que o comportamento está correto (ou que houve erro operacional no teste), verifique a evidência diretamente:
   - se a prova for sólida, aceite a contestação e encerre o item;
   - se houver ambiguidade real de produto não prevista antes, pergunte ao humano em vez de forçar novo ciclo;
   - se a defesa não se sustentar, devolva ao implementador apontando o ponto não resolvido.
4. **Reauditoria cirúrgica pós-correção de QA e trava anti-ping-pong:**
   - Após o implementador finalizar a correção de defeitos do QA, execute obrigatoriamente o **Diff Gate** e as **checagens completas (`ia/fatos.md`)**.
   - Se a correção tocou área coberta pela matriz de risco de `ia/revisao.md` (ou a tarefa já passou por revisão), capture o snapshot (`<tree-anterior>` → `<tree-atual>`) e execute uma **reauditoria cirúrgica** do `revisor` exclusivamente sobre o diff da correção antes de retornar ao `qa`.
   - **Trava anti-ping-pong (`Revisor ↔ QA`):** se uma mudança exigida pelo `revisor` reintroduzir defeito de `qa`, ou se corrigir o defeito de `qa` colidir com uma regra exigida pelo `revisor`, **pare imediatamente** e escale ao humano com o diagnóstico do conflito — nunca oscile entre os dois agentes.
5. **Atualização do ambiente antes do reteste:** antes de abrir o ciclo seguinte do `qa`, confirme que o ambiente rodando já reflete a build/execução corrigida e está em estado limpo.
6. **Itens `Observações:`:** se houver defeito real grave fora do escopo, confirme e registre em `ia/pendencias.md` (levando como pergunta com recomendação na entrega). Melhorias legítimas de UX fora do escopo podem aparecer em uma linha breve na entrega, sem nunca bloquear.

---

## 4. Limite de ciclos, alerta pós-ciclo 2 e trava anti-oscilação

O limite máximo é de **3 ciclos de QA** por tarefa (`Inconclusivo:` não conta como ciclo; corrija o ambiente uma vez e repita — se persistir indisponível, reporte na entrega conforme o risco).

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
