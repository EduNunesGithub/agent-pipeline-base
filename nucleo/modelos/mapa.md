# Mapa de Capacidades

Índice macro do que já existe na aplicação para descoberta rápida antes de implementar. Em monorepos, crie um mapa dedicado por app ou pacote em `ia/mapas/<escopo>.md`, adaptando as seções ao escopo.

**Regras do mapa:** 1 linha por capacidade macro (``**Nome** — propósito em 1 frase. (`pasta/`)``); **zero** código, assinaturas, tipos, fluxos internos ou arquivos individuais; use apenas para localizar a pasta e inspecione o código real antes de criar/reusar; atualize apenas quando uma capacidade macro nasce, muda de pasta raiz ou é removida.

## Modelo de referência

<!-- IMPORTANTE: remova integralmente esta seção ("## Modelo de referência" e o bloco de exemplo abaixo) ao materializar o mapa no projeto destino, para nunca confundir implementadores com capacidades fictícias. -->

```markdown
## Funcionalidades

- **Autenticação e sessão** — cadastro, login, renovação de token e encerramento de sessão. (`apps/api/src/modules/auth/`)
- **Fluxo de acesso** — telas de entrada, cadastro e recuperação de senha. (`apps/mobile/src/features/auth/`)

## Blocos reutilizáveis

- **Contratos de domínio** — schemas compartilhados entre cliente e servidor. (`packages/contracts/`)
- **Primitivos de interface** — componentes visuais base e tema do aplicativo. (`src/shared/ui/`)

## Integrações

- **Serviço de pagamentos** — criação de cobranças e recebimento de webhooks. (`apps/api/src/modules/billing/`)
```

## Funcionalidades

<!-- Liste aqui as capacidades existentes no projeto destino -->

## Blocos reutilizáveis

<!-- Liste aqui os blocos e módulos compartilhados existentes -->

## Integrações

<!-- Liste aqui as integrações externas existentes -->
