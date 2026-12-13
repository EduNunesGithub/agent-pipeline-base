# Fatos Operacionais do Projeto

Guarda exclusivamente informações verificadas que Orquestrador, Implementadores e Revisor precisam para operar e que não estão explícitas no código nem no `README.md`. O `qa` nunca lê este arquivo (o orquestrador extrai daqui apenas o ponto de entrada público para compor o Charter).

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

## Ambiente de QA (validação viva)

Informações usadas **exclusivamente pelo Orquestrador** para subir/confirmar o ambiente executável e preencher o Charter do `qa` (`ia/validacao-qa.md`), sem jamais registrar segredos reais nem credenciais de produção:

```text
# Substitua pelos fatos conferidos do projeto destino na adoção:
# - Superfície(s): Web | Mobile | API pública | CLI
# - Ponto de entrada local: <URL, porta, comando do binário ou emulador>
# - Contrato público (se API/CLI): <URL de OpenAPI/Swagger ou comando --help>
# - Ferramenta/MCP usada pelo QA: <ex.: Playwright MCP, browser nativo, Maestro/Appium MCP, cliente HTTP>
# - Perfis/seed locais de teste: <contas locais não sensíveis ou comando de reset/seed, se aplicável>
# - Limitações conhecidas de ambiente: <ex.: sem emulador iOS em CI/Windows — vira pendência de QA>
```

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
