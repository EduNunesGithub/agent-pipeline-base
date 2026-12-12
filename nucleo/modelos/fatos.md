# Fatos Operacionais do Projeto

Guarda exclusivamente informações verificadas que os agentes precisam para operar e que não estão explícitas no código nem no `README.md`.

## Estado da pipeline

`em adoção` <!-- Altere para `em uso` somente ao concluir a Etapa 6 de ADOCAO.md -->

## Checagens obrigatórias

Comandos verificados na prática (instalação e execução ficam no `README.md` raiz):

### Completas (portão final do Orquestrador)

```bash
# Substitua pelos comandos reais conferidos no projeto destino
# <comando-de-formato>
# <comando-de-lint>
# <comando-de-tipos-ou-compilacao>
# <comando-de-testes>
# <comando-de-build>
```

### Por escopo (usadas pelos implementadores durante a tarefa)

```bash
# Substitua pelos comandos com filtro por módulo, pacote ou arquivo
# <comando-de-checagem-com-escopo>
```

## Ambiente de QA

<!-- Por app, informe apenas o que faltar no README: alvo isolado, perfis sintéticos, ferramentas disponíveis, limites de efeitos externos, descarte autorizado e lacunas. Nunca inclua segredos. -->

## Caminhos protegidos

Qualquer criação, alteração ou remoção nestes caminhos exige autorização explícita em `Protegidos autorizados` na delegação e destaque obrigatório na entrega final (`ia/protecao.md`):

```text
AGENTS.md
CLAUDE.md
GEMINI.md
.claude/**
.codex/**
.agents/**
.agent/**
ia/**
# Na adoção, acrescente os caminhos reais do projeto destino:
# - manifestos de dependências e arquivos de lock
# - configurações de compilador, linter, formatador, testes e framework
# - pipelines de CI/CD, containers e infraestrutura
# - schemas e migrações de banco de dados
# - módulos críticos de autenticação e segurança
```

## Armadilhas conhecidas

Registre aqui **apenas** armadilhas concretas que já causaram erro real e que o código ou as ferramentas não avisam sozinhas. Remova assim que deixarem de existir.

Nenhuma registrada até o momento.
