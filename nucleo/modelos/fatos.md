# Fatos Operacionais do Projeto

Para: Orquestrador, Implementadores e Revisor · Quando ler: para provedores configurados, comandos de checagem, caminhos protegidos e armadilhas. O `qa` nunca lê este arquivo (o orquestrador extrai daqui apenas os dados públicos para compor o Charter).

Guarda exclusivamente informações verificadas que não estão explícitas no código nem no `README.md` raiz.

## Estado da pipeline

`em adoção` <!-- Altere para `em uso` somente ao concluir a Etapa 7 de ADOCAO.md -->

## Provedores configurados

Preencha na adoção após consultar a documentação oficial vigente de cada provedor adotado e alinhar com o humano em múltipla escolha (`ADOCAO.md › Etapa 4 · Configuração de modelos e esforços por provedor`). Nunca invente identificadores de modelo ou níveis de esforço não verificados.

```text
# Substitua pelos valores confirmados com o humano na adoção:
# - Provedores adotados: <lista de provedores instalados e adotados no projeto>
# - Padrão da conversa: <provedor padrão da sessão ou combinação padrão entre provedores>
# - Configuração por provedor adotado (modelo e esforço acordados por papel):
#     - <provedor-1>:
#         - Orquestrador: modelo <modelo-acordado> · esforço <esforco-acordado>
#         - executor-rapido (Nível 1): modelo <modelo-acordado> · esforço <esforco-acordado>
#         - executor-padrao (Nível 2): modelo <modelo-acordado> · esforço <esforco-acordado>
#         - executor-avancado (Nível 3): modelo <modelo-acordado> · esforço <esforco-acordado>
#         - revisor: modelo <modelo-acordado> · esforço <esforco-acordado>
#         - qa: modelo <modelo-acordado> · esforço <esforco-acordado>
#         - Observação técnica (ex.: esforço sem campo próprio no arquivo do subagente): <fato verificado>
#     - <provedor-2>:
#         - (mesma estrutura para os 6 papéis e eventual observação técnica)
```

## Checagens obrigatórias

Comandos verificados na prática (instalação e execução ficam no `README.md` raiz):

### Completas

Usadas no portão final do Orquestrador:

```bash
# Substitua pelos comandos reais conferidos no projeto destino
# <comando-de-formato>
# <comando-de-lint>
# <comando-de-tipos-ou-compilacao>
# <comando-de-testes>
# <comando-de-build>
```

### Por escopo

Usadas pelos implementadores durante a tarefa:

```bash
# Substitua pelos comandos com filtro por módulo, pacote ou arquivo
# <comando-de-checagem-com-escopo>
```

## Ambiente de QA

Informações usadas exclusivamente pelo Orquestrador para preparar e restaurar o ambiente executável, acompanhar prontidão dos adaptadores e preencher o Charter do `qa` (`ia/validacao-qa.md`). Nunca registre segredos reais nem credenciais de produção.

```text
# Substitua pelos fatos conferidos do projeto destino na adoção:
# - Superfície(s): Web | Mobile | API pública | CLI
# - Ponto de entrada local: <URL, porta, comando do binário ou ambiente/emulador local>
# - Contrato público (se API/CLI): <URL de contrato/OpenAPI ou comando --help>
# - Meios de interação e nível efetivo de isolamento por provedor:
#     - <provedor-1>: <meio operacional seguro verificado — ex.: navegador/plugin nativo, controle nativo de interface, MCP configurado ou ferramenta de superfície/dispositivo/HTTP/CLI> · isolamento: <técnico + contextual + contratual | contextual + contratual>
#     - <provedor-2>: <meio operacional seguro verificado> · isolamento: <técnico + contextual + contratual | contextual + contratual>
# - Preparação e restauração de estado: <como preparar estado limpo, descartável ou restaurável antes do QA e restaurar ao estado inicial ao final>
# - Perfis ou dados locais de teste: <contas ou perfis descartáveis não sensíveis, se aplicável>
# - Interferências conhecidas de build: <ex.: sobreposições visuais de desenvolvimento no build local, se houver>
# - Limitações conhecidas de ambiente: <ex.: hardware/sensor físico ausente ou integração externa sem sandbox>
```

## Caminhos protegidos

Qualquer criação, alteração ou remoção nestes caminhos exige autorização explícita em `Protegidos autorizados` na delegação e destaque obrigatório na entrega final (`ia/protecao.md`):

```text
AGENTS.md
CLAUDE.md
GEMINI.md
.gitattributes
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

Registre aqui apenas armadilhas concretas que já causaram erro real e que o código ou as ferramentas não avisam sozinhas. Remova assim que deixarem de existir.

Nenhuma registrada até o momento.
