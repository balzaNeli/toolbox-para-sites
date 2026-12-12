---
name: skill-router
description: Use when creating a new web system, website, web app, SaaS, e-commerce, dashboard, or API-backed web application whose creation needs routing across multiple skills, frameworks, lifecycle stages, or conflicting instructions; only for new web system creation, not trivial edits, bug fixes, refactors, or non-web tasks.
---

# Web System Skill Router

Route **creation of a new web system** to the **fewest skills that fully cover it**, in dependency and lifecycle order, with explicit handoffs and verification. This skill never duplicates another skill's content. It maps triggers, checks availability, picks winners, orders `skill` calls, and composes sequential or parallel pipelines.

## Scope gate

Apply this router only when the deliverable is a **new** web system. Examples: static website, marketing site, SPA, full-stack SaaS, e-commerce, dashboard, API-backed web app, CMS, realtime app, PWA, or an AI-enabled web app.

In-scope deliverables may include frontend, backend, database, authentication, testing, accessibility, SEO, internationalization, observability, security, CI/CD, and production deployment when needed.

For anything else, say `skill-router not applicable`, recommend at most one obviously relevant skill, install nothing, and stop. This router is not applicable to bug fixes, refactors, maintenance, isolated edits, code review alone, or non-web tasks. A request to change an existing web app is in scope only when creating a new capability/system, not merely repairing or restructuring existing behavior.

**Single-skill bypass.** If exactly one skill obviously applies, load it directly; do not route. **Trivial bypass.** Skip routing for trivial one-file edits and purely mechanical changes. A simple static website still uses this router only when routing across skills or lifecycle stages is useful.

## Mandatory bootstrap (before anything else for in-scope routed tasks)

Once `Scope gate` passes, output mandatory provisional `Flight plan` first; run read-only initial preflight when available; process prerequisites in this order; `Re-scan`; re-emit revised plan; then remaining project discovery, final live-catalog preflight, skill selection, invocation, or any `edit`/`write`/destructive tool. **Unless `Plan-only mode` applies**, find and install what is missing; nothing is silently skipped. Finding/installing prerequisites requires verification plus **user has authorized installation** and **harness/organization permissions**; **Otherwise, emit exact commands for approval** and mark blocked. **Never claim** a prerequisite or skill was installed, loaded, invoked, or verified when it was not. If already installed or loaded, verify rather than reinstall. Mark blocked and short-circuit downstream work when a prerequisite cannot be verified or loaded. Re-emit revised plan when selection changes, including after `Re-scan`.

1. **Superpowers.** If `Superpowers` is not already installed/loaded, read instructions in `./superpowers` or `./superpowers.md`, whichever exists; install the plugin/skill for current harness; restart/reload when required; verify `skill` lists `using-superpowers`. Do not invent install commands; use verified local instructions.
2. **ECC.** If `ECC` is not already installed, run `npx ecc-universal@2.2.3 setup`. Verify package source + harness compatibility + setup target before running. Re-scan project + global skills. If `npx` is unavailable or setup is blocked, emit exact commands for approval; mark reduced coverage; don't claim ECC skills are installed. Published ECC 2.2.3 `setup` targets Claude Code; **for OpenCode**, run `npx ecc-universal@2.2.3 install --profile full --target opencode` with explicit `--enable-hooks` or `--no-hooks`, only when authorized. Apply requires permission + verification + explicit hook choice. Harness-specific failures (for example invalid existing `ecc-install-state`) block rather than silently falling back.
3. **UI UX Pro Max.** If `UI UX Pro Max` (`ui-ux-pro-max`) is not installed, run:

   ```bash
   npm install -g ui-ux-pro-max-cli

   cd /path/to/your/project
   uipro init --ai opencode
   ```

   `npm install -g` requires permission. `cd /path/to/your/project` is a placeholder; run `uipro init --ai opencode` from project root. If `uipro` is unavailable, restart/reload shell or verify installation. Re-scan project + global skills.

4. **Re-scan + continue.** Re-scan after each installation; restart/reload if required; verify installed `name` + `description`, harness compatibility, prerequisites; project overrides global. `Find and install missing skills` handles remaining selected skills. **Bundle installation does not replace verification or per-skill `skill` invocation.** Because Superpowers, ECC, UI UX Pro Max install many packages/skills, **most recommended skills** may already be present; still choose minimum context-matching skills and invoke every selected skill individually under `Mandatory skill invocation`.

## Project discovery

Before routing, inspect available project context. Read `AGENTS.md`, `DESIGN.md`, `package.json`, lockfiles, framework configuration, existing components, data modules, and relevant `src/data/*`, `js/data.js`, or equivalent local data. Never ask the user to paste files that are already readable.

Detect framework, language, rendering mode, styling system, package manager, test runner, build tool, database, auth provider, hosting target, and existing design conventions. Use what the project already uses. Run only real `scripts` listed in `package.json`; **Do not invent `scripts`, package names, APIs, props, commands, or framework features.**

Classify only what changes routing:

- **Deliverable:** static website, content site, SPA, full-stack SaaS, e-commerce, dashboard, API-backed app, CMS, realtime, PWA, or AI-enabled web app.
- **Stage:** discovery, specification, architecture, UI, backend, data, testing, review, release.
- **Risk:** forms, authentication, secrets, payments, PII, multi-tenancy, file upload, search, SEO, accessibility, i18n, performance, realtime, migrations, API compatibility, deployment.

## Live skill catalog preflight

Build an `installed skills` map from the **live catalog**, not from memory or a stale snapshot. Scan project and global skill roots exposed by the harness. Read only frontmatter `name` + `description`; **Do not read skill bodies** until a skill wins. **Project overrides global** on name collision. Other harness roots are allowed when documented; no machine-specific absolute paths are embedded here.

1. **Prefilter** by task keywords, framework names, deliverable, lifecycle stage, trigger words, and exclusions in `description`.
2. Match at most one primary skill per stage. Prefer **specific framework beats generic**; drop generic duplicates and conflicting losers before reading bodies.
3. Compute `missing skills = selected skills - installed skills`. Also check required prerequisites.
4. Re-scan catalog after installation, after `catalog changed`, or when a cited skill is not found. Cache a per-session scan keyed by catalog roots; invalidate on changes; never reuse a stale persisted snapshot.
5. Keep the flight plan and compact stage outputs as shared state; do not carry full skill bodies or transcripts between stages.

## Find and install missing skills

For every missing selected skill, find and install it when the user has authorized installation and harness/organization permissions allow it. Otherwise, emit exact commands for approval. If the harness exposes `find-skills`, use it as the discovery wrapper. Do not merely suggest a skill when it can be installed and loaded for the task. Do not process only a subset when verified installation and permission are available for every missing selected skill.

The Skills CLI workflow is:

```bash
npx skills find <query> [--owner <owner>]

# Verify the match, then choose one:
npx skills add <owner/repo@skill> -y       # project-local installation
npx skills add <owner/repo@skill> -g -y   # global installation, only when permitted
```

`<query>` is a capability keyword such as `react testing`, `accessibility`, `api design`, or `deployment`, not an invented package name. `<owner/repo@skill>` must come from verified search results. `-y` skips confirmation; `-g` installs globally. Prefer project-local installation for project-specific skills; use global only when appropriate. Add `--owner <owner>` when the publisher is known. If `npx skills` is unavailable, copy a verified skill directory into the harness's project skills directory or global skills directory, then restart or reload. Some harnesses require rescanning or restarting after installation.

Before recommending or installing, verify:

1. **Install count** when exposed; prefer 1K+, be cautious below 100.
2. **Source reputation**; prefer **official sources** such as `vercel-labs`, `anthropics`, and `microsoft`, and otherwise inspect the publisher.
3. **Repository stars** when accessible; treat a source with fewer than 100 stars with skepticism.
4. The skill's actual `name`, `description`, harness compatibility, maintenance, permissions, and fit. Do not install solely because a search result exists.
5. The package or directory source. **Do not invent package names.**

After installation, **Re-scan after installation**, **verify installed name** + `description`, verify prerequisites, then invoke the skill. Never restart work with an assumed installation.

If no verified package exists or installation is blocked, **Do not silently substitute**. Report for each unavailable skill: `skill`, `stage`, `reason`, `search query`, `closest loaded fallback`, and impact. Use the closest loaded fallback only when its instructions do not conflict, and mark reduced coverage. A local custom skill may be created only when the user asks or policy permits; creating one does not count as installing an existing skill.

## Flight plan (mandatory first output for routed tasks)

Before any `edit`/`write`/destructive tool, output this block, short. Emit a provisional plan first; run read-only catalog preflight when available; run `Mandatory bootstrap`; re-scan; re-emit revised plan. List unresolved missing skills in `Por quê`, `Descartadas`, or `Verificação`, then re-emit after installation changes the selection. If the user asks only for routing, output the plan without executing it. If the plan changes mid-task, **re-emit** the block before continuing.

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

Rules: one line per skill, no skill bodies, no essays. Use `nenhuma` when no lanes are needed. Every named skill must exist, be installed, or have a verified installation plan. No invented commands: project checks named in `Verificação` must come from real project configuration; bootstrap/install commands must come from verified local or installation instructions. `Main skills` is capped as below.

## Mandatory skill invocation

**A flight-plan entry does not load a skill.** Unless `Plan-only mode` applies, emitting `Main skills` or `Lanes` is not completion; after emitting the plan, execute it.

1. **Invoke `skill` for every selected skill.** In `Main skills` order, call `skill` with the exact catalog `name`. In OpenCode, pass it as `id`. Do not rely on a summary, assumed knowledge, installation, or a name in `Descartadas`. Skills already loaded in this context count as loaded; do not reload them. Invocation of one skill does not replace invocation of another.
   - **Missing selected skills:** run `Find and install missing skills` for every selected skill in `missing skills`. Re-scan, verify installed `name` + `description`, verify prerequisites, then call `skill`. Installation alone does not count as invocation.
   - If verification, permission, harness support, or installation blocks loading, report `skill`, `stage`, `reason`, `search query`, `closest loaded fallback`, and `impact`. Use a fallback only when non-conflicting; mark reduced coverage. Re-emit revised plan. Never claim selected skills were installed or loaded when they were not.
2. **Lanes:** dispatch each independent lane with `Skills to load, in order: \`x\`, \`y\`.`; the child calls `skill` for each named skill in that order. Name only existing or verified-installable skills; parent installs missing skills first when authorized. Parent verifies lane output. Do not mark a lane ready before required skills are loaded.
3. **Proceed:** after every selected skill is loaded or explicitly blocked/reduced coverage, execute stage by stage. Do not output a plan and stop. If `Plan-only mode` applies, output plan only; do not load/install/execute unless separately authorized.

**A name in the plan is not evidence that `skill` was called.**

## Load budget

| Task size | Main-context skills | Notes |
|---|---|---|
| simple | 1-2 | one process + one domain at most |
| complex | 3-5 | one per lifecycle stage |
| huge / multi-domain | 5-6 in main, rest in lanes | >6 in main requires a written justification |

Count only skills loaded in **this** context. Subagent contexts are separate and capped at 4 skills per lane. A flat list of 12 names is not a plan. Do not re-load a skill after its stage is done. Do not re-route. Split conflicting domains into subagents instead of loading conflicting instructions together.

## Ordering and optimization

1. **Classify** deliverable, web stack, stage, dependencies, risk, allowed write surface, acceptance checks.
2. **Emit provisional Flight plan.**
3. **Run `Mandatory bootstrap`** unless `Plan-only mode` applies; `Re-scan`; re-emit revised plan.
4. **Shortlist** installed or verified-installable skills; at most one primary per stage.
5. **Resolve conflicts** in order below.
6. **Topological order:** process skills first, prerequisites before dependents, producers before consumers, implementation before review, verification before completion. Reject cycles and duplicate roles.
7. **Choose mode:** sequential by default; parallel only for independent lanes; hybrid for parallel lanes with sequential work inside and one integration pass.
8. **Compact state:** pass only approved spec, selected stack, plan, API contract, changed files, test output, verification output, risks, and unresolved questions. Keep outputs bounded.
9. **Short-circuit:** if a prerequisite fails or an approval/contract is missing, stop downstream work; diagnose and re-emit the plan. If verification fails, fix causes; never claim done.
10. **Risk gates:** require security review for auth/input/secrets; accessibility checks for interactive UI; test coverage for forms, state, fetch, interaction, API contracts, migrations, and critical paths; explicit verification for payments, PII, multi-tenancy, SEO, performance, i18n, and deployment when in scope.
11. **Plan-only mode:** when asked which skills to use, emit the flight plan; do not edit, install, or execute unless separately authorized.

## Web routing matrix

Representative entries only. The live catalog is authoritative; verify a name before calling it. Load no skill just in case.

| Stage | Process first | Web domain skills | Triggers | Do not load |
|---|---|---|---|---|
| Discovery / product | `brainstorming` | `product-capability`, `intent-driven-development`, `product-lens`, `market-research` | vague idea, unclear acceptance, product shape, research | implementation skills |
| Architecture / planning | `writing-plans` or `blueprint` | `api-design`, `contract-first`, `architecture-decision-records`, `module-governance`, `change-impact` | multi-step, interfaces, schema, migration, shared contracts | UI styling |
| Frontend / UI | `frontend-design-direction` | matching framework skill; `ui-styling`; `design-system`; `frontend-a11y`/`accessibility`; `make-interfaces-feel-better` | screens, components, responsive UI, forms, motion, design review | backend/data skills |
| Framework match | none extra | `react-patterns`, `vue-patterns`, `nuxt4-patterns`, `nextjs-turbopack`, `angular-developer`, `frontend-patterns` | React, Vue, Nuxt, Next.js, Angular, no/cross-framework | load generic only if no framework matches |
| Backend & API | `backend-patterns` or matching framework skill | `nestjs-patterns`, `fastapi-patterns`, `django-patterns`, `laravel-patterns`, `rails-patterns`, `springboot-patterns`, `quarkus-patterns`, `api-design`, `contract-first`, `error-handling`, `security-review` | REST, GraphQL, tRPC, server actions, serverless, auth, validation, serialization | UI-only skills |
| Data | matching data skill | `postgres-patterns`, `mysql-patterns`, `prisma-patterns`, `redis-patterns`, `database-migrations`, `clickhouse-io` | schema, query, cache, migration, transaction, queue, search | frontend design |
| Testing | `test-driven-development` | `react-testing`, `e2e-testing`, `browser-qa`, `frontend-a11y`/`accessibility`, `typescript-patterns`, matching language testing skill, `test-collaboration`, `ai-regression-testing` | new behavior, forms, state, fetch, interaction, API, migration, regression, flaky, coverage | unrelated framework testing |
| Review / security / quality | `requesting-code-review` or `receiving-code-review` | `security-review`, `web-perimeter-owasp-2025-audit`, `codehealth-mcp`, `verification-loop`, matching framework reviewer | diff, auth, input, secrets, headers, dependencies, performance, PR review | new-feature discovery |
| Release / platform | `verification-loop` | `deployment-patterns`, `docker-patterns`, `kubernetes-patterns`, `terraform-patterns`, `github-ops`, `canary-watch`, `production-audit` | CI, containers, infra, preview, production, rollback, monitoring | product/design |
| Web content / discoverability | matching content skill | `seo`, `i18n-sync`, `article-writing`, `docs-governance` or `living-docs-governance`, `humanizer`, `brand-voice` | landing copy, website content, site copy, metadata, sitemap, translation, documentation, accessibility content | unrelated content pipelines |
| Git / delivery | `git-workflow` | `conventional-commit-review`, `finishing-a-development-branch`, `github-ops` | branch, commit, PR, merge, release; only when requested or project policy requires | committing automatically |
| AI-enabled web app | `agent-architecture-audit` if applicable | `agent-harness-construction`, `mcp-server-patterns`, `eval-harness`, `agent-security-hardening`, `prompt-caching-strategy`, `cost-aware-llm-pipeline` | LLM tools, agents, memory, retrieval, evals, model calls inside a web system | unrelated agent infrastructure |

**Purely static** output needs no backend or database skills. Name a substitute check: build if available, referenced asset/path checks, `frontend-a11y`/`accessibility`, `browser-qa`, or `web-perimeter-owasp-2025-audit` for deployed output. Interaction, forms, state, or fetch move a page out of purely static routing.

**Website content order.** For website content or site copy, draft first; use `brand-voice` when voice is defined; run `humanizer` to remove AI-sounding patterns without dropping or inventing supported claims; then verify `seo`, accessibility, facts, terminology, links, and code/path preservation. Do not humanize before drafting.

## Conflict and tie-break rules

Apply in order; first decisive rule wins.

1. **Process before implementation.** Specification, planning, testing discipline, review, and verification order implementation; they do not duplicate domain content.
2. **Specific framework beats generic.** Matching React/Vue/Nuxt/Next/Angular/framework skills beat `frontend-patterns`; matching backend frameworks beat `backend-patterns`. Load generic only when no framework matches or concern is cross-framework.
3. **One TDD cycle.** Use `test-driven-development`; use `tdd-workflow` only when full test pyramid + coverage thresholds are explicitly wanted; never both. Add exactly one matching mechanics skill, such as `react-testing`, `e2e-testing`, or a language testing skill, per lane.
4. **Verification split.** `verification-loop` runs checks; `verification-before-completion` gates claims of success. Load `verification-before-completion` whenever about to claim done.
5. **One orchestrator.** Pick one: `orch-*`, `plan-orchestrate`, `executing-plans`, `subagent-driven-development`, or `orch-pipeline` only for tuning the shared engine. Do not stack orchestrators.
6. **Design pipeline, not bundle.** `frontend-design-direction` -> optional `ui-ux-pro-max` only if a design decision is open -> `ui-styling` -> optional `design-system` for tokens/audit -> `frontend-a11y`/`accessibility`. Add `motion-foundations` before motion patterns only when motion was requested.
7. **API contract.** Use `api-design` for surface design; add `contract-first` when provider/consumer parallel work needs one machine-checkable contract. Do not define competing contracts in separate lanes.
8. **Security by artifact.** Web auth/input/secrets -> `security-review`; configuration -> `security-scan`; deployed perimeter -> `web-perimeter-owasp-2025-audit`; agent framework -> `agent-security-hardening`. Do not load unrelated security skills.
9. **Debugging during creation.** `systematic-debugging` when a check fails or behavior is unexpected; do not patch without reproduction or a documented hypothesis.
10. **Review direction.** `requesting-code-review` before merge; `receiving-code-review` when handling feedback.
11. **Git order.** `git-workflow` -> `conventional-commit-review` -> `finishing-a-development-branch`. No commit/push unless requested or explicitly permitted.
12. **Forms and interaction.** If any form, state, fetch, or interaction exists, TDD is mandatory. Include accessibility, validation, error states, keyboard use, responsive checks, and server-side validation where applicable. No emojis in interface or docs.

## Execution modes

**Sequential** when state flows: spec -> plan -> contract -> implementation -> test -> review -> verification -> release. Most web creation tasks.

**Parallel** only when all are true: 2+ lanes, disjoint write surfaces, no shared state, each lane independently verifiable. Typical independent lanes for a web system: frontend, backend/API, content, research, infra, or test authoring when contracts are frozen.

**Hybrid**: parallel lanes, sequential inside each lane, then one integration + verification pass in the main agent. Never parallelize edits to the same file, the same module, or a module and its direct consumers. **Cap at 3-5 lanes; no duplicate lane.** Wait for all lanes before verifying; never merge partial output.

## SUBAGENT STOP (anti-loop)

If you are running inside a subagent with a specific assigned task, **do not route**. Execute using exactly the skills named in your prompt. If a needed skill was not named, load at most one, then say which one you added in your final report. Never spawn another router or re-decompose the task.

When delegating a lane:

- **Name the exact skills.** Write `Skills to load, in order: \`x\`, \`y\`.` Never write `use appropriate skills` or `route this yourself`.
- **One lane = one domain.** Do not mix backend + UI + copy in one child.
- **Give the full contract:** single measurable goal, allowed write surface, exact skills, prerequisites, acceptance command, return format, verification output.
- **No re-routing.** The child executes; it does not decompose again.
- **Name skills that exist or will be installed first.** Ask the parent to install missing skills; children do not recursively discover or install unless explicitly authorized.
- **Parent owns** integration, conflict resolution, shared contracts, and final verification. Use worktrees or disjoint directories for parallel writers.

Task prompt template:

```md
Objetivo: <single measurable outcome>
Skills to load, in order: `a`, `b`
Escreva apenas em: <files/dir>
Não faça roteamento de skills. Se faltar uma skill, carregue no máximo uma e reporte qual.
Critério de aceite: <command that must pass>
Retorne: resumo, arquivos alterados, saída real da verificação, riscos.
```

## Agents and permissions

Before routing, check custom agents and configuration exposed by the harness, including project/global `agents/`, `opencode.json`, `AGENTS.md`, `CLAUDE.md`, `.claude/agents`, `.opencode/agents`, `.agents`, MCP/tool permissions, and the live subagent list when present.

Route read-only investigation to `explore` or `code-explorer`; architecture to `code-architect`; React/TS review to `react-reviewer` + `typescript-reviewer` when both are needed; Vue/Flutter/FastAPI review to `vue-reviewer` / `flutter-reviewer` / `fastapi-reviewer`; silent failures to `silent-failure-hunter`; types/comments/tests to `type-design-analyzer`, `comment-analyzer`, `pr-test-analyzer`; simplification to `code-simplifier`; general parallel work to `general`. If an agent or skill is absent, apply installation preflight or choose a verified loaded fallback; do not invent it.

If a step is read-only or review-only, prefer a read-only agent. Never give write permissions to a review lane. Respect harness approvals, sandboxing, repository policy, and user scope.

## Verification contract

At each stage, name a check that could actually fail. Final verification requires evidence, not assertions.

1. **Discover real checks.** Read `scripts` in `package.json`, `AGENTS.md`, `DESIGN.md`, CI configuration, framework docs present in-repo, and test configuration. Choose the actual package manager. Do not invent `scripts`. Run available `typecheck`, `lint`, `test`, `build`, and other relevant checks; package scripts commonly map to `npx tsc --noEmit`, `npm run lint`, `npm test`, or `npm run build`, but use only commands verified for this project. `npx tsc --noEmit` is not a substitute for an unavailable project build.
2. **Web checks as in scope:** unit, integration, contract, E2E, browser QA, accessibility, responsive/mobile, keyboard, screen reader, form validation, auth, API, database migration, SEO metadata, i18n, performance, visual, security, and production smoke checks. Run `verification-loop`, then `verification-before-completion`.
3. **No `package.json`:** verify all relative paths (`./css`, `./js`, `./assets`, images, scripts, styles, links, and required local data) exist on disk; run available HTML/CSS/JS or framework checks; do not claim a build. Apply purely static checks for static output.
4. **Stop when** a prerequisite or verification check fails; short-circuit downstream work, report exact error, files, cause, and remaining work. Do not retry the same approach twice without changing something. Report checks run, checks not run, failures, and residual risks.
5. **Clean up:** remove debug logging, unused imports, dead code, temporary artifacts; preserve `USER-SPECIFIED` and `LOCKED`; protect secrets; no automatic commit or push.

## Sync

Trigger when the user says `atualize o skill-router`, `which skills`, a cited skill is not found, or `catalog changed`.

1. Re-scan live project and global skills; read only `name` + `description` frontmatter. Scan `.opencode/skills/*/SKILL.md`, `~/.config/opencode/skills/*/SKILL.md`, `.agents/skills`, `.claude/skills`, or other documented harness roots when present. Project overrides global on name collision; record counts, duplicates, project-only, global-only, missing.
2. Include custom agents, plugins, MCP servers, and harness configuration exposed by the current environment.
3. Rebuild matrix references; flag removed, renamed, conflicting, duplicate, or newly available skills; remove references to skills absent from every root unless marked `missing -> install`; verify installation candidates before recommending them.
4. Re-emit affected flight plans; report deltas. Do not paste all skill descriptions. If unavailable, use live catalog/`search`, then `find-skills` / `npx skills find <query>`; say what is missing rather than inventing names.

## Rationalization table

| Rationalization | Reality | Countermeasure |
|---|---|---|
| `The brief is clear, skip brainstorming.` | Web creation needs acceptance, scope, constraints, and chosen stack. | If no approved spec + plan exists for THIS web system, run `brainstorming` first. |
| `It's a static page, no behavior, skip TDD.` | Even simple pages can have forms, responsive state, assets, accessibility, or regressions. | Purely static uses build + asset + accessibility checks; any form/state/fetch/interaction requires TDD. |
| `Load every web skill just in case.` | Conflicts and context flood hide the right instructions. | Fewest skills; one per role; specific beats generic. |
| `The flight plan lists the skills.` | A name in `Main skills` or `Lanes` is not loaded, installed, or invoked. | Call `skill` for every selected skill in order; first resolve verified installation, unless `Plan-only mode` applies. |
| `A listed skill must be installed already.` | Reference does not imply availability. | Check live catalog; find/install verified missing skills or mark reduced coverage. Installation still does not count as invocation. |
| `Search results are enough to install.` | Unvetted packages and invented names are risky. | Verify source, package, skill name, permissions, reputation, and approval. |
| `Fall back silently.` | The user cannot assess lost coverage. | Report `skill`, `stage`, `reason`, `search query`, `closest loaded fallback`, impact. |
| `Run any likely command.` | Invented scripts fail and hide real verification. | Read `package.json`, CI, and project instructions; run real checks only. |
| `Tests still pass, so behavior is preserved.` | Green checks prove only covered paths. | Check coverage of critical web paths; mutation-test important assumptions. |
| `I can't reproduce locally, I'll patch.` | No reproduction is not no bug. | Require failing regression test or documented repro hypothesis. |
| `CI will catch it.` | CI runs after push. | Run relevant verification locally before claiming done. |
| `Deploy and monitor instead of fixing.` | Production is not a debugger. | Fix cause; use `canary-watch` for rollout evidence. |
| `The subagent will pick the right skills.` | It will guess or load everything. | Pass exact installed/verified skill names in dependency order. |
| `The subagent can route again.` | Recursive routing loops. | SUBAGENT STOP. |
| `One more skill won't hurt.` | Context and instruction conflicts grow. | Enforce load budget; replace lower-value skill. |

## Red flags

Stop and re-route if you catch yourself thinking:

- `Route this non-web task.`
- `Load everything just in case.`
- `This is too simple for a skill.`
- `Figure out skills as I go.`
- `The framework skill is overkill; generic is enough.`
- `No plan for a small change.`
- `Flight plan emitted but no skill calls follow.`
- `Recommend without checking installed.`
- `Install without verification or permission.`
- `Guess the package name.`
- `Verification at the end` without actually running anything.
- `The subagent can decide.`
- `CI is enough.`
- `Claim done with checks not run.`
