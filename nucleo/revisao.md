# Protocolo de Revisão Caixa-Branca e Convergência

Para: Orquestrador · Quando ler: sempre que a entrega acionar qualquer sinal de risco de `ia/fluxo.md › 7. Validar, revisar e acionar QA` ou exigir reauditoria pós-QA.

Governa quando acionar o `revisor`, como isolar diffs com snapshots limpos, como arbitrar achados e contestações, como conduzir reauditoria após QA e como garantir convergência em até 5 ciclos.

---

## 1. Pré-requisitos

1. **Portão determinístico verde:** todas as checagens completas aplicáveis de `ia/fatos.md` passaram após o encerramento definitivo da escrita do implementador.
2. **Revisão do conjunto integrado:** revise a entrega coesa após integração, evitando micro-revisões fragmentadas.
   - **Exceção:** em tarefas multifase de alto risco (como fundação ou contrato compartilhado consumido pela fase seguinte), uma revisão antecipada da fundação é permitida.
3. **Instância nova e neutra:** o `revisor` nunca herda o histórico do orquestrador nem o raciocínio do implementador (seja nativo ou acionado via `ia/delegacao-externa.md`).

---

## 2. Snapshot limpo entre ciclos

Para isolar exatamente o que mudou entre ciclos **sem criar commits temporários, sem stash e sem tocar `.git/index` nem o working tree**, capture um hash de árvore Git (`<tree-hash>`) usando índice temporário fora do repositório. O mecanismo captura arquivos alterados, novos não rastreados e remoções.

- Se o working tree já começar com alterações prévias antes da tarefa, capture `<tree-0>` antes da primeira delegação para isolar o Ciclo 1 (`git diff <tree-0> <tree-1>`).
- Antes de mandar corrigir um bloqueio, capture `<tree-anterior>`; ao finalizar a correção, capture `<tree-atual>`.

**Linux e macOS (shell POSIX):**

```sh
tmp_idx="/tmp/pipeline-rev-$$"
trap 'rm -f "$tmp_idx"' EXIT
rm -f "$tmp_idx"
GIT_INDEX_FILE="$tmp_idx" git add -A
tree_hash=$(GIT_INDEX_FILE="$tmp_idx" git write-tree)
echo "$tree_hash"
```

**Windows (PowerShell):**

```powershell
$tmpIdx = Join-Path $env:TEMP "pipeline-rev-$PID"
Remove-Item -Force -ErrorAction SilentlyContinue $tmpIdx
try {
  $env:GIT_INDEX_FILE = $tmpIdx
  git add -A
  $treeHash = git write-tree
  Write-Output $treeHash
} finally {
  Remove-Item Env:GIT_INDEX_FILE -ErrorAction SilentlyContinue
  Remove-Item -Force -ErrorAction SilentlyContinue $tmpIdx
}
```

Nas reauditorias (Ciclos 2 a 5 e pós-QA), o revisor inspeciona exclusivamente o delta via comando somente leitura:

```sh
git diff <tree-anterior> <tree-atual>
```

> Por quê: objetos de árvore não referenciados não alteram branch, histórico, índice nem working tree (sendo recolhidos pelo GC do Git) e oferecem diff reproduzível inclusive para arquivos novos.

---

## 3. Pedido de revisão

Envie exclusivamente o modelo neutro abaixo — nunca inclua delegações antigas, tentativas anteriores ou justificativas defensivas:

```markdown
Pedido de revisão · Ciclo <1 a 5>

Objetivo:
<o que o humano pediu, como resultado verificável>

Critérios de aceitação:
- <critérios do pedido e implicações diretas>

Escolhas declaradas:
- <decisões relevantes tomadas em aberto e caminhos protegidos autorizados, com motivo>

Base da mudança:
<Ciclo 1: referência base + arquivos modificados/novos, ou `git diff <tree-0> <tree-1>` se houve alterações prévias>
<Ciclos 2 a 5 ou pós-QA: rode `git diff <tree-anterior> <tree-atual>` para auditar apenas as correções>

Escopo de regras:
- <arquivos de ia/regras/ aplicáveis aos arquivos modificados>

Achados anteriores:
- <apenas nos ciclos 2 a 5: achados bloqueantes pendentes do ciclo anterior>
```

---

## 4. Arbitragem, descarte fundamentado e contestação

Ao receber `Bloquear:`, atue como árbitro técnico — nunca como repassador automático nem descartando por intuição:

1. **Descarte apenas com prova objetiva verificada:** você só pode descartar um achado antes de enviá-lo ao implementador se provar por:
   - leitura direta de arquivo e linha que já garantem o comportamento;
   - execução de teste ou checagem que refuta o problema;
   - trecho verificável da documentação oficial da versão instalada; ou
   - enquadramento literal em exclusão de `ia/revisor.md › 3. Protocolo anti-viés` (Filtro 3).
   - Na dúvida, não descarte: envie ao implementador para corrigir ou contestar.
2. **Envio ao implementador:** repasse os achados procedentes com evidência e base, sem prescrever a solução.
3. **Contestação fundamentada:** verifique a prova do implementador diretamente na fonte citada:
   - prova sólida: aceite a contestação e encerre o achado sem exigir mudança artificial;
   - defesa insuficiente: devolva apontando exatamente o ponto não refutado.
4. **Itens `De passagem:`:** confirme no código. Se for quebra real grave fora do escopo, registre em `ia/pendencias.md` e leve ao humano na entrega em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`). Nunca bloqueia a entrega atual.

---

## 5. Limite de ciclos, triagem pós-ciclo 2 e anti-oscilação

O limite máximo é de **5 ciclos de revisão** por tarefa (`Inconclusivo:` não conta como ciclo; repita uma vez em instância nova e, se persistir, reporte na entrega).

| Ciclo | Escopo do Revisor | Controle |
| :--- | :--- | :--- |
| Ciclo 1 | Auditoria completa da mudança | Baseline técnico |
| Ciclo 2 | Bloqueios do Ciclo 1 + regressões no delta | Capturar `<tree-1>` antes de corrigir |
| Gate pós-ciclo 2 | Alerta obrigatório ao Orquestrador | Triagem de causa raiz (seção 5.1) |
| Ciclos 3 a 5 | Bloqueios pendentes + regressões no delta | Convergência monotônica (seção 5.2) |

### 5.1 Triagem obrigatória após o Ciclo 2

Se a mudança não for aprovada ao final do Ciclo 2, interrompa o ritmo automático e diagnostique a causa raiz antes de abrir o Ciclo 3:

1. **Oscilação:** um ajuste está revertendo outro ou o mesmo problema reaparece sob outra forma?
2. **Viés ou deriva:** os bloqueios restantes são discussões subjetivas sem falha concreta nem regra violada?
3. **Ambiguidade ou conflito:** falta decisão de produto do humano ou duas regras estão em conflito direto?
4. **Subdimensionamento do executor:** o implementador atual não está resolvendo a causa raiz de forma limpa?

Ação obrigatória após a triagem:

- **Oscilação real, conflito de regras ou ambiguidade de produto:** pare imediatamente e escale ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`) — não queime os ciclos 3 a 5.
- **Causa técnica acionável** (como regressão clara ou subida para `executor-avancado`): prossiga para os ciclos 3 a 5 e sinalize obrigatoriamente na entrega final que a revisão passou de 2 ciclos, com quantidade e motivo.

### 5.2 Convergência monotônica e corte de loop

- A partir do Ciclo 3, o conjunto de bloqueios reais precisa diminuir (ou migrar apenas para regressão pontual nova comprovada no diff).
- **Corte imediato de loop:** se o mesmo achado permanecer aberto sem progresso real por 2 ciclos consecutivos, ou se o diff oscilar entre estados anteriores, interrompa antes do Ciclo 5 e entregue `Parcial.` com diagnóstico e opções em múltipla escolha ao humano.
- **Teto absoluto (Ciclo 5):** se restar bloqueio confirmado após o Ciclo 5, encerre sem abrir um 6º ciclo, registre o ponto de parada em `ia/pendencias.md` e entregue `Parcial.` com causa raiz e recomendação.

### 5.3 Reauditoria cirúrgica após correção de QA

Quando o `qa` (`ia/validacao-qa.md`) reprovar a entrega, siga esta ordem cronológica estrita para isolar apenas o delta da correção:

1. **Antes de enviar a correção ao implementador:** se a tarefa já passou por revisão ou a correção puder tocar área de risco de `ia/fluxo.md › 7. Validar, revisar e acionar QA`, capture `<tree-anterior>` (`2. Snapshot limpo entre ciclos`).
2. **Depois da correção** (após encerramento confirmado da escrita, Diff Gate e checagens completas de `ia/fatos.md`): se a tarefa já passou por revisão ou a correção tocou área de risco, capture `<tree-atual>` e acione o `revisor` exclusivamente sobre `git diff <tree-anterior> <tree-atual>`, sem reabrir código já aprovado. Caso `<tree-anterior>` não tenha sido capturado antes porque a tarefa não havia passado por revisão e a correção passou a tocar área de risco, audite a entrega contra `<tree-0>` (ou referência base do repositório) para nunca gerar diff vazio.
3. **Trava anti-ping-pong (`Revisor ↔ QA`):** se uma correção exigida pelo `revisor` reintroduzir defeito de `qa` (ou vice-versa), trate imediatamente como conflito estrutural entre regra e requisito de produto — pare e escale ao humano em múltipla escolha com recomendação em vez de oscilar entre os dois agentes.
