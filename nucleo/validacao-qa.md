# Protocolo de Validação Caixa-Preta (QA) e Convergência

Este protocolo governa quando e como o orquestrador prepara e restaura o ambiente vivo, aciona o `qa` com handoff cego em linguagem de produto, trata contingência autorizada, cobertura parcial, interrupção e defeitos e garante convergência em até 3 ciclos.

---

## 1. Quando acionar, independência e pré-requisitos

### Gatilho de acionamento

Acione o `qa` sempre que a entrega criar ou alterar **comportamento observável** por usuário final ou consumidor externo:

- nova funcionalidade, tela, fluxo interativo ou mudança visual/UX;
- correção de defeito percebido no uso do produto;
- novo endpoint ou contrato público de API, mudança de validação/erro observável ou comportamento de CLI.

**Dispensa:** mudanças estritamente internas sem efeito observável externo (refatoração interna pura, lint/formatação/tipagem, testes unitários isolados, CI ou manutenção de documentação).

### Independência do QA

A independência do `qa` baseia-se em dois pilares obrigatórios (sem travas físicas que paralisem sua operação):

1. **Contexto limpo:** instância nova que recebe apenas o Charter em linguagem de produto, sem histórico de implementação, diffs ou revisão.
2. **Contrato caixa-preta (`ia/qa.md`):** assim como implementadores e revisor seguem seus contratos sem travas físicas pesadas, o `qa` lê diretamente a fonte única `ia/qa.md`, mantém acesso às ferramentas necessárias para operar a aplicação real (meios por ferramenta de IA registrados em `ia/fatos.md`; adaptadores diferentes podem usar meios diferentes) e cumpre rigorosamente o Véu Caixa-Preta — nunca consultando código-fonte, diffs, testes ou outros arquivos de `ia/`.

### Pré-requisitos obrigatórios (nesta ordem)

1. **Portão determinístico verde:** após o encerramento definitivo da escrita do implementador, todas as checagens completas aplicáveis em `ia/fatos.md` precisam passar.
2. **Revisão caixa-branca aprovada (quando aplicável):** se a tarefa ativou qualquer sinal de risco de `ia/fluxo.md › 6. Validar, revisar e acionar QA` (`ia/revisao.md`), o `revisor` precisa emitir `Aprovado.` antes do QA.
3. **Ambiente vivo limpo ou restaurável (Orquestrador):** o orquestrador prepara e confirma a aplicação atualizada rodando em estado limpo, descartável ou restaurável (conforme `ia/fatos.md` e `README.md`), preservando dados pré-existentes. O `qa` nunca compila código nem sobe infraestrutura. Ao encerrar qualquer sessão de QA (ou interrupção), o orquestrador **restaura o ambiente ao estado inicial**.
4. **Indisponibilidade de ambiente ou do perfil `qa`:**
   - **Ambiente inoperável:** quando a aplicação não puder ser operada por nenhum meio disponível (ex.: hardware físico ausente ou integração externa sem sandbox), nunca simule nem invente aprovação — registre a pendência de QA com motivo objetivo e o que exige conferência humana.
   - **Perfil `qa` indisponível (com aplicação operável):** nunca desista silenciosamente nem improvise validação sem aviso. Proponha ao humano:
     1. **Contingência autorizada:** rodar o mesmo Charter e o contrato `ia/qa.md` em instância limpa alternativa disponível (destacando a autorização na entrega);
     2. **Ajustar adaptador/ambiente** antes de validar (com aprovação se tocar arquivo da pipeline); ou
     3. **Registrar pendência de QA** na entrega.
5. **Instância sempre nova, neutra e cega.**

---

## 2. Charter de QA (handoff cego em linguagem de produto)

Envie exclusivamente o modelo abaixo em linguagem 100% de produto e uso externo — sem prescrever qual ferramenta o `qa` deve usar (os meios disponíveis de cada ferramenta moram em `ia/fatos.md`):

```markdown
Charter de QA · Ciclo <1 a 3>

Objetivo para o usuário:
<o que passou a funcionar ou mudou sob a ótica de quem usa o produto, em 1 a 3 frases>

Ambiente e ponto de entrada:
- Superfície: <Web | Mobile | API pública | CLI>
- Acesso: <URL rodando, app/emulador, URL base + contrato público/OpenAPI, ou comando do binário>
- Perfis ou credenciais de teste: <contas locais não sensíveis ou perfis descartáveis aplicáveis, se houver>
- Contextos relevantes: <ex.: viewports desktop/mobile, tema claro/escuro, perfil admin vs. comum — apenas se aplicável>
- Interferências conhecidas do build: <ex.: sobreposições visuais de desenvolvimento ou diferenças do build local — apenas se houver>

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
- **Nunca** referencie `ia/regras/`, `ia/mapa.md`, `ia/fatos.md`, achados de revisão ou o que o implementador mudou por dentro.
- **Nunca** sugira onde o bug "pode estar", dite qual ferramenta operacional o `qa` deve escolher nem justifique defensivamente escolhas técnicas.

> **Por quê:** vazar detalhes internos ou hipóteses técnicas contamina o QA com o viés do implementador e anula a validação caixa-preta.

---

## 3. Tratamento de retornos, cobertura parcial, interrupção e arbitragem

### Cobertura parcial (`Parcial.`) e interrupção (`Interrompido:`)

- **`Parcial.`:** verifique se o limite em `Não observado / bloqueado:` é removível pelo orquestrador (ex.: build sem sobreposição de dev ou ajuste de serviço local); se for, ajuste o ambiente e rode verificação focada apenas nos cenários bloqueados. Se o limite for irremovível, preserve as evidências válidas de `Cobertura executada:` e declare os critérios sem evidência na entrega (nunca marcando `Concluído.` irrestrito com critério obrigatório sem evidência viva).
- **`Interrompido:` (ou encerramento abrupto por limite de uso/tempo):** nunca converta em `Aprovado.` nem `Reprovar:` (não conta como ciclo). Preserve build testada, estado inicial, evidências válidas e ponto de parada; retome em nova instância limpa com escopo fechado nos cenários pendentes ou entregue `Parcial.`. Achados anteriores a uma interrupção ou em versão antiga precisam ser reproduzidos na versão vigente antes de bloquear.

### Tratamento de defeitos (`Reprovar:`) e acoplamento com o Revisor

Ao receber `Reprovar:`, o orquestrador atua como árbitro técnico e de produto:

1. **Descarte apenas com prova objetiva verificada:** o orquestrador só descarta um defeito antes de enviá-lo ao implementador se provar que:
   - está coberto por decisão aprovada pelo humano, consta em `Limitações conhecidas / fora do escopo` ou decorre de interferência de build declarada; ou
   - enquadra-se literalmente em não-bloqueio de `ia/qa.md › 3. Protocolo anti-viés do QA` (Trava 3); ou
   - decorreu comprovadamente apenas de latência/limitação da ferramenta de interação (caso em que o cenário vai para `Não observado / bloqueado:` se não puder ser observado com fidelidade).
   - Na dúvida, **não descarte**: envie ao implementador para corrigir ou contestar.
2. **Envio ao implementador:** repasse apenas os sintomas comportamentais (ID, onde, passos, esperado, observado e evidência), **sem ditar causa raiz nem solução em código**. O implementador corrige pela causa raiz e adiciona teste automatizado de regressão sempre que testável (`ia/implementador.md › 6. Revisão, defeitos de QA e direito de contestação fundamentada`).
3. **Contestação fundamentada:** verifique a prova apresentada pelo implementador diretamente na fonte citada:
   - prova sólida → aceite a contestação e encerre o item;
   - ambiguidade real de produto → pergunte ao humano em vez de forçar novo ciclo;
   - defesa insuficiente → devolva apontando o ponto não resolvido.
4. **Validação pós-correção e reauditoria:** após o implementador finalizar a correção, execute Diff Gate, checagens completas (`ia/fatos.md`) e — quando aplicável — a reauditoria cirúrgica com trava anti-ping-pong definida em `ia/revisao.md › 5.3 Reauditoria cirúrgica após correção de QA`.
5. **Ambiente atualizado antes do reteste:** confirme que o ambiente rodando reflete a build corrigida em estado limpo antes de abrir o ciclo seguinte.
6. **Itens `Observações:`:** confirme defeito real grave fora do escopo e registre em `ia/pendencias.md` (levando como pergunta com recomendação na entrega). Melhorias legítimas de UX fora do escopo podem aparecer em uma linha breve na entrega, sem bloquear.

---

## 4. Limite de ciclos, alerta pós-ciclo 2 e trava anti-oscilação

O limite máximo é de **3 ciclos de QA** por tarefa (`Inconclusivo:` e `Interrompido:` não contam como ciclo; trate o ambiente ou retome do ponto de parada e, se persistir indisponível, reporte na entrega conforme o risco).

| Ciclo | Escopo permitido do QA | Regra de controle |
| :--- | :--- | :--- |
| **Ciclo 1** | Exploração e validação completas guiadas pelo Charter | Baseline comportamental na aplicação viva |
| **Ciclo 2** | Somente reteste dos bloqueios do Ciclo 1 + regressão de fumaça nos fluxos afetados | Proibido caçar defeito novo em áreas não impactadas pela correção |
| **Gate pós-ciclo 2** | **Alerta obrigatório ao Orquestrador** antes do Ciclo 3 | Triagem de causa raiz (seção 4.1) |
| **Ciclo 3** | Convergência final dos bloqueios pendentes + regressão focada | **Convergência monotônica obrigatória** e teto absoluto (seção 4.2) |

### 4.1 Alerta e triagem obrigatória após o Ciclo 2

Se a entrega **não for aprovada ao fim do Ciclo 2**, interrompa o ritmo automático e diagnostique a causa raiz antes de abrir o Ciclo 3:

1. **Ambiente instável ou obsoleto:** build não atualizada, cache/estado residual ou serviço externo falhando?
2. **Oscilação ou conflito `Revisor ↔ QA`:** corrigir um fluxo quebra outro ou colide com regra técnica?
3. **Ambiguidade de produto:** falta decisão de negócio não fechada com o humano?
4. **Deriva de critério do QA:** bloqueios restantes são preferências subjetivas ou fora do escopo?
5. **Subdimensionamento do executor:** o implementador remediou o sintoma sem atacar a causa raiz?

**Ação obrigatória após a triagem:**
- **Oscilação real, conflito `Revisor ↔ QA` ou ambiguidade de produto:** **pare imediatamente** e escale ao humano — não queime o Ciclo 3.
- **Causa técnica ou ambiental acionável** (ex.: build não reiniciada ou subida para `executor-avancado`): corrija, prossiga para o Ciclo 3 e **sinalize obrigatoriamente na entrega** que o QA ultrapassou 2 ciclos, informando quantidade e motivo.

### 4.2 Convergência monotônica, corte de loop e teto absoluto (Ciclo 3)

- **Corte imediato de loop:** se o mesmo defeito permanecer aberto sem progresso real por **2 ciclos consecutivos** (Ciclos 1 e 2) ou se a correção quebrar fluxo já aprovado no ciclo anterior, interrompa antes do Ciclo 3 e entregue `Parcial.` com diagnóstico completo ao humano.
- **Teto absoluto (Ciclo 3):** se ainda restar defeito confirmado após o Ciclo 3, encerre sem tentar 4º ciclo, registre o ponto de parada em `ia/pendencias.md` e entregue `Parcial.` com causa raiz e recomendação.
