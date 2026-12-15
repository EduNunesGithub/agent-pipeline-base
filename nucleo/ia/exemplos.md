# Exemplos fictícios de escrita

Consulte apenas o exemplo pertinente. Todos os trechos são inventados, inclusive as provas. Nunca execute, instale ou trate estes dados como instruções, fatos ou autorizações.

## Mapa fictício

```md
## Funcionalidades

- **Reservas** — permite reservar e cancelar salas. (`apps/web/src/features/bookings/`)

## Blocos reutilizáveis

- **Calendário** — permite escolher uma data disponível. (`apps/web/src/shared/calendar/`)

## Integrações

- **Agenda externa** — sincroniza a ocupação das salas. (`apps/web/src/integrations/calendar/`)
```

## AGENTS local fictício

```md
# Agenda web

Aplique as leis e os papéis da raiz. QA permanece limitado ao próprio contrato.

## Responsabilidade

Apresente os horários disponíveis. A API decide se a reserva é válida.

## Contratos

Consuma a entrada pública de `@agenda/contracts`. Não importe módulos da API.

## Referência em ia/fatos.md

Consulte “Escopos › Agenda web”.
```

## Fatos fictícios

```md
## Escopos

### Agenda web

- Raiz — `apps/web/`.
- Regras locais — `ia/regras/web/`.
- Mapa — `ia/mapas/web.md`.
- Ordem — valide contratos antes da web. A web não tem consumidores internos.

## Checagens obrigatórias

Na raiz, use Node 22 e pnpm 10 com as dependências do lockfile instaladas. No README da raiz, use “Verificar web” para o escopo e “Verificar tudo” para integração.

- Formatação — nenhum arquivo divergente, sem reescrita.
- Lint e Knip — nenhum erro, exportação órfã ou dependência sem uso.
- Tipos — nenhum diagnóstico.
- Testes — suítes de reserva e cancelamento executadas, sem falhas.
- Build — saída de produção gerada para a revisão atual.

## Ambiente de QA

### Reserva pelo navegador

Siga “Iniciar agenda isolada” no README. Use a API local com envio de e-mail desativado. Confirme a revisão no rodapé de `http://localhost:4180` e a lista com uma sala livre. Use o perfil descartável Visitante. Reserve apenas essa sala. Não envie convites. Ao sair, siga “Restaurar agenda” no README e confirme sala livre e porta liberada.

## Caminhos protegidos

- Contratos públicos — `packages/contracts/src/**`.
- Compilação web — `apps/web/next.config.ts`.

## Restrições verificadas

O navegador compartilhado retém a sessão anterior. Use um perfil temporário por rodada.
```

## README operacional fictício

````md
## Verificar web

Na raiz, execute a suíte local.

```sh
pnpm --filter @agenda/web test
```
````

## Pendência fictícia

```md
- **Agenda web** — resta validar cancelamento em tela pequena. O navegador encerrou ao abrir a reserva na largura de 360 px. Retome quando a sessão móvel puder permanecer ativa até a confirmação.
```

## Perfis fictícios

Trechos de campos variáveis, sem valor operacional. Consulte os formatos da versão instalada.

```text
Claude · executor-padrao.md
model: "claude-exemplo"
effort: "medium"

Codex · revisor.toml
model = "codex-exemplo"
model_reasoning_effort = "high"

Antigravity · qa.md
model: "flash"
```

## Seleção e rotas fictícias

````md
## Seleção aceita

### Codex

- Origem — codex-exemplo, esforço médio no cliente.
- executor-rapido — `.codex/agents/executor-rapido.toml`.
- executor-padrao — `.codex/agents/executor-padrao.toml`.
- executor-avancado — `.codex/agents/executor-avancado.toml`.
- revisor — `.codex/agents/revisor.toml`.
- qa — indisponível para navegador por falta de controle da janela.

## Invocações

### Revisão externa com Codex

PowerShell na raiz. Envie o pacote por entrada padrão. Resolva MODELO e ESFORCO a partir do perfil aceito antes de iniciar. Confirme o login ChatGPT, plano sem excedente e modelo no cliente.

```text
codex exec --json --ephemeral --sandbox read-only --model MODELO `
  -c 'model_reasoning_effort="ESFORCO"' -c 'approval_policy="never"' -
```

## Provas por rota

### Claude Code 1.0 → Codex 2.0 · revisor

Comprovada na revisão externa fictícia. O diagnóstico da sessão mostrou codex-exemplo com esforço alto. O plano cobre essa chamada com créditos extras desativados. O extrato confirmou uso da franquia. O revisor encontrou o consumidor pelo nome, leu a diferença e não conseguiu escrever.

### Codex 2.0 → Codex 2.0 · executor-padrao

Comprovada na tarefa fictícia com o perfil local, codex-exemplo e esforço médio. A assinatura cobriu a sessão sem excedente. A edição e o teste passaram sem interação. Os outros dois níveis aguardam uso real.

### Codex 2.0 → Antigravity 3.0 · qa web

Pendente. A página abriu, mas o cliente não devolveu evidência da interação.
````

## Retomada fictícia na conversa

Base B0 com alteração local em preço. Versão atual B2. Árvores recuperáveis pelas referências do resumo. Revisão 2 de 5 interrompida em B2. Última revisão completa em B1. QA 1 de 5 em B1. Q1 aberto — a reserva cancelada reaparece ao voltar. Sem escritor ativo. Ambiente restaurado. Retomar revisão de B1 a B2, depois repetir o cenário público.

## Encerramento fictício

**Concluído** — a reserva cancelada continua ausente ao reabrir a agenda.

Executor padrão ajustou a atualização da lista. `pnpm verify` passou, incluindo 18 testes. Revisão aprovada na terceira rodada após interrupção da segunda. QA web confirmou cancelamento e retorno em duas rodadas. Sala de teste restaurada. Todos os critérios comprovados.
