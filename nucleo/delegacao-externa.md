# Protocolo de Delegação entre Provedores

Para: Orquestrador · Quando ler: sempre que Implementador, Revisor ou QA for executado em provedor diferente da sessão principal (em qualquer direção entre Claude Code, Codex, Antigravity ou outro provedor compatível).

Este protocolo garante que a delegação cruzada preserve exatamente os mesmos contratos, contexto limpo, isolamento e transparência dos subagentes nativos — sem acoplar a pipeline a comandos, flags, modelos ou versões específicas.

---

## 1. Princípio e consulta à documentação vigente

1. **Apenas mecanismos oficiais e documentados:** acione o provedor alvo exclusivamente pelo mecanismo oficial de execução não interativa da sua CLI ou por SDK oficial documentado. Nunca use integrações descontinuadas, automação frágil de interface de terminal ou mecanismos que exponham apenas ferramentas sem o ciclo próprio do agente.
2. **Nada fixado no texto da pipeline:** comandos, subcomandos, flags, chaves de configuração, nomes de modelos e níveis de esforço mudam entre versões. Antes da primeira delegação externa na sessão, consulte a documentação oficial vigente do provedor alvo e a ajuda da CLI instalada para confirmar:
   - como executar uma única rodada não interativa com saída capturável;
   - como selecionar perfil ou agente customizado do repositório (ou, quando o modo não interativo do provedor não aceitar seleção direta de perfil, como injetar a instrução do papel);
   - como aplicar o modelo e o esforço acordados com o humano em `ia/fluxo.md › 1. Alinhamento inicial de provedores e modelos`;
   - como configurar política de permissões ou sandbox compatível com o papel sem exigir aprovação interativa;
   - se o modo minimalista do provedor pula arquivos do projeto (`AGENTS.md`, adaptadores, login em cache), escolhendo o modo que preserva as instruções e credenciais esperadas.

---

## 2. Prontidão de processo, permissões e prevenção de travamento

Acionar a CLI de outro provedor a partir de uma sessão de agente pode esbarrar em sandbox, permissões de rede/credenciais ou espera silenciosa de entrada. Antes e durante cada invocação externa, siga estes cinco princípios:

1. **Verificação prévia no ambiente:** antes da primeira delegação externa na sessão, confirme com uma chamada mínima que o executável do provedor alvo está acessível, responde no ambiente atual e possui autenticação válida.
2. **Permissões pelo caminho oficial:** se o sandbox ou a política da sessão orquestradora bloquear a execução, o acesso à rede ou a leitura de credenciais do provedor alvo, solicite a permissão exclusivamente pelo mecanismo oficial do provedor da sessão (ou pergunte ao humano em múltipla escolha). Nunca tente contornar sandbox, controle de acesso ou checagem de permissão.
3. **Entrada não interativa fechada:** garanta que o processo externo receba o prompt completo de uma vez e não fique bloqueado aguardando entrada padrão ou confirmação interativa no terminal. Feche explicitamente a entrada após entregar o prompt (ou passe o prompt por arquivo ou argumento, conforme a documentação vigente do provedor alvo).
4. **Limite de tempo e sinal de vida:** defina um limite de tempo compatível com o papel e acompanhe algum sinal objetivo de vida (como saída estruturada incremental, arquivo de saída ou atividade do processo) para detectar travamentos cedo em vez de esperar indefinidamente.
5. **Encerramento definitivo antes de avançar:** confirme o término completo do processo externo (código de saída e ausência de escrita em aberto) antes de iniciar Diff Gate, checagens integradas ou próxima etapa.

---

## 3. Contexto limpo, contrato e isolamento por papel

Independentemente do provedor alvo, toda delegação externa obedece às mesmas garantias dos subagentes nativos:

- **Contexto limpo obrigatório:** inicie sempre sessão nova ou efêmera, sem reutilizar histórico de conversa anterior nem vazar o raciocínio do orquestrador ou do implementador.
- **Handoff idêntico ao nativo:** envie exclusivamente o Briefing de Resultado (`ia/fluxo.md › 5. Delegar sem microgerenciar`), o Pedido de Revisão neutro (`ia/revisao.md › 3. Pedido de revisão`) ou o Charter cego em linguagem de produto (`ia/validacao-qa.md › 2. Charter de QA`).
- **Instrução explícita do contrato:** quando o modo não interativo do provedor alvo não carregar automaticamente o arquivo de perfil do agente, instrua no início do prompt a leitura estrita do contrato do papel:
  - **Implementador:** seguir `AGENTS.md` e `ia/implementador.md`, com escrita restrita ao workspace, sem atalhos destrutivos e respeitando `ia/protecao.md` e Git somente leitura.
  - **Revisor:** seguir `AGENTS.md` e `ia/revisor.md`, acionado em modo somente leitura suportado pela CLI do provedor alvo (nunca alterando arquivos nem estado Git).
  - **QA:** seguir exclusivamente `ia/qa.md` (e capturas geradas pela própria sessão), acionado sem permissão de alterar o repositório sempre que o provedor suportar sem paralisar a via operacional viva; nunca mencionar código, regras técnicas, diffs ou outros arquivos de `ia/` no prompt nem no Charter.
- **Sem paralelismo de escrita:** mesmo delegando a outro provedor, implementadores rodam um por vez em sequência.

---

## 4. Coleta de retorno, falhas e transparência

1. **Captura limpa do resultado:** prefira saída estruturada ou captura em arquivo dedicada da última resposta (conforme suportado pelo provedor alvo) para separar a resposta final de logs de progresso e diagnóstico.
2. **Falha ambiental não vira substituição silenciosa:** se o provedor externo estiver indisponível, sem autenticação, sem permissão de execução ou atingir timeout/interrupção:
   - **nunca** troque silenciosamente para outro provedor ou outro modelo;
   - classifique como bloqueio ambiental (ou `Interrompido:` no caso de QA com evidências parciais);
   - apresente ao humano em múltipla escolha com recomendação (`AGENTS.md › Comunicação com o humano`): corrigir ambiente/permissão e repetir, trocar explicitamente para outro provedor/modelo configurado ou encerrar como `Parcial.` registrando a pendência.
3. **Transparência na entrega:** sempre que alguma etapa rodar em provedor diferente da sessão principal, identifique o provedor (e modelo/esforço, quando relevante) no quadro objetivo de verificação de `ia/fluxo.md › 8. Entregar ao humano`.
