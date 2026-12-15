# Provedores · configuração na adoção

## 1 · Escolher modelos e esforços

Uma mesma origem pode chamar os outros dois CLIs locais pelo terminal. Isso cria sessões de trabalho independentes. Não existe um canal comum de subagentes entre os três produtos. O coordenador envia a missão e lê a resposta. A mesma raiz dá acesso ao trabalho, sem sincronização automática de históricos, permissões, navegador ou credenciais.

De cada origem, avalie três destinos. Use `claude -p` para Claude, `codex exec` para Codex e o CLI `agy` para Gemini. No próprio cliente, prefira subagente nativo independente. Admita o próprio CLI em sessão nova se necessário e permitido. Se o cliente proíbe invocar outro agente, não use o shell para contornar a restrição.

Consulte a documentação oficial, versão local, seletor autenticado e ajuda de cada CLI. Apresente ao humano uma lista por provedor com os cinco papéis, identificadores recentes realmente disponíveis, esforço suportado e recomendação. Prefira baixa latência para rápido, equilíbrio para padrão, maior raciocínio para avançado e revisão, e capacidade de operar a superfície para QA. Confirme em bloco também o modelo e esforço da sessão principal de cada origem, escolhidos no próprio cliente.

Se o controle vier embutido no identificador ou for fixo, explicite isso. Registre o valor aceito. Não prometa fixar internamente o que a ferramenta não expõe. Para modelo e esforço, basta a configuração explícita oficialmente suportada, salvo sinal de rejeição, troca ou incompatibilidade.

## 2 · Conferir conta e limite de gasto

Antes de cada uso, confira a origem e o ambiente efetivo do filho, inclusive ajustes herdados. Inspecione só a presença de credenciais e o método selecionado. Nunca mostre valores ou arquivos de login.

- **[Claude Code](https://code.claude.com/docs/en/authentication)** — confira `claude auth status`. Em `-p`, a recusa interativa de `ANTHROPIC_API_KEY` não vale. Nuvem, `ANTHROPIC_AUTH_TOKEN`, essa chave, `apiKeyHelper`, `CLAUDE_CODE_OAUTH_TOKEN` e perfis explícitos podem preceder o login da assinatura. Descarte também gateway, Console e troca de conta por expiração. Confira `/usage`, [custos](https://code.claude.com/docs/en/costs) e [termos](https://code.claude.com/docs/en/legal-and-compliance).
- **[Codex](https://developers.openai.com/codex/auth/)** — confirme ChatGPT em `codex login status`. Em `exec`, `CODEX_API_KEY` pode substituir o login salvo. Confira provedor e perfil ativos, uso de `OPENAI_API_KEY` ou outra chave pelo provedor, token de acesso e identidade de carga de trabalho.
- **[Antigravity](https://antigravity.google/docs/install/)** — confirme a conta Google do plano no CLI. Com `modelProvider` em `gemini`, o CLI exige `GEMINI_API_KEY` e usa a API diretamente. A variável sozinha não seleciona esse modo. Confira [plano](https://antigravity.google/docs/plans/), `agy usage` e uso adicional de AI Credits em `/config`.

Confirme nas condições do plano e nos controles da conta que o uso individual autorizado cabe na franquia, inclusive no modo não interativo e a partir de outro cliente. Login isolado não basta. Suspenda a rota se houver recarga, excedente, conversão automática em créditos, método alternativo ativo ou dúvida de cobertura. Não altere preferências sem autorização nem transfira tokens entre clientes.

## 3 · Instalar perfis locais

Materialize os cinco perfis da pasta escolhida. Substitua marcadores pelos valores confirmados e confira precedência de configurações pessoais, organizacionais e de projeto. Mescle arquivos existentes preservando proteções. Não instale modelos de arquivo no destino com marcadores.

- [Claude](perfis/claude) — instale os perfis em `.claude/agents/*.md`, os ajustes em `.claude/settings.json` e a importação `@AGENTS.md` em `CLAUDE.md`.
- [Codex](perfis/codex) — use `.codex/agents/*.toml` e `.codex/config.toml` no projeto confiável.
- [Antigravity](perfis/antigravity) — use `.agents/agents/*.md`. Confirme leitura do `AGENTS.md` ou aponte para ele por instrução nativa.

Confira os formatos de [Claude](https://code.claude.com/docs/en/sub-agents), [Codex](https://developers.openai.com/codex/subagents/), [configuração do Codex](https://developers.openai.com/codex/config-reference/) e [Antigravity](https://antigravity.google/docs/subagents/). No Antigravity o campo de modelo do subagente pode aceitar apenas categorias como `flash` ou `pro`. Não confunda categoria com identificador exato. Se a categoria não fixar a variante acordada, prefira o CLI `agy` com modelo explícito. Não adicione campo de esforço não documentado.

### Limites dos perfis

- **Codex** — subagentes herdam sandbox, política de aprovação e provedor da origem. O TOML do papel não os substitui. Se a origem admite escrita, abra o revisor via CLI em leitura. Confira também se o cliente permite contexto sem histórico.
- **Claude** — confira `/tasks` e eventuais sobreposições de esforço. Teste as ferramentas de busca no sistema instalado. Regras de negação por comando são proteção parcial.
- **Antigravity** — valide no cliente os nomes das ferramentas de busca antes de substituir os dois marcadores do revisor. Candidatas a conferir são `grep_search` e `find_by_name` do [vocabulário de ferramentas](https://antigravity.google/docs/ide/hooks/). Nomes de eventos podem diferir das ferramentas disponíveis. Um nome inválido pode travar o perfil. Sem busca nativa comprovada, use apenas `read_file` e `send_message` com um índice completo de caminhos e busca textual pelo coordenador a pedido, se houver comunicação de ida e volta. Sem descoberta suficiente, bloqueie a rota.

## 4 · Habilitar processos independentes

Confirme a ajuda local. Os moldes abaixo pressupõem PowerShell moderno na raiz. Substitua os campos com valores aceitos e confira como o shell preserva aspas. Cada processo recebe o cabeçalho de `ia/equipe.md` e o pacote do papel. O CLI não herda automaticamente o perfil do subagente.

### Transporte

Envie a mensagem inteira pela entrada padrão em UTF-8. Feche a entrada e acompanhe a saída e os diagnósticos separadamente. Nunca componha comandos com conteúdo do pedido, diff ou saída de outra ferramenta. Argumentos podem vazar no histórico e na lista de processos ou sofrer truncamento. Sem entrada segura, use uma referência curta a um pacote Markdown temporário protegido e legível pelo destino. Mantenha-o fora do produto, confira a leitura integral e remova só o arquivo criado após o encerramento. Para QA, esse pacote deve conter apenas a missão pública autorizada. Sem transporte seguro, bloqueie a rota.

### [Claude Code](https://code.claude.com/docs/en/cli-reference)

Exemplo de executor para um escopo fictício, com Bash disponível e suíte local já inspecionada.

```text
claude -p --output-format json --no-session-persistence --model MODELO --effort ESFORCO `
  --permission-mode dontAsk --tools "Read,Grep,Glob,Edit,Write,Bash" --disallowedTools "mcp__*" `
  --allowedTools "Edit(./apps/web/src/**)" "Write(./apps/web/src/**)" `
  "Bash(pnpm --filter @agenda/web test)"
```

Na resposta, confira `subtype`, `is_error`, `result` e, quando disponíveis, `permission_denials` e `modelUsage`. Distinga o modelo principal de chamadas auxiliares.

Use [permissões](https://code.claude.com/docs/en/permissions) mínimas por missão. Adapte caminhos, comandos exatos, shell e diretório. Confira permissões herdadas e scripts transitivos. `dontAsk` recusa ações que pediriam confirmação, mas mantém permissões prévias. Na revisão, substitua a lista de ferramentas por `Read,Grep,Glob`, retire as autorizações de escrita e terminal e entregue o diff. Para QA por HTTP use apenas leitura do contrato e cliente público aprovado com alvo delimitado. Retire permissões do executor.

### [Codex](https://developers.openai.com/codex/noninteractive/)

```text
codex exec --json --ephemeral --model MODELO -c 'model_reasoning_effort="ESFORCO"' `
  -c 'approval_policy="never"' --sandbox workspace-write -
```

Leia o JSONL até o fim. Confira ações e saídas em `item.*`, mensagens, `error`, `turn.failed` e `turn.completed`. O encerramento do turno não atesta o sucesso de cada comando.

Confira raízes de escrita e saídas de teste. Para revisão, QA ou diagnóstico sem edição, use `read-only`. Verifique separadamente rede, navegador e canal de evidência no ambiente efetivo.

### [Antigravity](https://antigravity.google/docs/cli/headless/)

Consulte `agy models`. Confirme o identificador Gemini e o esforço suportado. Omita `--effort` apenas quando a variante já fixar o esforço acordado ou o modelo tiver esforço fixo.

```text
agy --input-format stream-json --output-format stream-json --model MODELO --effort ESFORCO --sandbox
```

Envie um único evento JSON em uma linha, com o pacote serializado no campo de conteúdo.

```json
{"event":"user","message":{"content":"DELEGAÇÃO ASTRA | papel=revisor | rodada=1\nExemplo incompleto"}}
```

Sem `--mode`, confirme o modo de permissão com revisão (`request-review`). Confira em `init` os campos disponíveis, inclusive o modelo solicitado. Bloqueie permissões mais amplas. Confira `step_update`, `result`, erros e recusas em stderr. O sandbox cobre terminal. Verifique separadamente edição, leitura e permissões herdadas. Para executor, confira regras nativas como `write_file(/raiz/apps/web/src)` e `command(regex:^pnpm test$)` no ambiente isolado. Não amplie configurações pessoais para uma missão. Se a revisão externa permitir escrita, descarte a rota.

### Evidência e isolamento

Nunca use aprovação irrestrita. Se o executor não puder rodar um teste autorizado, resolva a permissão delimitada ou rode o comando exato pelo coordenador e devolva a evidência. Para revisão sem shell, siga o transporte da diferença em `ia/avaliacao.md`. Para QA, teste no próprio destino o acesso ao alvo e a devolução da evidência. Se uma captura for indispensável, reserve saída temporária autorizada fora da árvore do produto. Permissões técnicas não garantem por si só o isolamento de contexto.

## 5 · Comprovar cada rota

Na adoção, deixe a execução pendente. No primeiro uso real autorizado de cada rota, confirme a cobertura da assinatura antes de iniciar e reúna as evidências durante a tarefa.

- **Chamada** — confirme sessão independente autenticada, contrato lido e resposta recuperada.
- **Execução** — confira saída, erros, recusas e efeito real, mesmo com código zero. Compare os diagnósticos disponíveis com a seleção. A ausência de telemetria opcional não bloqueia o papel. Registre como observado só o que o cliente informou.
- **Cobrança** — confirme a cobertura do modo pelo passo 2 e confronte o uso com a franquia da conta. JSON, custo estimado e login não demonstram sozinhos a origem da cobrança.

Confirme o trabalho de cada nível pelo resultado da implementação e dos testes. Na revisão, confirme leitura da diferença e dos consumidores em modo somente leitura. Para QA, exija ação pública com resultado observável e evidência recuperável por superfície. Restaure o estado. Confirme que não houve pedido de equipe recursivo.

Registre as provas conforme “Como atualizar uma rota” em `ia/manutencao.md`. Marque como **pendente** o que não foi demonstrado. Revalide após mudanças relevantes. Não presuma que o navegador da sessão principal esteja disponível no CLI filho.
