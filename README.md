# Astra · Desenvolvimento com agentes

Delegue uma mudança na conversa em que já trabalha. Escolha a equipe uma vez por conversa. O coordenador acompanha a entrega até a verificação na aplicação real e devolve o resultado com as evidências que importam.

**Comece por [Adoção](ADOCAO.md).** Este repositório é um catálogo. Mantenha-o fora do projeto e leve apenas o que o projeto usa.

> Adote esta base em [destino]. Siga ADOCAO.md, preserve o trabalho existente e combine comigo os modelos e esforços antes de configurar os papéis.

## Como uma entrega funciona

- **Coordenador** — delimita a tarefa, prepara o ambiente e verifica o aceite e a restauração.
- **Executor** — decide a arquitetura dentro das regras, implementa e testa.
- **Revisor** — avalia a mudança de forma independente e fundamenta o parecer.
- **QA** — opera a versão entregue como usuário ou consumidor e relata o que observou.

A [entrada](nucleo/AGENTS.md) encaminha ao [fluxo](nucleo/ia/fluxo.md). A [seleção de equipe](nucleo/ia/equipe.md) vale para Claude Code, Codex e Gemini pelo Antigravity. A [configuração](PROVEDORES.md) explica os limites das assinaturas, do terminal e do isolamento.

## O que se combina

O [catálogo técnico](templates/README.md) conserva as convenções de engenharia de `agent-pipeline-base`, revisão `426b3d8`. TypeScript, monorepo, NestJS, Next.js e React Native entram por necessidade. O núcleo atende também a outras linguagens com regras locais.

Tudo que opera no destino é Markdown ou configuração nativa. Não há serviço em segundo plano. Uma sessão externa só trabalha enquanto a origem puder executar e acompanhar o CLI autorizado.
