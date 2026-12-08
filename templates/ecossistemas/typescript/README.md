# Ecossistema · TypeScript

Camada base para qualquer projeto ou pacote escrito em TypeScript. Concentra tipagem estrita, configurações em TypeScript por padrão, qualidade estática determinística, convenções de estilo e validação com Zod.

## Arquivos desta camada

- `codigo.md`: regras de escrita, tipagem, extensões de configuração, aliases, ordenação, comentários, idioma e Zod (`TS-01` a `TS-08`).
- `ferramentas.md`: regras de ESLint, Perfectionist, Prettier, Knip e isolamento de Docker (`FER-01` a `FER-05`).

## Checagens determinísticas recomendadas

Configure na adoção para que o máximo possível vire erro automático, liberando contexto dos agentes (e podando do texto o que ficar 100% garantido por ferramenta):

- **Tipos:** compilação em modo estrito sem emissão, com checagem de acesso indexado ativada.
- **Lint e ordem alfabética:** ESLint tipado com projeto automático, Perfectionist alfabético, bloqueio de imports relativos e configurações oficiais recomendadas das tecnologias adotadas.
- **Formatação:** Prettier configurado em TypeScript.
- **Código morto e dependências órfãs:** Knip configurado em TypeScript.
- **Testes unitários:** Vitest configurado em TypeScript.

## Pontos para reavaliar na sondagem de adoção

- Confirmar a versão do Node.js em uso (versões modernas carregam configurações em TypeScript de forma nativa e fluida).
- Confirmar na documentação atual de cada ferramenta adotada se o suporte a configuração em TypeScript está ativo ou se há exceção real a registrar.
- Validar se o projeto deseja incluir regra estática no linter recusando arquivos JavaScript de configuração onde TypeScript é suportado.
