# Manutenção sem crescimento por hábito

A sessão principal mantém a pipeline. Executores, revisão e QA apenas sinalizam fatos. Não transforme toda tarefa em revisão de instruções.

Consulte só a seção correspondente de `ia/exemplos.md` quando for escrever. Use Markdown simples, títulos pesquisáveis, listas curtas e uma decisão por parágrafo. Escreva cada parágrafo, item e citação de prosa em uma linha física, inclusive nos exemplos. Use a quebra visual do editor. Preserve hierarquia, parágrafos separados e quebras de código, comandos, árvores e configurações. Evite tabelas. Os exemplos servem só para redação. Descarte campos vazios e substitua previsões por evidência.

## Atualizações factuais autorizadas

- **Mapa** — crie, mova, corrija ou retire uma linha quando surgir, mudar ou desaparecer uma capacidade de produto, bloco reutilizável ou integração relevante. Use nome, propósito em uma frase e pasta raiz. Não inclua arquivos, tipos ou fluxos internos. Confirme a implementação antes de reutilizar. Em monorepo, registre no dono e indique o consumidor apenas quando necessário para localizar o fluxo.
- **Fatos** — corrija apontadores, caminhos ou condições comprovadamente alterados. Mudou um comando? O executor atualiza o README da raiz na mesma entrega. Nova permissão, redução de cobertura ou mudança de política exige decisão própria.
- **Pendências** — mantenha só bloqueios reais que sobrevivem à conversa. Registre impacto, prova e condição de retomada. Remova quando resolvidos e retire o arquivo vazio criado pela pipeline se autorizado.

Confira o diff e destaque os protegidos. Não registre histórico de tarefas, preferências da sessão, métricas de vaidade, segredos ou atas.

## O que registrar

- **Escopos** — em fatos, uma seção por raiz com regras além da base, mapa, consumidores e ordem. No AGENTS local, delimite responsabilidade e contratos e aponte para essa seção.
- **Checagens** — registre runtime, gerenciador, diretório, pré-condições, sinais de sucesso e referências ao README para execução local e completa. Cubra formatação sem escrita, lint e análise estática, tipos ou compilação, testes e build. Justifique etapas inaplicáveis. Marque como pendente o que ainda não puder rodar.
- **QA** — por superfície, defina contrato público, preparação, versão, prontidão, acesso, dependências, identidades fictícias, interferências, efeitos proibidos e restauração verificável.
- **Proteção** — acrescente padrões reais de manifestos, lockfiles, checagens, compilação, framework, CI, infraestrutura, autenticação, segurança, schemas, migrações e contratos críticos.
- **Restrições** — conserve apenas condições demonstradas com consequência operacional ainda útil.
- **Provedores** — separe seleção, invocação e prova. Se mudar versão, conta, permissão, perfil, modelo ou superfície, marque a prova afetada como pendente até o próximo uso real autorizado. Atualize o registro existente sem acumular histórico.

## Mudança normativa

Só proponha regra por solicitação, nova fronteira técnica, mudança de versão com efeito comprovado ou falha recorrente que a norma atual não evita. Procure primeiro correção no produto, teste, configuração automática ou esclarecimento de regra existente. Só crie texto quando resolver decisão concreta que permaneceria ambígua. Obtenha aprovação antes de mudar leis, papéis, perfis, proteções, critérios de aceite ou convenções.

## Como atualizar uma rota

- **Seleção** — liste por provedor a origem e os cinco papéis. Aponte para o perfil de modelo e esforço. Se houver só uma categoria, indique a variante acordada.
- **Invocação** — indique diretório, shell, transporte, permissões e como conferir autenticação efetiva, precedência de credenciais, plano e ausência de excedente antes de cada uso.
- **Prova** — no uso real, indique origem, destino, versões e papel. Registre chamada autenticada, cobertura da assinatura, recusas e resultado por superfície. Distinga modelo e esforço configurados dos dados observados quando disponíveis. Agrupe só papéis com prova individual equivalente.

A escolha do humano permanece válida mesmo se uma prova falhar. Suspenda o uso até revalidação. Ao habilitar novo provedor ou alterar o formato de uma chamada, volte ao guia de provedores do catálogo.

## Forma de uma regra

Use título com identificador estável e decisão. Abra com uma frase normativa legível. Separe caminhos, exemplos e listas técnicas. Inclua só as seções necessárias.

Exemplo fictício de redação. Não adote como regra.

```md
## MOD-01 · Contrato público no módulo dono

O módulo dono exporta um único contrato para todos os consumidores.

**Quando se aplica**

- Dados trocados entre módulos.

**Como aplicar**

- Importe a entrada pública do dono.

**Exceções**

- Tipos privados derivados ficam no consumidor.

**Verificação** — teste de contrato e inspeção dos imports.

> **Motivo** — duas definições independentes podem divergir.
```

Ao editar, procure duplicação, referência órfã e exceção obsoleta. Mantenha uma fonte por decisão. Se um arquivo reunir assuntos consultados separadamente, divida por responsabilidade e atualize os apontadores. Não replique regras nos perfis nem aumente a entrada global com detalhes de uma stack. Na ampliação recorra ao roteiro de adoção do catálogo e preserve o restante.
