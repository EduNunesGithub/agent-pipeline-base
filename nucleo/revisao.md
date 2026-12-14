# Protocolo de Revisão Caixa-Branca e Convergência

Este protocolo governa quando e como o orquestrador aciona o `revisor`, como captura snapshots limpos entre ciclos, como arbitra achados e contestações, como executa reauditorias cirúrgicas após correções de QA e como impede oscilações em até 5 ciclos.

---

## 1. Pré-requisitos antes de acionar o Revisor

1. **Portão determinístico verde:** todas as checagens completas aplicáveis em `ia/fatos.md` (lint, formato, tipos, testes, build) precisam estar passando.
2. **Revisão do conjunto integrado:** faça uma revisão da entrega coesa após a integração, não micro-revisões fragmentadas a cada passo trivial.
   - **Exceção:** em tarefas multifase de alto risco (ex.: fundação ou contrato compartilhado que a próxima fase vai consumir), uma revisão antecipada da fundação é permitida e conta dentro do controle de risco.
3. **Instância sempre nova e neutra:** o `revisor` nunca herda o histórico do orquestrador nem o raciocínio do implementador.

---

## 2. Snapshot limpo entre ciclos (sem commits nem mutação do repositório)

Para isolar exatamente o que mudou entre um ciclo de revisão e o próximo **sem criar commits intermediários, sem usar stash e sem tocar `.git/index` nem o working tree**, o orquestrador captura um hash de árvore Git (`<tree-hash>`) usando um índice temporário fora do repositório. Esse mecanismo registra arquivos rastreados alterados, arquivos novos ainda não rastreados e remoções.

Capture um snapshot ao final do estado auditado (`<tree-anterior>`, logo antes de mandar corrigir) e outro após o implementador finalizar a correção (`<tree-atual>`). Se o working tree já começar com alterações prévias não relacionadas antes da tarefa, capture também `<tree-0>` antes da primeira delegação para isolar o diff exato do Ciclo 1 (`git diff <tree-0> <tree-1>`).

**Bash / Zsh (Linux e macOS):**

```bash
tmp_idx="/tmp/pipeline-rev-$$"
trap 'rm -f "$tmp_idx"' EXIT
rm -f "$tmp_idx"
GIT_INDEX_FILE="$tmp_idx" git add -A
tree_hash=$(GIT_INDEX_FILE="$tmp_idx" git write-tree)
echo "$tree_hash"
```

**PowerShell (Windows):**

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

Na reauditoria (Ciclos 2 a 5), o revisor inspeciona exatamente o delta das correções rodando o comando somente leitura abaixo:

```bash
git diff <tree-anterior> <tree-atual>
```

> **Por quê:** objetos de árvore não referenciados não alteram branch, histórico, índice real nem working tree, sendo limpos automaticamente pela coleta de lixo do Git — ao mesmo tempo em que dão ao revisor um diff exato e reproduzível inclusive para arquivos recém-criados.

---

## 3. Pedido de revisão (handoff neutro)

Envie exclusivamente o modelo abaixo — **nunca** inclua delegações antigas, tentativas anteriores do implementador nem justificativas defensivas do "por que foi feito assim":

```markdown
Pedido de revisão · Ciclo <1 a 5>

Objetivo:
<o que o humano pediu, expresso como resultado verificável>

Critérios de aceitação:
- <critérios do pedido e implicações diretas>

Escolhas declaradas:
- <decisões relevantes tomadas em aberto e caminhos protegidos autorizados, com motivo>

Base da mudança:
<Ciclo 1: referência da base inicial + arquivos modificados/novos, ou `git diff <tree-0> <tree-1>` se o working tree já começou com alterações prévias>
<Ciclos 2 a 5 ou reauditoria pós-QA: rode `git diff <tree-anterior> <tree-atual>` para inspecionar exclusivamente as correções>

Escopo de regras:
- <arquivos de ia/regras/ aplicáveis aos arquivos modificados>

Achados anteriores:
- <somente nos ciclos 2 a 5: lista dos achados bloqueantes pendentes do ciclo anterior>
```

---

## 4. Tratamento de achados, descarte fundamentado e arbitragem

Ao receber `Bloquear:` do revisor, o orquestrador atua como árbitro técnico — nunca como repassador automático e nunca descartando por pressa ou intuição:

1. **Regra rigorosa para descarte pelo orquestrador:** o orquestrador **só pode** descartar um achado bloqueante antes de enviá-lo ao implementador mediante **prova objetiva verificada** — com o mesmo rigor exigido na contestação do implementador:
   - leitura direta do arquivo e linha que comprovam a garantia existente; ou
   - execução de teste/checagem que refuta o problema; ou
   - trecho verificável da documentação oficial da versão instalada; ou
   - enquadramento literal em uma exclusão de `ia/revisor.md › 3. Protocolo anti-viés` (por exemplo, preferência de estilo sem regra ou código fora do diff).
   - Na dúvida, **não descarte**: envie o achado ao implementador para corrigir ou contestar.
2. **Envio ao implementador:** envie os achados procedentes junto da evidência e da base, sem ditar a solução.
3. **Direito de contestação fundamentada:** se o implementador retornar uma `Contestação` comprovando com código, teste ou documentação oficial da versão instalada que o achado era falso positivo:
   - verifique a prova diretamente na fonte citada;
   - se a prova do implementador for sólida, **aceite a contestação** e remova o achado (sem exigir mudança artificial no código);
   - se a prova não sustentar a defesa, devolva ao implementador apontando exatamente o ponto não refutado.
4. **Itens `De passagem:`:** confirme no código; se for quebra real grave fora do escopo, registre em `ia/pendencias.md` e leve como pergunta com recomendação na entrega final. Não bloqueia a entrega atual.

---

## 5. Limite de ciclos, alerta pós-ciclo 2 e trava anti-oscilação

O limite máximo é de **5 ciclos de revisão** por tarefa (`Inconclusivo:` não conta como ciclo; repita uma vez com instância nova e, se persistir, reporte na entrega).

| Ciclo | Escopo permitido do Revisor | Regra de controle |
| :--- | :--- | :--- |
| **Ciclo 1** | Auditoria completa da mudança | Baseline de qualidade da entrega |
| **Ciclo 2** | Somente resolução dos bloqueios do ciclo 1 + regressões no `git diff <tree-1> <tree-2>` | Capturar `<tree-1>` antes de corrigir; proibido caçar defeito novo em código inalterado |
| **Gate pós-ciclo 2** | **Alerta obrigatório ao Orquestrador** antes de abrir o ciclo 3 | Executa triagem de causa raiz (ver seção 5.1) |
| **Ciclos 3 a 5** | Somente resolução dos bloqueios pendentes + regressões no diff entre snapshots | **Convergência monotônica obrigatória** (ver seção 5.2) |

### 5.1 Alerta e triagem obrigatória após o Ciclo 2

Se a mudança **não for aprovada ao fim do ciclo 2** (antes de iniciar o ciclo 3), o orquestrador interrompe o ritmo automático e diagnostica a causa raiz:

1. **Oscilação:** um ajuste está revertendo outro, ou o mesmo problema reaparece em formatos diferentes?
2. **Viés / implicância do revisor:** os bloqueios restantes são discussões de interpretação sem quebra concreta ou regra clara?
3. **Ambiguidade ou conflito:** falta uma decisão de produto do humano, ou duas regras estão em conflito direto?
4. **Subdimensionamento do executor:** o implementador atual não está conseguindo resolver a causa raiz de forma limpa?

**Ação obrigatória do orquestrador após a triagem:**

- **Detectou oscilação real, conflito de regras ou ambiguidade de produto:** **pare imediatamente** e escale ao humano com o diagnóstico objetivo — não queime os ciclos 3 a 5.
- **Detectou causa técnica acionável** (ex.: regressão real complexa que pede subida para `executor-avancado`, ou correção pontual clara): prossiga para os ciclos 3–5 e **sinalize obrigatoriamente na entrega final** que a tarefa ultrapassou 2 ciclos, informando quantos ciclos foram necessários e o motivo.

### 5.2 Convergência monotônica e corte de loop (Ciclos 3 a 5)

- A cada ciclo a partir do 3º, o conjunto de bloqueios reais precisa **diminuir** (ou migrar apenas para uma regressão pontual nova e comprovada no diff do ciclo).
- **Corte imediato de loop:** se o mesmo achado permanecer aberto sem progresso real por **2 ciclos consecutivos**, ou se o diff oscilar entre estados anteriores, interrompa imediatamente antes mesmo do ciclo 5 e entregue `Parcial.` com diagnóstico completo ao humano.
- **Teto absoluto (Ciclo 5):** se ainda restar bloqueio confirmado após o ciclo 5, encerre sem tentar um 6º ciclo, registre o ponto de parada em `ia/pendencias.md` e entregue `Parcial.` ao humano com causa raiz e recomendação.

### 5.3 Reauditoria cirúrgica após correção de QA

Quando o `qa` (`ia/validacao-qa.md`) reprovar uma entrega e o implementador corrigir o código (após confirmação de encerramento da escrita, Diff Gate e checagens completas de `ia/fatos.md`):

- Se a tarefa já passou por revisão ou a correção tocou área da matriz de risco (`ia/fluxo.md › 6. Validar, revisar e acionar QA`), capture o snapshot antes e depois da correção e acione o `revisor` **exclusivamente sobre `git diff <tree-anterior> <tree-atual>`**, sem reabrir código já aprovado.
- **Trava anti-ping-pong (`Revisor ↔ QA`):** se uma correção exigida pelo `revisor` reintroduzir defeito de `qa` (ou vice-versa), trate imediatamente como conflito estrutural entre regra e requisito de produto — **pare imediatamente** e escale ao humano em vez de oscilar entre os dois agentes.
