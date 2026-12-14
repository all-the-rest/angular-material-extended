# AGENTS.md – Regeln für "Angular Material Extended"

> Verbindlich für ALLE Agents (KI & Humans) in diesem Repository. Vor jeder Arbeit lesen.

> **Nur Regeln, keine Entscheidungen:** Diese Datei enthält ausschließlich Regeln — Anweisungen, die für jede Arbeit in diesem Repo gelten. Dauerhafte Entscheidungen, Begründungen, Messwerte und Historie gehören nicht hierher, sondern in `docs/`/`features/` bzw. die Projekt-Doku; offene Punkte nach `AGENTS.todo.md`; Erledigtes in die Git-Historie.

## 0. TL;DR

- Plan in [`AGENTS.todo.md`](./AGENTS.todo.md) führen – nichts ohne Task-Eintrag bauen.
- Angular v22, **Standalone + Signals + Zoneless**, **pnpm** ausschließlich.
- **Kein Inline-CSS** – immer externe `.scss` via `styleUrl`. Selector-Prefix: **`rui-`**.
- Keine Commits/Pushes ohne explizite Anweisung.

## 1. Plan-Pflicht

- Vor Beginn MUSS der Task in [`AGENTS.todo.md`](./AGENTS.todo.md) als `- [ ]` existieren, vor Beginn auf `- [~]`, danach auf `- [x]`. Neue Erkenntnisse/Follow-ups als Sub-Tasks ergänzen.

## 2. Projekt-Identität

- Display-Name: Angular Material Extended · npm-Package: `@all-the.rest/mat-extended` (+ Secondary Entrypoints) · GitHub: `all-the-rest/angular-material-extended` · Lizenz: MIT · Package Manager: **pnpm**.
- **Unofficial-Disclaimer** (Community-Erweiterung, nicht mit Google/Angular-Team affiliiert) MUSS in jeder README erhalten bleiben.

## 3. Tooling & Befehle

- Node `>=22`, pnpm über `packageManager`/`engines.pnpm` gepinnt; Angular + Material/CDK v22 oder neuestes gemeinsames Stable (M3 Theming); Monorepo: Nx; Tests: Vitest.
- **Keine** `npm install`/`yarn` – immer `pnpm install`/`pnpm add`; `pnpm-lock.yaml` MUSS committet werden.

```bash
pnpm install
pnpm nx build mat-extended   # Library (packages/mat-extended, → dist/)
pnpm nx test mat-extended    # Unit-Tests (Vitest, Executor @nx/angular:unit-test)
pnpm nx lint mat-extended    # ESLint (maxWarnings: 0)
pnpm nx build demo           # Demo-App
pnpm nx e2e demo-e2e         # Playwright E2E
pnpm nx serve demo           # Demo lokal (Root-Script: pnpm dev)
```

## 4. Code-Stil (Angular v22)

- **Standalone Components only** – keine NgModules.
- **Signals first**: `input()`, `output()`, `model()`, `computed()`, `signal()`, `effect()`. **Keine** `@Input()`/`@Output()`, **kein** `EventEmitter`.
- Signal-Inputs in Templates **immer mit `()`** aufrufen (z. B. `disabled()`, `values()`); fehlende `()` → NG8109 und MÜSSEN vor Commit behoben werden.
- **Control Flow**: `@if`, `@for`, `@switch` – keine Structural Directives.
- **Zoneless**: keine `setTimeout`/`zone.run`-Hacks.
- **Strict TS** für Library und Demo: `strict: true`; auch ohne konfiguriertes `noUncheckedIndexedAccess` Indexzugriffe so behandeln, als wäre es aktiv. Kein `any` ohne Begründung.

## 5. Styling

- **Library**: komponenteneigene SCSS via `styleUrl` (kein Inline-`styles`, kein `<style>` in Templates), semantische Klassennamen mit `rui-`-Prefix (z. B. `.rui-toast__message`), **keine Tailwind-Utilities** in Library-Templates, M3-Tokens konsequent (`var(--mat-sys-*)`, keine Hardcoded-Farben/-Pixel), `ViewEncapsulation` Standard `Emulated`, kein `::ng-deep`.
- **Demo** (`apps/demo/src/styles.scss`): Angular-Material-M3-Theme (`mat.theme(...)`) + SCSS. Fakt: Tailwind ist derzeit nicht eingerichtet; Demo-Styling nicht als Tailwind voraussetzen oder Utilities ohne explizite Einrichtung einführen. Falls Tailwind aktiviert wird: ausschließlich Tailwind v4 via `@tailwindcss/postcss`, Content-Scan nur `apps/demo/src/`, M3-Tokens via Arbitrary Values (z. B. `bg-[var(--mat-sys-surface)]`); keine Tailwind-Utilities in Library-Templates.

## 6. Verbot von eslint-disable

- **Keine** `eslint-disable`/`eslint-disable-next-line`/`eslint-disable-line`-Kommentare, **kein** `// @ts-ignore`/`// @ts-expect-error`. Pre-existing Lint-Fehler MÜSSEN vor dem Commit behoben werden.

## 7. Definition of Done

- Implementierung vollständig inkl. aller Inputs/Outputs/Signals; ≥80 % Coverage (Statements + Branches + Functions); Playwright-E2E mit Mobile Chrome **und** Desktop Chrome; A11y (Keyboard, ARIA, Focus); Demo-Seite vorhanden (§17); keine eslint-disable-Kommentare.
- Erst `[x]` in `AGENTS.todo.md`, wenn die GitHub Action (§18) grün durchläuft.

## 8. Changelog

- Jede Änderung vor dem Release in `CHANGELOG.md` eintragen; Keep-a-Changelog/SemVer (`## [x.y.z] – YYYY-MM-DD`, Kategorien `Added`/`Changed`/`Deprecated`/`Removed`/`Fixed`/`Security`); Neues unter `## [Unreleased]`; eigener Bullet pro Änderung, keine leeren Einträge.

## 9. Forms-Integration

- Jede form-fähige Komponente unterstützt beides: **Reactive Forms** via `ControlValueAccessor` (Helper: `packages/mat-extended/src/common/control-value-accessor.ts`, Basisklasse `RuiValueAccessor`) und **Signal-API** via `model()` parallel (Muster wie `readonly croppedImage = model<string>()`).

### 9.1 Composable Form Fields – kein internes `mat-form-field`

- Komponenten sind composable, **nicht** self-contained: **kein** `<mat-form-field>` in Library-Templates; der Consumer kapselt Appearance/Label/Hint/Error und entscheidet selbst. Komponenten rendern nur das native Input/Select/Textarea und binden auf `matInput`/`matSelect` etc.
- Falsch: `<rui-multi-select [options]="fruits" [(values)]="selected" />` ohne umgebendes Form Field. Richtig (und so in der Demo zu zeigen): `<mat-form-field appearance="outline">` mit `<mat-label>` + Komponente + Hint/Error darin.

## 10. Theming

- **Niemals** hardcodierte Farben – immer M3-Tokens (`--mat-sys-*`) oder Custom-Tokens aus `packages/mat-extended/src/theme/_tokens.scss`.
- **Fakt:** Die derzeit gemeinsam genutzten Theme-/Token-Partials liegen unter `packages/mat-extended/src/theme/` (`_tokens.scss`, `_theming.scss`).
- **Regel:** Pro Komponente ist ein eigener `_theming.scss`-Partial für ihr Komponenten-Theming anzulegen. Gemeinsame Token-Definitionen bleiben im zentralen `_tokens.scss`; die vorhandenen zentralen Partials ersetzen keine Komponenten-Partials.

## 11. SSR

- Browser-APIs **nur** via Guard aus `packages/mat-extended/src/common/platform.ts`. Overlay-/DOM-Manipulation erst nach SSR-Check.

## 12. Tests (strikt – zentrale Library)

- Kein Feature-Code ohne Tests. Runner: Vitest (`@nx/angular:unit-test` in `packages/mat-extended/project.json`, `@analogjs/vitest-angular`).
- Jede öffentliche Methode/Komponente/Directive/Pipe/Service MUSS einen `.spec.ts`-Test haben; Coverage ≥80 % (Statements + Branches + Functions); A11y-Tests (Keyboard, ARIA, Focus) verpflichtend für interaktive Komponenten.
- Vor jedem Commit MUSS `pnpm nx test mat-extended` grün sein. Sub-Agents erstellen immer auch Tests; für **jeden Bug** zuerst einen reproduzierenden Test schreiben.

## 13. Accessibility

- Tastatur-bedienbar, ARIA-Rollen/-Labels wo sinnvoll, Focus-Management bei Overlays, mindestens WCAG AA; bei Dialogen/Toasts `aria-live` für dynamische Updates.

## 14. Commits & Branches

- Conventional Commits (`feat(scope):`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `perf:`, `BREAKING CHANGE:` im Footer); Branches `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`; keine Merge-Commits ohne Begründung – Rebase bevorzugt.

## 15. Selector & Naming

- Prefix `rui-`; Dateinamen `kebab-case.ts`; Klassen `PascalCase` mit `Rui`-Prefix; Public APIs in `index.ts` pro Secondary Entry Point; Interfaces/Types mit `Rui*`-Prefix.

## 16. Publikation & Library-Struktur

- Jede Komponente = eigener Secondary Entry Point (`ng-package.json` + `package.json` je Komponente unter `packages/mat-extended/`).
- `peerDependencies` (`@angular/core`, `@angular/common`, `@angular/forms`, `@angular/material`, `rxjs`) niemals als Runtime-Dependency.
- Vor Publish MUSS `pnpm nx build mat-extended` grün sein. SemVer; bei `v0.x.x` sind Breaking Changes in Minor-Versionen erlaubt. Release läuft über `v*`-Tag → `release.yml` (§18).

## 17. Demo-App

- Jede Komponente MUSS eine Demo-Seite in `apps/demo/src/app/pages/` haben; Aufbau `# heading` → `<ui example>` → `<rui-showcase-code [html]="..." [ts]="...">`.
- Form-fähige Komponenten zeigen alle 3 Paradigmen (Template-driven, Reactive, Signal) und werden immer in `<mat-form-field>` gewrappt (§9.1).

## 18. CI/CD

- `ci.yml` (PRs + `main`): `pnpm nx test mat-extended --parallel=4`, `pnpm nx lint mat-extended`, `pnpm nx build mat-extended`; E2E-Job baut Library + Demo und fährt Playwright gegen `apps/demo-e2e`; `deploy-demo` (nur `main`, nach grünem Test+E2E) → Demo nach GitHub Pages.
- `release.yml` (`v*`-Tag): Build/Test/Lint/Demo/E2E → npm-Publish `--provenance --access public` → GitHub Release aus der CHANGELOG-Sektion der Version.

## 19. Agent-Verhalten

- **Keine** `pnpm add` ohne Rückfrage; bei Unsicherheit nachfragen.
- Vor jedem Commit: `pnpm nx lint mat-extended` (mit `fix`-Option des Executors), `pnpm nx run-many -t build test --skip-nx-cache` über den Workspace (einschließlich `demo:build` und dem von `@nx/vitest` abgeleiteten `demo:test`) und `pnpm nx e2e demo-e2e` – erst committen, wenn alle grün. Lint immer mit Fix; bei Fehlern vollen Output lesen, nicht retry.
- **Build-Warnungen (NG8109, Angular Compiler) nie ignorieren**: beide Builds mit `--skip-nx-cache` prüfen und Warnungen vor dem Commit beheben.
- `AGENTS.todo.md` sofort aktualisieren; Tab-Größe 2 Spaces. **AI-Tool-Ordner** (`.opencode/`, `.agents/` etc.) NIEMALS committen.

### 19.1 Build-Agent-Delegation

- Build-/Verify-Flow (pull → delegieren → verifizieren → committen → pushen + CI) folgt dem Skill `build-verify` (`agents-skills`), Kernregel `.agents/rules/build-verify.md` – hier nicht wiederholt. Commit-Schema/Amend-vs.-neuer-Commit: `build-verify`; Conventional Commits zusätzlich §14. **Wann** etwas grün sein muss, steht oben.

## 20. Parallelisierung & Sub-Agents

- Sequentielles Scaffolding läuft seriell im Haupt-Agent; parallelisierbar sind CI/CD-YAMLs, Konfigs, READMEs, Skeleton-Tests. Implementierung + Validierung im selben Sub-Agent (keine getrennten Sub-Agents für Code + Test); Sub-Agents arbeiten dateibasiert, Ergebnisse prüft der Haupt-Agent.

## 21. Bedingte Routen

- Neue Komponente → §9/§9.1 (Forms/composable), §12 (Tests), §16 (Entry Point), §17 (Demo) als eine Einheit erledigen.
- Browser-/Overlay-Code berührt → §11 (`platform.ts`) zuerst lesen.
- Styling/Farben berührt → §5 + §10 (Library-Tokens, kein Tailwind in der Library).
- Release steht an → §8 (CHANGELOG/Unreleased) + §16 + `release.yml`-Ablauf (§18).

<!-- nx configuration start-->
<!-- Leave the start & end comments to automatically receive updates. -->

## General Guidelines for working with Nx

- For navigating/exploring the workspace, invoke the `nx-workspace` skill first - it has patterns for querying projects, targets, and dependencies
- When running tasks (for example build, lint, test, e2e, etc.), always prefer running the task through `nx` (i.e. `nx run`, `nx run-many`, `nx affected`) instead of using the underlying tooling directly
- Prefix nx commands with the workspace's package manager (e.g., `pnpm nx build`, `npm exec nx test`) - avoids using globally installed CLI
- You have access to the Nx MCP server and its tools, use them to help the user
- For Nx plugin best practices, check `node_modules/@nx/<plugin>/PLUGIN.md`. Not all plugins have this file - proceed without it if unavailable.
- NEVER guess CLI flags - always check nx_docs or `--help` first when unsure

## Scaffolding & Generators

- For scaffolding tasks (creating apps, libs, project structure, setup), ALWAYS invoke the `nx-generate` skill FIRST before exploring or calling MCP tools

## When to use nx_docs

- USE for: advanced config options, unfamiliar flags, migration guides, plugin configuration, edge cases
- DON'T USE for: basic generator syntax (`nx g @nx/react:app`), standard commands, things you already know
- The `nx-generate` skill handles generator discovery internally - don't call nx_docs just to look up generator syntax

<!-- nx configuration end-->

## Gates

Regeln dieser Ebene. Was nur ein Verzeichnis betrifft, gehört in die
`AGENTS.md` **dieses** Verzeichnisses — sie wird geladen, wenn eine Datei
daraus gelesen wird.

Ein Plan in `docs/plans/` beginnt mit `**Status:** Plan | In Arbeit | Done |
Empfehlung, nicht implementiert`.

Die kanonischen Agent-Regeln laufen über `ratchet` (Preset `agent-rules`):
`ratchet check` vor jedem Commit und in der CI.
