# Toolbox para Sites

Conjunto reutilizável de instruções para agentes de programação que trabalham com sites, aplicações web, dashboards e sistemas full-stack. O repositório não fornece componentes, templates, runtime nem pacote instalável. Seu propósito é padronizar decisões técnicas, critérios de qualidade e encaminhamento de skills antes da implementação.

## Por que usar

Projetos web frequentemente repetem os mesmos riscos: APIs inventadas, dependências não autorizadas, alterações fora do escopo, inconsistências visuais, falhas de acessibilidade, validação insuficiente e ausência de verificação. Esta caixa de ferramentas reduz esses riscos ao tornar explícitos os requisitos mínimos e os limites de ação do agente.

Com estas instruções, o agente deve:

- inspecionar `package.json`, `DESIGN.md`, configurações, dados locais e scripts reais antes de escrever código;
- identificar framework, versões, renderização, estilização, gerenciador de pacotes, testes e ferramentas disponíveis;
- preservar regras locais, trechos marcados como `USER-SPECIFIED` ou `LOCKED`, segredos e arquivos fora do escopo;
- manter diffs pequenos e proporcionais à tarefa, sem reformatações ou melhorias não solicitadas;
- aplicar padrões de HTML semântico, acessibilidade, tipografia, foco, movimento reduzido, estados de interface e formulários;
- seguir regras de arquitetura, dados, segurança, validação, cache, logs e tratamento de erros quando aplicáveis;
- produzir documentação e copy em português brasileiro e sem emojis;
- não inventar APIs, props, comandos, pacotes, rotas, schemas ou scripts;
- não instalar ou remover dependências, alterar configurações ou executar ações irreversíveis sem autorização;
- não executar `git commit` ou `git push` automaticamente;
- executar checks reais, reportar falhas e não declarar conclusão sem evidência.

Em projetos sem `package.json`, as instruções preveem HTML5, CSS3 e JavaScript puro com ES Modules. Em projetos com framework, regras específicas como React, Vue, Nuxt, Next.js, Angular, SolidJS, Tailwind e TypeScript são aplicadas apenas quando detectadas; skills correspondentes a outros frameworks ou backends podem ser selecionadas pelo `skill-router` quando instaladas. A caixa não substitui a documentação oficial nem as convenções próprias do projeto.

## Componentes

### `AGENTS.universal.md`

Protocolo reutilizável de engenharia web. No projeto consumidor, pode ser instalado como `AGENTS.md`. Cobre descoberta obrigatória, fronteiras de decisão, regras que devem ser seguidas sem perguntar, ações que exigem aprovação, ações proibidas, acabamento visual, regras por stack, protocolo de bloqueio, verificação e formulários.

As categorias de decisão são:

- **Sempre:** inspeção prévia, diffs cirúrgicos, semântica, acessibilidade, padrões visuais e proteção de conteúdo protegido.
- **Perguntar antes:** instalar ou remover dependências, alterar configurações de raiz, ampliar modificações ou refatorar rotas/APIs quando os limites do projeto exigirem aprovação.
- **Nunca:** inventar APIs, remover restrições protegidas, expor segredos, usar `innerHTML` com entrada de usuário, usar `any` ou `@ts-ignore` para silenciar erros, usar emojis em documentação/interface/comentários, ou commitar/pushar automaticamente.

### `toolbox.md`

Especificação técnica e biblioteca de implementação para agentes. Define padrões obrigatórios de arquitetura, design system, CSS, acessibilidade, dados e segurança. Inclui:

- protocolo de execução e restrições;
- tokens OKLCH para temas claro e escuro;
- tipografia, espaçamento, profundidade, máscaras, micro-interações e responsividade;
- condicionais para HTML/CSS/JS puro, Tailwind, SolidJS/SolidStart, React/Next.js e TypeScript;
- separação de camadas, consultas, paginação, contratos HTTP, idempotência, resiliência, assincronicidade, cache, configuração e logs;
- validação, sanitização, honeypot, estados de submissão, mensagens acessíveis e proteção contra XSS/injeção;
- critérios de conclusão com verificação de tipos, lint, build, caminhos e limpeza.

`AGENTS.universal.md` e `toolbox.md` são complementares. Quando ambos se aplicam, use os dois. Regras mais específicas do projeto consumidor prevalecem sobre padrões reutilizáveis, sem remover restrições explicitamente protegidas. Se `DESIGN.md` existir, seus tokens de design substituem os tokens padrão de `toolbox.md`, conforme a regra de precedência da própria especificação.

### `skill-router/SKILL.md`

Skill `skill-router`, destinada à **criação de um novo sistema web**. Ela escolhe o menor conjunto de skills capaz de cobrir a tarefa, em ordem de dependência e ciclo de vida, e produz um **Plano de Voo** antes de edições.

Casos de uso incluem site estático, site de marketing, SPA, full-stack SaaS, e-commerce, dashboard, aplicação API-backed, CMS, tempo real, PWA e aplicações web com IA. Também é usada quando há necessidade de rotear entre skills, frameworks, etapas ou instruções conflitantes.

A skill não se aplica a edições triviais, correções de bugs, refatorações, revisões isoladas, projetos não-web ou simplesmente reestruturar um sistema existente. Nesses casos, carregue no máximo uma skill obviamente relevante e siga as instruções locais.

A skill inspeciona contexto, detecta a stack e verifica quais skills estão instaladas. Skills referenciadas mas não incluídas neste repositório não são consideradas disponíveis automaticamente. Recomendação ou instalação de skills ausentes depende de autorização, permissões do ambiente e verificação da origem, do nome, da compatibilidade e da adequação. Instalação não é silenciosa.

### `.gitignore`

Lista arquivos e diretórios excluídos do versionamento. No estado atual, `site/` é ignorado. O conteúdo reutilizável e versionado fica na raiz e em `skill-router/`.

## Pré-requisitos

Para usar apenas o conteúdo deste repositório, não há dependências, build nem execução local. São necessários:

- um projeto web ou a definição de um novo projeto web;
- um agente capaz de ler arquivos e aplicar instruções;
- verificação no projeto consumidor usando apenas ferramentas e scripts realmente existentes;
- harness com suporte a skills, caso `skill-router` deva ser carregado automaticamente.

Quando houver `package.json`, identifique o gerenciador de pacotes pelo lockfile e pelas configurações do projeto e execute somente scripts listados em `scripts`. Não presuma a existência de `lint`, `typecheck`, `test`, `build`, `dev`, `npx tsc`, `npm run lint`, `npm run build` ou comandos equivalentes.

## Como instalar no projeto consumidor

### 1. Incorporar as instruções

Em um projeto novo, copie `AGENTS.universal.md` para a raiz como `AGENTS.md`. Em um projeto existente, incorpore as regras ao `AGENTS.md` atual sem remover instruções locais mais específicas. Copie `toolbox.md` para a raiz do projeto ou referencie seu conteúdo no protocolo do agente.

Se já existir `AGENTS.md`, não sobrescreva silenciosamente o arquivo. Revise conflitos e preserve `USER-SPECIFIED`, `LOCKED`, restrições de segurança e decisões próprias do projeto. Regras de arquitetura ou processo adicionais podem ser acrescentadas, desde que não contradigam restrições obrigatórias do projeto.

Se `DESIGN.md`, `package.json`, diretórios `src/data`, `js/data.js`, configurações de framework ou componentes existentes estiverem disponíveis, use-os como fonte de verdade. Não peça ao usuário para colar no chat arquivos que podem ser lidos do disco.

### 2. Disponibilizar `skill-router`

Copie o diretório `skill-router/` para a raiz de skills suportada pelo agente, preservando esta estrutura:

```text
skill-router/
  SKILL.md
```

Exemplos de locais em harnesses compatíveis:

```text
.opencode/skills/skill-router/SKILL.md
~/.config/opencode/skills/skill-router/SKILL.md
.agents/skills/skill-router/SKILL.md
.claude/skills/skill-router/SKILL.md
```

Instalação em `.opencode/skills` afeta o projeto; instalação no diretório de configuração global afeta outros projetos. Outros harnesses podem exigir reiniciar, recarregar ou reescanear as skills. Se o harness não suportar skills, `SKILL.md` ainda pode ser lido como instrução, mas invocação automática não está disponível.

O nome da skill é `skill-router`. Se já houver uma skill com esse nome, verifique precedência: projeto tem prioridade sobre global em ambientes que implementam essa regra; não mantenha versões concorrentes sem confirmar qual será carregada.

## Como usar

### Invocar `skill-router`

Para criação de um novo sistema web, peça ao agente algo como:

```text
Use skill-router para criar <tipo de sistema web>.
Objetivo: <resultado verificável>.
Contexto: <público, stack conhecida, restrições, arquivos relevantes e limites>.
Leia AGENTS.md e toolbox.md, quando existirem.
Produza o Plano de Voo antes de editar.
Não instale dependências, não faça commit e não faça push.
```

Antes de rotear, confirme que as regras do projeto permitem a leitura necessária. Aprove o plano e as decisões que exigem autorização antes de permitir edições, instalações, comandos destrutivos ou ações externas. Se o plano mudar, o router deve reemitir o bloco antes de continuar.

### Plano de Voo

Para tarefas roteadas, `skill-router` deve retornar, de forma curta, antes de `edit`, `write` ou ferramentas destrutivas:

```md
## Plano de Voo
- Tarefa: <one line>
- Main skills (≤6, ordem): `a` (motivo) -> `b` (motivo)
- Lanes (paralelo): Lane <nome> -> `c`, `d` | Lane <nome> -> `e`
- Modo: Sequencial | Paralelo | Híbrido
- Por quê: <state flows between stages | lanes are independent>
- Descartadas: `y` (perdeu para `x` porque ...), `z` (fora de escopo)
- Verificação: <command / check that proves each stage>
```

Use `nenhuma` quando não houver lanes. Todo nome de skill deve existir, estar instalado ou ter plano de instalação verificado. Todo comando citado deve existir na configuração real. `Main skills` é limitado a seis; modo sequencial é o padrão; paralelo exige lanes independentes, áreas de escrita disjuntas e verificação individual.

### Tarefas que não exigem `skill-router`

Para edição trivial, correção, refatoração, revisão ou tarefa não-web, não acione `skill-router`. Aplique `AGENTS.md`, `toolbox.md`, regras locais e no máximo uma skill obviamente relevante. Para sistemas web novos, carregue diretamente uma única skill quando ela obviamente bastar, sem rotear desnecessariamente.

## Verificação

Neste repositório não há `package.json`, build, testes automatizados nem scripts a executar. A verificação de uma alteração deve confirmar, no mínimo:

1. `README.md` existe na raiz e contém instruções consistentes com os arquivos versionados.
2. Caminhos citados, como `AGENTS.universal.md`, `toolbox.md`, `skill-router/SKILL.md` e `DESIGN.md`, correspondem à estrutura real; `AGENTS.md` é o nome no projeto consumidor e `DESIGN.md` é condicional.
3. Nenhum comando, skill, pacote, API ou configuração foi inventado.
4. Nenhum emoji foi introduzido.
5. Nenhum segredo, dado sensível ou conteúdo de `site/` foi incluído.
6. `git status` mostra somente as alterações pretendidas; nenhum commit ou push é executado.

No projeto consumidor, execute checks disponíveis como typecheck, lint, testes, build, verificação de acessibilidade, checks de links e verificação de caminhos relativos conforme `package.json`, `AGENTS.md`, `DESIGN.md`, CI e ferramentas instaladas. Confirme explicitamente checks executados, checks não executados, falhas e riscos remanescentes.

Se um check de tipo, lint ou build falhar duas vezes consecutivas, interrompa edições, registre o erro exato, os arquivos envolvidos e a causa identificada, e aguarde instrução antes de uma nova abordagem.

## Escopo e limites

Este repositório não garante segurança, acessibilidade, SEO, performance ou compatibilidade de um projeto consumidor apenas por estar presente. Suas instruções precisam ser carregadas pelo agente, respeitadas no plano e verificadas nos artefatos reais. Skills referenciadas, regras locais, testes, revisão humana e documentação oficial das ferramentas continuam necessários. Alterações específicas do projeto consumidor não são feitas por este repositório.
