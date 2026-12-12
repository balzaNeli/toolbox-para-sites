# toolbox.md — Especificação Técnica e Biblioteca de Implementação (Contexto para Agente)

Este documento define os padrões obrigatórios de arquitetura, design system, acabamento CSS, acessibilidade, dados e segurança para a geração de código deste projeto. Aplique estas regras diretamente na implementação sem solicitar confirmações desnecessárias.

---

## 1. Protocolo de Execução e Restrições do Agente

1. **Inspeção Prévia:** Antes de criar ou editar arquivos, leia `package.json` (se existir) para identificar framework, versões exatas e scripts disponíveis (`dev`, `build`, `lint`, `typecheck`). Sem `package.json`, opere em **HTML5, CSS3 e JavaScript puro (ES Modules)**.
2. **Hierarquia de Contexto:** Se existir um `DESIGN.md` ou arquivo de dados (`src/data/*`, `js/data.js`) no disco, leia-os antes de gerar interface. Tokens definidos em `DESIGN.md` sobrescrevem os tokens padrão da Seção 2.
3. **Trava de Dependências:** NUNCA execute `npm install`, `pnpm add` ou insira tags `<script>`/`<link>` de CDNs externos sem autorização explícita. Use SVG inline para ícones e APIs nativas do navegador.
4. **Zero Alucinação:** Confira versões e assinaturas em `package.json` antes de importar hooks, diretivas ou funções. Na dúvida sobre qualquer API, escreva `// TODO: verificar [motivo]` em vez de inventar.
5. **Diffs Cirúrgicos:** Altere apenas o necessário para a tarefa atual. Não reformate código intocado nem modifique blocos marcados com `USER-SPECIFIED` ou `LOCKED`.
6. **Idioma e Copy:** Escreva todos os textos visíveis em Português (PT-BR), com linguagem direta, natural e **zero emojis** (proibido em UI, comentários e documentação). Utilize dados reais dos arquivos locais; nunca use *Lorem Ipsum*.
7. **Controle de Versão:** NUNCA execute `git commit` ou `git push` automaticamente.
8. **Protocolo de Escape:** Se uma correção de tipo, lint ou build falhar **2 vezes seguidas**, interrompa as edições imediatamente, informe o erro exato e aguarde instrução.

---

## 2. Tokens de Design Padrão (Espaço de Cor OKLCH)

Use estes tokens em `:root` caso o projeto ainda não possua um `DESIGN.md` próprio. **É proibido usar cores hexadecimais ou RGB soltas fora da definição de tokens.**

```css
:root {
  color-scheme: dark;

  /* Superfícies — Profundidade construída por degraus de luminosidade (L) */
  --bg-primary: oklch(0.14 0.004 260);
  --bg-surface: oklch(0.18 0.005 260);
  --bg-surface-hover: oklch(0.22 0.006 260);

  /* Bordas Translúcidas e Reflexo Superior */
  --border-subtle: oklch(1 0 0 / 0.08);
  --border-hover: oklch(1 0 0 / 0.16);
  --highlight-top: inset 0 1px 0 oklch(1 0 0 / 0.07);

  /* Tipografia */
  --text-primary: oklch(0.96 0.003 260);
  --text-secondary: oklch(0.70 0.008 260);
  --text-muted: oklch(0.54 0.008 260);

  /* Destaque e Estados */
  --accent: oklch(0.75 0.17 152);
  --accent-soft: oklch(0.75 0.17 152 / 0.14);
  --error: oklch(0.65 0.21 25);

  /* Geometria Concêntrica (--radius-lg deve ser sempre maior que --pad-card) */
  --radius-lg: 24px;
  --pad-card: 16px;
  --radius-inner: max(4px, calc(var(--radius-lg) - var(--pad-card)));
  --radius-sm: 8px;

  /* Fontes e Ritmo */
  --font-sans: 'Inter', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  --container-max: 68rem;
  --section-space: clamp(5rem, 10vw, 8rem);
}

/* Variante Modo Claro Editorial (aplicar quando o projeto exigir tema claro) */
:root[data-theme="light"] {
  color-scheme: light;
  --bg-primary: oklch(0.985 0.002 260);
  --bg-surface: oklch(1 0 0);
  --bg-surface-hover: oklch(0.96 0.003 260);
  --border-subtle: oklch(0 0 0 / 0.08);
  --border-hover: oklch(0 0 0 / 0.16);
  --highlight-top: inset 0 1px 0 oklch(1 0 0 / 0.8);
  --text-primary: oklch(0.16 0.005 260);
  --text-secondary: oklch(0.42 0.008 260);
  --text-muted: oklch(0.56 0.008 260);
}
```

---

## 3. Padrões Obrigatórios de Acabamento Visual (CSS Craft)

Incorpore estas implementações ao estilizar componentes (em CSS puro ou classes utilitárias equivalentes):

1. **Traço Tipográfico, Quebra Óptica e Estabilidade de Layout:**
   ```css
   html {
     scrollbar-gutter: stable;
     scroll-behavior: smooth;
   }

   body {
     font-family: var(--font-sans);
     background-color: var(--bg-primary);
     color: var(--text-primary);
     -webkit-font-smoothing: antialiased;
     -moz-osx-font-smoothing: grayscale;
     text-rendering: optimizeLegibility;
   }

   h1, h2, h3 {
     text-wrap: balance;
     letter-spacing: -0.025em;
   }

   p {
     text-wrap: pretty;
     line-height: 1.65;
   }

   .tabular-nums {
     font-variant-numeric: tabular-nums;
   }
   ```

2. **Viewport Mobile Real (`dvh`) e Âncoras Protegidas:**
   - Use `min-height: 85dvh` ou `100dvh` (`min-h-dvh`) em vez de `vh` para evitar cortes pela barra de endereço mobile.
   - Aplique `scroll-margin-top: 5.5rem` em toda `<section id="...">` para que headers fixos não cubram títulos ao navegar por âncoras.

3. **Profundidade no Dark Mode, Borda Translúcida e Raio Concêntrico:**
   - Evite drop-shadows pesados no dark mode. Crie hierarquia elevando a luminosidade (`--bg-surface`) combinada com borda alfa (`1px solid var(--border-subtle)`) e reflexo interno superior (`box-shadow: var(--highlight-top)`).
   - Todo elemento interno arredondado (imagem, thumbnail, container) dentro de um card com padding deve usar `border-radius: var(--radius-inner)` (calculado via `max(4px, calc(var(--radius-lg) - var(--pad-card)))`).
   - Use `isolation: isolate` em cards e seções com camadas sobrepostas.

4. **Gradientes Interpolados em OKLCH:**
   - Sempre especifique o espaço de interpolação `in oklch` para evitar faixas cinzentas lavadas no meio da transição:
   ```css
   background: linear-gradient(135deg in oklch, oklch(0.75 0.17 152), oklch(0.68 0.16 210));
   ```

5. **Máscara com Fade em Áreas Roláveis ou Marquees:**
   - Use `mask-image` em vez de divs sobrepostas com gradiente sólido:
   ```css
   .fade-mask-x {
     mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
     -webkit-mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
   }
   ```

6. **Transição com Blur na Troca de Ícones (ex.: Copiar -> Check, Menu -> Fechar):**
   ```css
   .icon-swap {
     display: inline-grid;
     place-items: center;
   }
   .icon-swap > svg {
     grid-area: 1 / 1;
     transition:
       opacity 0.22s cubic-bezier(0.16, 1, 0.3, 1),
       transform 0.22s cubic-bezier(0.16, 1, 0.3, 1),
       filter 0.22s cubic-bezier(0.16, 1, 0.3, 1);
   }
   .icon-swap[data-active="false"] .icon-alt,
   .icon-swap[data-active="true"] .icon-default {
     opacity: 0;
     transform: scale(0.75);
     filter: blur(4px);
     pointer-events: none;
   }
   ```

7. **Multiply em Imagens/Logos com Fundo Branco:**
   - Ao renderizar logos ou ilustrações com fundo branco sobre superfícies claras, aplique `mix-blend-mode: multiply` para eliminar o retângulo branco sem recortar a imagem.

8. **Interação Tátil, Alvos Mobile e Movimento Reduzido:**
   - Botões e controles interativos devem ter `min-height: 44px`, `touch-action: manipulation` e feedback físico no clique (`:active { transform: scale(0.98); }`).
   - Toda animação deve usar apenas propriedades compostas (`transform`, `opacity`, `filter`) e incluir fallback `@media (prefers-reduced-motion: reduce)` anulando durações e deslocamentos.

---

## 4. Regras Condicionais por Stack

| Stack Detectada | Diretrizes Obrigatórias |
| :--- | :--- |
| **HTML / CSS / JS Puro** | HTML5 semântico; tokens centralizados em `:root` (`tokens.css`); `<script type="module">` com ES2022+; estados visuais controlados via `dataset` (`data-*`). Proibido valores de cor/espaçamento soltos nos componentes. |
| **Tailwind CSS** | Mapear os tokens OKLCH no tema/CSS global. Evitar valores arbitrários (`w-[347px]`, `[#123456]`) quando houver escala padrão ou variável semântica. |
| **SolidJS / SolidStart** | NUNCA desestruture `props` (use `props.nome` ou `splitProps`). Use `class` em vez de `className`. Use `<For>` e `<Show>` nativos. |
| **React / Next.js** | Isolar estado e eventos de navegador em Client Components (`"use client"` apenas onde necessário). Evitar `useEffect` para derivar estado ou buscar dados de servidor. |
| **TypeScript** | Modo estrito. Proibido `any` ou `@ts-ignore` para silenciar erros. |

---

## 5. Arquitetura, APIs e Camada de Dados (Full-Stack)

Aplique estas regras sempre que houver rotas de servidor, persistência ou consumo de APIs:

1. **Separação de Camadas:** Mantenha rotas/controllers finos (apenas parsing, validação e resposta HTTP). Isole regras de negócio em serviços (`services/`) e consultas de banco em repositórios (`repositories/`). Nunca execute SQL ou ORM direto dentro de componentes de UI ou handlers HTTP.
2. **Processos Stateless:** Nunca armazene sessão de usuário, uploads temporários ou estado compartilhado em memória local da instância. Persista estado em banco de dados, cache externo ou object storage.
3. **Consultas e Banco de Dados:**
   - Proibido executar queries dentro de loops (`N+1`). Use `JOIN`, carregamento em lote (`IN`) ou `DataLoader`.
   - Selecione apenas as colunas necessárias (`SELECT id, nome` em vez de `SELECT *`).
   - Defina índices explicitamente para colunas usadas em filtros (`WHERE`), ordenação (`ORDER BY`) e chaves estrangeiras.
   - Reutilize conexões via pool; nunca abra e feche conexões por requisição.
4. **Paginação e Limites Obrigatórios:** Toda rota de listagem deve ser paginada com limite máximo explícito (ex.: `limit <= 100`). Prefira paginação por cursor (`after`/`cursor`) em listas grandes ou dinâmicas em vez de `OFFSET` alto.
5. **Contratos HTTP, Idempotência e Resiliência:**
   - Use verbos e status semânticos (`201` na criação, `204` sem corpo, `400/422` validação, `401/403` auth, `404` inexistente, `429` rate limit).
   - Endpoints críticos de criação ou cobrança devem aceitar `Idempotency-Key` para evitar duplicidade em retentativas de rede.
   - Configure timeouts explícitos em toda chamada externa (`fetch`, banco, cache) e limite payload de entrada.
6. **Processamento Assíncrono e Cache:**
   - Tire tarefas lentas ou sujeitas a falha externa (envio de e-mail, geração de PDF, webhooks, processamento de imagem) do ciclo síncrono da requisição HTTP; delegue para fila/background job.
   - Aplique cache (`Cache-Control` HTTP ou cache em memória/Redis com TTL curto) apenas em leituras frequentes e pouco mutáveis, definindo estratégia clara de invalidação na escrita.
7. **Configuração e Logs:** Nunca hardcode segredos, URLs ou chaves; leia de variáveis de ambiente validadas na inicialização. Emita logs estruturados sem vazar senhas, tokens ou dados sensíveis (PII).

---

## 6. Acessibilidade, Estados de UI, Segurança e Formulários

- **Semântica e Headings:** Usar `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`. Manter exatamente um `<h1>` por página e sequência lógica (`h1` -> `h2` -> `h3`).
- **Elementos Nativos:** Preferir `<button>`, `<a>`, `<details>/<summary>` (para FAQs/accordions) e `<dialog>` (para modais) em vez de `<div>` com listeners JS.
- **Estados de Rede e Dados Assíncronos:** Todo componente que consome dados assíncronos deve implementar explicitamente 4 estados visuais: `loading` (skeleton com dimensões estáveis para evitar layout shift), `empty` (orientação clara de próximo passo), `error` (mensagem amigável com ação de tentar novamente) e `success`.
- **Foco e Mídia:** Garantir `:focus-visible` nítido com `var(--accent)`, `alt` descritivo em imagens informativas (`alt=""` em decorativas) e `rel="noopener noreferrer"` em links com `target="_blank"`.
- **Prevenção de XSS e Injeção:** NUNCA injetar entrada de usuário via `innerHTML` (use `textContent` ou `document.createElement`). No servidor, use exclusivamente queries parametrizadas/prepared statements.
- **Formulários Completos:**
  - Vincular todo `<input>`, `<select>` e `<textarea>` a um `<label for="...">` explícito.
  - Implementar estados visuais distintos para `idle`, `submitting` (botão desabilitado), `success` e `error` (anunciados via `aria-live="polite"`).
  - Validar e sanitizar dados no cliente e no servidor (schema validation), incluindo campo *honeypot* oculto (`hidden`, `tabindex="-1"`, `autocomplete="off"`) para descartar submissões automatizadas.

---

## 7. Definition of Done (Verificação Obrigatória Antes de Encerrar)

Antes de concluir sua resposta:
1. Execute os comandos de verificação do projeto (`npx tsc --noEmit`, `npm run lint`, `npm run build` conforme `package.json`) e corrija 100% dos erros.
2. Em projetos sem etapa de build, confirme que todos os caminhos relativos (`./css/`, `./js/`, `./assets/`) existem no disco e que não há erros de sintaxe.
3. Remova qualquer `console.log` de depuração, import não utilizado ou código comentado morto.