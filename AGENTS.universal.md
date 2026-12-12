# AGENTS.md — Protocolo de Engenharia Web

## 1. Descoberta Obrigatória (Antes de escrever código)
Antes de criar ou editar qualquer arquivo, inspecione o diretório raiz:
1. **Stack e versões:** Leia `package.json` (se existir) para identificar framework, roteador, estilização e gerenciador de pacotes (`npm`, `pnpm`, `bun` ou `yarn`). Sem `package.json`, opere em **HTML5, CSS3 e JavaScript puro (ES Modules)**.
2. **Design e dados:** Leia `DESIGN.md` e os arquivos de dados locais (`src/data/*`, `js/data.js` ou equivalentes) direto do disco. Nunca peça para o usuário colar arquivos no chat.
3. **Scripts reais:** Verifique os comandos exatos em `scripts` no `package.json` (`dev`, `build`, `lint`, `typecheck`).

---

## 2. Fronteiras de Decisão (Boundaries)

### Sempre (Executar sem perguntar)
- Ler `package.json` antes de importar qualquer hook, diretiva ou API de biblioteca.
- Manter diffs cirúrgicos: alterar apenas as linhas necessárias, sem reformatar código intocado.
- Aplicar HTML semântico, hierarquia única de headings (`h1` -> `h2` -> `h3`) e acessibilidade (`<label for>`, `:focus-visible`, `alt`, `rel="noopener noreferrer"`).
- Usar elementos nativos (`<button>`, `<details>/<summary>`, `<dialog>`) em vez de recriar comportamento com `<div>` e JavaScript.
- Aplicar os padrões de acabamento visual da Seção 3 em toda interface construída.

### Perguntar Antes (Requer aprovação explícita)
- Instalar ou remover dependências (`npm install`, `pnpm add`, tags CDN externas).
- Alterar arquivos de configuração raiz (`vite.config.*`, `app.config.*`, `tsconfig.json`, `tailwind.config.*`).
- Modificar mais de 5 arquivos em uma única tarefa ou refatorar rotas/APIs já existentes.

### Nunca (Proibido em qualquer hipótese)
- Inventar APIs, props ou assinaturas: na dúvida, escreva `// TODO: verificar [motivo]` em vez de chutar.
- Modificar, remover ou "melhorar" trechos marcados com `USER-SPECIFIED` ou `LOCKED`.
- Expor ou commitar `.env`, chaves de API, tokens ou credenciais.
- Usar `innerHTML` com dados de entrada do usuário (use `textContent` ou criação segura de nós DOM).
- Usar `any` ou `@ts-ignore` em TypeScript para silenciar erros.
- Usar emojis em textos da interface, comentários ou documentação.
- Executar `git commit` ou `git push` automaticamente (aguarde revisão visual do usuário).

---

## 3. Padrões de Acabamento Visual (UI Craft)
Aplique estas regras por padrão em CSS/Tailwind:
- **Cores e Gradientes em OKLCH:** Use `oklch(L C H)` para tokens de cor e sempre declare `in oklch` em gradientes (`linear-gradient(in oklch, ...)`) para evitar zonas cinzentas na transição.
- **Bordas Translúcidas:** Use bordas de `1px` com canal alfa (`oklch(1 0 0 / 0.08)` no dark ou `oklch(0 0 0 / 0.08)` no light) em vez de cinza sólido opaco.
- **Raio Concêntrico:** Em containers com elementos internos arredondados, calcule `raio_interno = raio_externo - padding` (ex.: `calc(var(--radius-lg) - var(--pad))`).
- **Profundidade no Dark Mode:** Construa elevação aumentando a luminosidade (`L`) da superfície + reflexo superior sutil (`inset 0 1px 0 oklch(1 0 0 / 0.07)`), evitando drop-shadows pesados.
- **Tipografia e Traço:** Aplique `-webkit-font-smoothing: antialiased` e `-moz-osx-font-smoothing: grayscale` no documento; use `text-wrap: balance` em títulos, `text-wrap: pretty` em parágrafos e `font-variant-numeric: tabular-nums` em números dinâmicos.
- **Máscaras e Blend:** Use `mask-image: linear-gradient(...)` para fade em áreas roláveis/marquees (nunca divs sobrepostas com cor sólida). Use `mix-blend-mode: multiply` em imagens/logos com fundo branco sobre superfícies claras.
- **Micro-interações e Mobile:** Use `min-height: 100dvh` (`min-h-dvh`) em vez de `100vh`; defina `scroll-margin-top` nas seções âncora; garanta área de toque mínima de `44x44px` e `touch-action: manipulation`; adicione `transform: scale(0.98)` no `:active` de botões e transição combinada de `opacity`, `scale` e `filter: blur(4px)` na troca de ícones. Respeite `prefers-reduced-motion`.

---

## 4. Regras Condicionais por Stack (Ative apenas a detectada)

| Stack Detectada | Regras Obrigatórias |
| :--- | :--- |
| **HTML / CSS / JS Puro** | Centralizar cores, fontes e escalas em variáveis CSS (`:root` / `tokens.css`). Proibido valores soltos nos componentes. Usar `<script type="module">` e ES2022+. |
| **Tailwind CSS** | Usar tokens configurados no tema/CSS. Evitar valores arbitrários quando houver escala padrão ou variável em `DESIGN.md`. |
| **SolidJS / SolidStart** | NUNCA desestruturar `props` (usar `props.nome` ou `splitProps`). Usar `class` em vez de `className`. Usar `<For>` e `<Show>` nativos. |
| **React / Next.js** | Isolar estado e eventos de navegador em Client Components (`"use client"` apenas onde necessário). Evitar `useEffect` para derivar estado ou buscar dados de servidor. |

---

## 5. Protocolo de Travamento (Escape Hatch)
Se uma correção de tipo, lint ou build falhar **2 vezes seguidas**:
1. Pare imediatamente de editar arquivos.
2. Relate a mensagem exata do erro, os arquivos envolvidos e a causa raiz identificada.
3. Aguarde instrução do usuário antes de tentar uma terceira abordagem.

---

## 6. Definition of Done (Validar antes de encerrar)
1. **Verificação estreita e build:** Rode os scripts disponíveis (`npx tsc --noEmit`, `npm run lint`, `npm run build`). Todos devem sair com código `0`.
2. **Projetos sem build:** Confirme que todos os caminhos relativos (`./css/`, `./js/`, `./assets/`) existem no disco.
3. **Limpeza:** Remova `console.log`, imports não utilizados e código morto.
4. **Formulários:** Garanta validação no cliente e servidor, estados de feedback (`idle`, `loading`, `success`, `error`) e campo *honeypot* oculto contra bots.