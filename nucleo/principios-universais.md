# Princípios Universais de Engenharia

Regras fundamentais válidas para qualquer linguagem, framework ou arquitetura. Convenções específicas de linguagem (como extensões de configuração, nomenclatura de arquivos ou política estrita de comentários) moram nas camadas de ecossistema e stack.

---

### U-01 · Fonte única de verdade

Cada regra de negócio, contrato de dados, constante de domínio ou configuração compartilhada possui uma única definição canônica no projeto.

- **Como aplicar:**
  - Antes de criar um novo contrato, validador, constante ou bloco reutilizável, consulte o Mapa de Capacidades e confirme no código real se algo equivalente já existe.
  - Derive variações a partir da definição canônica em vez de copiar estruturas manualmente entre camadas.
- **Verificação:** revisão independente.

> **Por quê:** definições duplicadas divergem silenciosamente na primeira manutenção e produzem bugs difíceis de rastrear entre camadas.

---

### U-02 · Validação obrigatória nas fronteiras externas

Todo dado vindo de fora do processo é validado na entrada antes de alcançar a lógica de negócio, e toda autorização é verificada no próprio ponto de entrada.

- **Quando se aplica:**
  - Entradas de rede: requisições HTTP, webhooks, filas, eventos assíncronos e respostas de APIs de terceiros.
  - Entradas de cliente e ambiente: formulários, parâmetros de rota, links profundos, arquivos enviados e dados lidos de armazenamento local.
- **Como aplicar:**
  - Valide estrutura, tipos e limites na fronteira e trabalhe internamente apenas com dados já validados.
  - Nunca confie apenas na proteção visual da interface ou em camadas de roteamento para garantir autorização.
- **Verificação:** testes de entrada inválida e de acesso não autorizado + revisão independente.

> **Por quê:** confiar na camada chamadora abre falhas de segurança e propaga erros obscuros para o centro da aplicação.

---

### U-03 · Variáveis de ambiente centralizadas e validadas no boot

Toda variável de ambiente é lida, validada e tipada em um único módulo de configuração carregado na inicialização da aplicação. Leituras diretas de ambiente espalhadas pelo código são proibidas.

- **Exceções:**
  - Scripts isolados de infraestrutura ou arquivos de configuração de ferramenta executados fora do runtime da aplicação.
- **Verificação:** busca estática ou regra de lint + testes de inicialização.

> **Por quê:** falhar imediatamente ao subir a aplicação com mensagem clara evita que variáveis ausentes ou inválidas quebrem apenas em produção no meio de uma requisição.

---

### U-04 · Separação clara de responsabilidades

Cada módulo, camada ou unidade tem uma responsabilidade principal bem definida. Lógica de negócio e regras de domínio ficam desacopladas de transporte, apresentação e detalhes de infraestrutura.

- **Como aplicar:**
  - Mantenha camadas de borda (rotas, controladores e telas) finas: elas recebem a entrada, delegam ao núcleo da regra e formatam a saída.
  - Extraia responsabilidades sem criar abstrações genéricas especulativas para um único uso.
- **Verificação:** revisão independente + testes unitários sem acoplamento desnecessário.

> **Por quê:** lógica misturada na interface ou no transporte impede reuso, encarece testes e dificulta localizar onde cada regra realmente vive.

---

### U-05 · Código autoexplicativo e livre de ruído

O código explica a própria intenção por nomes claros, funções coesas e fluxo direto — sem código morto, código comentado ou comentários que apenas repetem o que o código já expressa.

- **Quando se aplica:** todo código autoral do projeto.
- **Exceções:**
  - Comentários exigidos pelas convenções oficiais da linguagem ou por ferramentas obrigatórias, salvo quando a camada de ecossistema adotada definir regra mais estrita (que substitui esta na adoção).
- **Verificação:** linter, analisador de código morto e revisão independente.

> **Por quê:** comentários redundantes apodrecem mais rápido que o código e induzem leitores humanos e agentes ao erro.

---

### U-06 · Organização idiomática respeitando cada framework

A estrutura de pastas, os sufixos de arquivos e as convenções de nomenclatura seguem o padrão idiomático oficial do framework e da linguagem daquele escopo — nunca force convenções de uma stack sobre outra.

- **Como aplicar:**
  - Em projetos híbridos ou monorepos, cada aplicativo ou pacote segue exclusivamente as convenções da sua própria stack, definidas nas regras daquele escopo.
- **Verificação:** revisão independente.

> **Por quê:** lutar contra o idioma do framework aumenta atrito com ferramentas oficiais, confunde quem conhece a tecnologia e gera código artificial.

---

### U-07 · Erros explícitos e seguros

Falhas nunca são engolidas em silêncio. Erros de domínio são tratados de forma explícita e convertidos na fronteira em respostas compreensíveis sem vazar dados sensíveis ou detalhes internos de infraestrutura.

- **Como aplicar:**
  - Nunca deixe blocos de captura de erro vazios nem converta uma falha inesperada em sucesso falso.
  - Registre detalhes técnicos apenas em logs estruturados internos, nunca na resposta exposta ao cliente externo.
- **Verificação:** testes de cenários de falha + linter + revisão independente.

> **Por quê:** erros silenciados mascaram corrupção de estado; erros crus expostos na fronteira abrem vetores de ataque.

---

### U-08 · Testes confiáveis e livres de maquiagem

Todo comportamento novo ou defeito corrigido ganha teste automatizado proporcional ao risco, que realmente falharia se o comportamento voltasse a quebrar.

- **Como aplicar:**
  - Prefira testar comportamento observável e contratos reais em vez de detalhes privados de implementação.
  - Nunca pule, enfraqueça ou apague um teste existente para contornar uma falha.
- **Exceções:**
  - Quando a infraestrutura de testes para aquele tipo de artefato ainda não existir no projeto, declare explicitamente nas escolhas sem montar uma nova suíte fora do escopo.
- **Verificação:** execução real da suíte + conferência no diff.

> **Por quê:** testes frágeis ou maquiados criam falsa sensação de segurança e degradam o único oráculo objetivo da pipeline.

---

### U-09 · README exclusivo para operar o projeto

O `README.md` na raiz do projeto documenta apenas o que uma pessoa ou agente precisa para instalar, configurar o ambiente local, executar, testar e checar a aplicação — sendo a única fonte desses comandos.

- **Como aplicar:**
  - Nunca repita explicações de código, fluxos internos ou instruções de governança de agentes no `README.md` raiz.
- **Verificação:** conferência na adoção e em mudanças de scripts ou comandos.

> **Por quê:** separar operação do projeto de governança de agentes evita duplicação e mantém os comandos sempre atualizados em um único lugar.
