# MarsBased SvelteKit Style Guide

We build Svelte applications with [SvelteKit 3](https://svelte.dev/docs/kit) and [Svelte 5](https://svelte.dev/docs/svelte) in runes mode, and we run them on [Bun](https://bun.sh) from development to production. This guide covers the same ground as our [React guidelines](/guides/development/react-guidelines.md) and builds on our [TypeScript guidelines](/guides/typescript-guidelines.md).

<!-- vscode-markdown-toc -->
* 1. [Do's and Don'ts](#1-dos-and-donts)
	* 1.1. [Use TypeScript](#11-use-typescript)
	* 1.2. [Use the generator to bootstrap the project](#12-use-the-generator-to-bootstrap-the-project)
	* 1.3. [Use mise and Bun](#13-use-mise-and-bun)
	* 1.4. [Write runes-mode components](#14-write-runes-mode-components)
	* 1.5. [Use runes for state](#15-use-runes-for-state)
	* 1.6. [Use remote functions for data](#16-use-remote-functions-for-data)
	* 1.7. [Do name prop types](#17-do-name-prop-types)
	* 1.8. [Lint and format with ESLint](#18-lint-and-format-with-eslint)
	* 1.9. [Make substantial compositions their own component](#19-make-substantial-compositions-their-own-component)
* 2. [General project organization and architecture](#2-general-project-organization-and-architecture)
	* 2.1. [SvelteKit project structure](#21-sveltekit-project-structure)
	* 2.2. [Framework conventions win](#22-framework-conventions-win)
	* 2.3. [Nearest common ancestor and `_shared` folders](#23-nearest-common-ancestor-and-_shared-folders)
	* 2.4. [Configuration and environment variables](#24-configuration-and-environment-variables)
	* 2.5. [References (project structure)](#25-references-project-structure)
* 3. [Description of the most common patterns used to solve common problems](#3-description-of-the-most-common-patterns-used-to-solve-common-problems)
	* 3.1. [State management](#31-state-management)
		* 3.1.1. [Local state management](#311-local-state-management)
		* 3.1.2. [Global state management](#312-global-state-management)
		* 3.1.3. [URL state](#313-url-state)
	* 3.2. [Remote functions](#32-remote-functions)
	* 3.3. [Mutations](#33-mutations)
	* 3.4. [Forms](#34-forms)
	* 3.5. [External services](#35-external-services)
	* 3.6. [REST](#36-rest)
	* 3.7. [Database](#37-database)
	* 3.8. [Routing](#38-routing)
		* 3.8.1. [File roles](#381-file-roles)
		* 3.8.2. [Route paths](#382-route-paths)
		* 3.8.3. [Access route parameters](#383-access-route-parameters)
	* 3.9. [Server and client code](#39-server-and-client-code)
	* 3.10. [Hooks, auth and errors](#310-hooks-auth-and-errors)
	* 3.11. [Internationalization](#311-internationalization)
	* 3.12. [Testing](#312-testing)
* 4. [Libraries](#4-libraries)
	* 4.1. [Recommended libraries](#41-recommended-libraries)
* 5. [Learning resources](#5-learning-resources)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

##  1. Do's and Don'ts

###  1.1. Use TypeScript

Always, with `strict: true` and `checkJs: true`. Follow our [TypeScript guidelines](/guides/typescript-guidelines.md). `svelte-check` must stay at 0 errors: it runs in the pre-commit hook and in CI.

Svelte-specific additions to that guide:

- Types come from the foundations: Drizzle tables for the database, valibot schemas for anything that crosses the network. Derive DTOs from them (`export type PostDTO = Post & { author: AuthorDTO }`) instead of restating the columns
- Use valibot as the validation library, not zod. It is what remote functions, formisch and `defineEnvVars` share, and it ships less code to the browser. SvelteKit accepts any [Standard Schema](https://standardschema.dev/) library, so zod works too, but a project picks one and sticks to it
- Use `interface` only for module augmentation, where merging is the point: `App.Locals`, `App.Error` and third-party types in `src/app.d.ts`

###  1.2. Use the generator to bootstrap the project

```bash
bunx sv create my-app
```

Pick the SvelteKit minimal template, TypeScript, and the add-ons we use: ESLint, Vitest, Playwright, Tailwind CSS, Drizzle and Paraglide. Then add shadcn-svelte (`bunx shadcn-svelte@latest init`). `sv` is also the tool for migrating a SvelteKit 2 project (`bunx sv migrate`).

Use [`@sveltejs/adapter-bun`](https://svelte.dev/docs/kit/adapter-bun) unless the hosting platform needs a specific adapter. It writes the server to `build/`, which runs with `bun ./build`.

###  1.3. Use mise and Bun

Every SvelteKit project uses [Bun](https://bun.sh) as its package manager and runtime, plus the toolset from our [meta tools guide](/guides/development/meta-tools-guide.md): mise for versions and tasks, lefthook for Git hooks, dekit for development processes and Docker Compose for the database. That guide has the rules. This section says how they apply to a SvelteKit project:

- Bun is the only runtime: there is no Node, locally, in CI or on the deploy. CLIs with a `node` shebang (Vite, ESLint, svelte-check, drizzle-kit, Playwright) run as `bunx --bun <cli>`, which makes Bun answer to `node`. A tool that stops working on Bun is a reason to pin it back, not to add Node
- Pin the Bun version in `.bun-version`, and lefthook and dekit in `[tools]` in `mise.toml`. Exact versions, never `latest` (see [Tool versions](/guides/development/meta-tools-guide.md#tool-versions))
- Everything CI runs is a `package.json` script: `build`, `typecheck`, `lint`, `test` and `e2e`. The mise tasks with the same names wrap them, and in development you only call `mise run <task>`, never `bun run <script>` (see [Tasks CI runs](/guides/development/meta-tools-guide.md#tasks-ci-runs))
- Development-only tasks (`setup`, `dev`, `lint:fix`, `lint:staged`, `db:*`) live only in `mise.toml`
- `mise run dev` opens [dekit](/guides/development/meta-tools-guide.md#dekit-development-processes) (`dekit.yaml`) with one task per long-running process: the database, `vite dev` and, without `autostart`, `svelte-check --watch`
- `mise run setup` installs the [lefthook](/guides/development/meta-tools-guide.md#lefthook-git-hooks) hooks. Don't call `lefthook install` from the `prepare` script: it also runs in CI and in image builds. `lefthook.yml` only calls mise tasks: `lint:staged` and `typecheck` before each commit, `test` and `e2e` before each push

```json
// package.json
"scripts": {
	"prepare": "bunx --bun svelte-kit sync || echo ''",
	"build": "bunx --bun vite build",
	"typecheck": "bunx --bun paraglide-js compile --project ./project.inlang --outdir ./src/lib/paraglide && bunx --bun svelte-kit sync && bunx --bun svelte-check --tsconfig ./tsconfig.json",
	"lint": "bunx --bun eslint .",
	"test": "bunx --bun vitest run",
	"e2e": "bunx --bun playwright test",
	"start": "bun ./build"
}
```

```toml
# mise.toml
[settings]
# Bun's version lives in .bun-version, which CI (oven-sh/setup-bun) also reads
idiomatic_version_file_enable_tools = ["bun"]

[tools]
lefthook = "2.1.9"
dekit = "0.10.3"

[tasks.dev]
description = "PostgreSQL, the Vite dev server and the type-check watcher, one dekit task each"
raw = true
run = "dekit"

# CI runs these package.json scripts directly; the tasks are the development entry point.
[tasks.typecheck]
description = "Type-check (compiles the Paraglide messages, then svelte-kit sync + svelte-check)"
run = "bun run typecheck"

[tasks.lint]
description = "ESLint (no fixes)"
run = "bun run lint"

[tasks."lint:fix"]
description = "ESLint with autofix (Stylistic formatting rules included)"
run = "bunx --bun eslint --fix ."

[tasks."lint:staged"]
description = "Lint and fix the files passed as arguments"
# For the pre-commit hook. mise appends trailing arguments to the command.
run = "bunx --bun eslint --fix --max-warnings=0"

[tasks.test]
description = "Vitest"
run = "bun run test"

[tasks.e2e]
description = "Playwright e2e (builds and previews the app)"
run = "bun run e2e"
```

Use the [standard task names](/guides/development/meta-tools-guide.md#standard-task-names): `setup`, `dev`, `lint`, `lint:fix`, `typecheck`, `test`, `e2e`, `ci`, `reset`, and `db:up`, `db:down`, `db:migrate`, `db:seed` and `db:reset`. SvelteKit projects add `build`, `preview`, `start` and three more for Drizzle: `db:generate`, `db:push` and `db:studio`. Keep these names so anyone can work on any of our projects without reading its README first.

Declare every dependency as a caret range on the latest stable version that fits the ecosystem. When a major can't be adopted yet (a peer dependency isn't ready), stay on the highest compatible one and write down why in the project docs.

###  1.4. Write runes-mode components

Svelte 5 runes are the standard. Legacy syntax is banned in new code and gets migrated when you touch it:

| Don't                                      | Do                                     |
| ------------------------------------------ | -------------------------------------- |
| `export let name`                          | `const { name }: Props = $props()`     |
| `$: doubled = count * 2`                   | `const doubled = $derived(count * 2)`  |
| `on:click={...}`                           | `onclick={...}`                        |
| `<slot>`, `<svelte:fragment>`, `$$slots`   | `{#snippet}` + `{@render}`             |
| `use:action`                               | `{@attach ...}`                        |
| `<svelte:component this={Component}>`      | `<Component />`                        |
| `<svelte:self>`                            | `import Self from './this.svelte'`     |
| `class:active={isActive}`                  | `class={cn('base', isActive && 'active')}` |
| `svelte/store`, `writable`, `$app/stores`  | `.svelte.ts` modules, `$app/state`     |
| `$$props`, `$$restProps`                   | `const { a, ...rest }: Props = $props()` |

Other markup rules:

- Always key `{#each}` blocks by a stable unique id, never by the index: `{#each posts as post (post.id)}`
- Pass values from JS to CSS with `style:--var={value}`. Style child components with CSS custom properties before reaching for `:global`

###  1.5. Use runes for state

- `$state` is for values that something reactive reads. Everything else is a plain `const` or `let`
- Use `$state.raw` for large objects that are replaced rather than mutated (DTO lists, query results): deep-proxying every row costs more than it gives
- Compute with `$derived`, never with `$effect`. Use `$derived.by(() => { ... })` when the computation needs statements
- Props are not snapshots: anything computed from a prop is `$derived`, or it goes stale when the parent updates it
- Pages and layouts are reused across navigations: anything computed from `data` or `page` must be `$derived`, or it shows the previous route's values

`$effect` is an escape hatch, only for syncing with something outside Svelte (a cookie, a third-party library, imperative DOM). Never assign `$state` inside an effect, and never wrap an effect in `if (browser)`: effects don't run on the server.

| Instead of an effect for...      | Use                                          |
| -------------------------------- | -------------------------------------------- |
| Reacting to a click or change    | The event handler                            |
| Deriving a value                 | `$derived`                                   |
| Fetching when an argument moves  | `await` a remote query (see [3.2](#32-remote-functions)) |
| Attaching to an element          | `{@attach ...}`                              |
| Logging                          | `$inspect` / `$inspect.trace(label)`         |
| `window` / `document` events     | `<svelte:window>` / `<svelte:document>`      |

```ts
// Good
const sortingState = $derived(sorting ? [{ id: sorting.sortBy, desc: sorting.direction === 'desc' }] : []);

// Bad: writes state from state
let sortingState = $state([]);
$effect(() => {
	sortingState = sorting ? [{ id: sorting.sortBy, desc: sorting.direction === 'desc' }] : [];
});
```

###  1.6. Use remote functions for data

[Remote functions](https://svelte.dev/docs/kit/remote-functions) (`query`, `command`, `form`, `prerender` from `$app/server`) are our data layer. They play the role that TanStack Query plus Server Actions play in our React projects: typed server functions, cached and deduplicated per argument, awaitable in the template during SSR and callable from the browser.

Async Svelte (`compilerOptions.experimental.async`) is on, so async data belongs in the template or in a `$derived`, never in an effect with hand-rolled `isLoading` and `error` flags. Wrap awaiting subtrees in `<svelte:boundary>` with `pending` and `failed` snippets.

```svelte
<!-- Good -->
<svelte:boundary>
	{#each (await getPosts({ query })).items as post (post.id)}
		<PostRow {post} />
	{/each}

	{#snippet pending()}<Spinner />{/snippet}
	{#snippet failed(error, reset)}<ErrorMessage {error} onretry={reset} />{/snippet}
</svelte:boundary>

<!-- Bad: $effect + .then() + AbortController + isLoading/error state -->
```

See [Remote functions](#32-remote-functions) for the rules.

###  1.7. Do name prop types

Declare an exported `XProps` type in the component's `<script lang="ts">` and destructure `$props()` against it. Don't use anonymous object types. This follows the [Use named types](/guides/typescript-guidelines.md#use-named-types-avoid-anonymous-types) and "Export every type" rules from our TypeScript guidelines.

```svelte
<!-- src/routes/posts/_shared/create-post-dialog.svelte -->
<script lang="ts">
	import type { CreatePostParams } from '#lib/remote-functions/posts/types.js';

	export type CreatePostDialogProps = {
		open?: boolean;
		onClose: () => void;
		onSubmit: (params: CreatePostParams) => void;
	};

	const { open = false, onClose, onSubmit }: CreatePostDialogProps = $props();
</script>
```

Generic components declare their type parameters on the script tag: `<script lang="ts" generics="TSchema extends FormSchema">`.

###  1.8. Lint and format with ESLint

- [eslint-plugin-svelte](https://sveltejs.github.io/eslint-plugin-svelte/) (`recommended`) and [typescript-eslint](https://typescript-eslint.io/)
- Format with [ESLint Stylistic](https://eslint.style/) (`@stylistic/eslint-plugin`, `customize` preset) plus the `svelte/*` layout rules instead of Prettier, so one `--fix` pass lints and formats
- Sort and validate Tailwind classes with [eslint-plugin-better-tailwindcss](https://github.com/schoero/eslint-plugin-better-tailwindcss) against the project's `app.css`
- `mise run lint:fix` fixes, `mise run lint` only reports

###  1.9. Make substantial compositions their own component

The same rule as in our [React guidelines](/guides/development/react-guidelines.md#110-make-substantial-compositions-their-own-component): a composition becomes its own component as soon as it has a name, its own state or handlers, or more than a few lines of nested markup, even if it's used only once. The same composition repeated in two places is a component by definition. Give it a file, an exported props type (see [1.7](#17-do-name-prop-types)) and place it at the nearest common ancestor of its consumers (see [2.3](#23-nearest-common-ancestor-and-_shared-folders)).

In Svelte this matters more than in React: a `.svelte` file is a component, so a page that grows by accretion ends up as one huge file with dozens of `$state` variables and handlers. Split early.

##  2. General project organization and architecture

Organization follows the file-system routing: a file lives at the path that describes where it is used, not in a global bucket grouped by kind. Folders and files are kebab-case. Runes modules end in `.svelte.ts`, remote functions in `.remote.ts`.

###  2.1. SvelteKit project structure

```
src/
|- app.html               # HTML shell
|- app.css                # Tailwind entry point and design tokens
|- app.d.ts               # App.Locals, App.Error and library type augmentation
|- env.ts                 # every env var, declared with defineEnvVars (see 2.4)
|- hooks.server.ts        # handle (auth, i18n, security headers) and handleError
|- hooks.ts               # universal hooks (reroute), optional
|- params.ts              # route param matchers, optional
|- routes/
|  |- +layout.svelte      # root layout
|  |- +layout.server.ts   # root shell data (e.g. { isAdmin } from locals)
|  |- _shared/            # app-wide: root layout parts, sidebar, list page, table state
|  |- posts/
|  |  |- +page.svelte     # /posts
|  |  |- _shared/         # posts-only: columns.ts, create-post-dialog.svelte, ...
|  |  |- [id]/
|  |     |- +page.svelte  # /posts/:id
|  |- auth/
|  |  |- logout/
|  |     |- +server.ts    # POST /auth/logout
|  |- api/                # REST, cron and webhook endpoints (+server.ts only here)
|     |- cron/
|        |- sync/
|           |- +server.ts
|- lib/                   # imported as #lib/...
   |- components/
   |  |- ui/              # shadcn-svelte primitives (added by its CLI, don't restructure)
   |  |- form/            # formisch field wrappers (form-input.svelte, ...)
   |- remote-functions/   # one folder per domain (see 3.2)
   |  |- posts/
   |  |  |- types.ts      # valibot schemas + inferred types
   |  |  |- posts.remote.ts
   |  |  |- create-post.remote.ts
   |  |- errors.ts
   |- server/             # server-only code (DB, secrets, external clients)
   |  |- db/
   |  |  |- index.ts      # Drizzle client
   |  |  |- schema.ts     # re-exports every table
   |  |  |- posts.ts      # one table per file
   |  |- api/             # REST client for an external API (optional, see 3.6)
   |  |  |- client.ts
   |  |  |- generated/    # Hey API output, do not edit
   |  |- auth.ts
   |- types/              # DTOs and shared types
   |  |- dtos/
   |     |- post.ts
   |- paraglide/          # Paraglide output, gitignored
   |- utils.ts
messages/                 # i18n message files, one JSON per locale
drizzle/                  # generated migrations
e2e/                      # Playwright tests
|- support/               # fixtures, seed helpers
static/
vite.config.ts            # Vite + Kit config (there is no svelte.config.js)
mise.toml                 # tasks and meta tool versions
.bun-version              # Bun version, read by mise and CI
dekit.yaml                # development processes for mise run dev
lefthook.yml              # Git hooks
.dockerdev/compose.yml    # PostgreSQL for development
```

Compared to our Next.js structure: `src/routes/` plays the role of `app/`, `_shared/` replaces the `_components/` and `_lib/` private folders, `src/lib/remote-functions/` replaces Server Actions and the TanStack Query layer, and `src/lib/server/` holds everything the browser must never see.

###  2.2. Framework conventions win

SvelteKit, Drizzle, Paraglide, shadcn-svelte and Playwright conventions are never overridden by our own rules. When they conflict, the convention wins:

- `+page.svelte`, `+page.server.ts`, `+layout.*`, `+server.ts`, `+error.svelte` and `$types` are SvelteKit reserved names
- `src/lib/`, `src/lib/server/`, `src/app.d.ts`, `src/app.html`, `src/hooks.server.ts`, `src/hooks.ts`, `src/env.ts`, `src/params.ts` and `vite.config.ts` are reserved locations
- Any `server/` directory outside `src/routes`, and any file with a `server` name segment (`foo.server.ts`), is server-only. Never use those names for browser code
- `src/lib/components/ui/` is shadcn-svelte output, added by its CLI. Don't restructure it. Once added it is project code: its classes follow our [CSS guidelines](/guides/development/css-guidelines.md), so re-apply those fixes after regenerating a component
- `src/lib/paraglide/` is Paraglide output, a gitignored build artifact

###  2.3. Nearest common ancestor and `_shared` folders

Put a file in the deepest folder that contains every consumer:

- One route uses it: that route's `_shared/`
- Several routes under the same parent use it: the parent's `_shared/`
- Unrelated top-level routes or the root layout use it: `src/routes/_shared/`
- Code outside `src/routes` uses it (server code, remote functions, hooks, e2e): `src/lib/**`

Exception: generic UI components with no domain knowledge (a combobox, a dialog shell, a form input) always live in `src/lib/components/`, even if only one route uses them today. They are the project's design system, not route code.

Move a file up only when a second consumer appears outside its subtree, and move it down when it loses consumers. Don't pre-place files "where they might be shared later".

```
src/routes/
|- _shared/                   # app-wide: root-layout.svelte, data-table.svelte, table-state.svelte.ts
|- posts/
   |- +page.svelte
   |- _shared/                # posts-only: columns.ts, edit-post-dialog.svelte
```

SvelteKit only turns a folder into a URL segment when it contains a `+page`, `+layout` or `+server` file, so `_shared/` never shows up in a URL. Never name it `[shared]`: square brackets are the syntax for route parameters.

###  2.4. Configuration and environment variables

There is no `svelte.config.js` in SvelteKit 3. Everything that used to sit under `kit.*` is an option of the `sveltekit()` Vite plugin in `vite.config.ts`:

```ts
// vite.config.ts
export default defineConfig(({ command }) => ({
	plugins: [
		tailwindcss(),
		sveltekit({
			adapter: adapter({ precompress: true }),
			paths: { origin: process.env.ORIGIN },
			...(command === 'serve' ? {} : { csp }), // dev needs inline scripts for HMR
			compilerOptions: { experimental: { async: true } },
			experimental: { remoteFunctions: true }
		}),
		paraglideVitePlugin({ project: './project.inlang', outdir: './src/lib/paraglide' })
	]
}));
```

- Remote functions and async Svelte are still experimental in the stable release: both flags are required
- The build must run on Bun (`bunx --bun vite build`), like everything that imports `#lib/server/db`
- `paths.origin` is read at build time. adapter-bun doesn't read `ORIGIN` at runtime and assumes `https://<host>` when it's unset, so a build without `ORIGIN` fails the CSRF check on plain http
- Set a strict CSP in production

Declare every environment variable once, in `src/env.ts`, with `defineEnvVars` and a valibot schema when the raw string isn't the right shape. Server code imports from `$app/env/private`; only the variables marked `public: true` are available to the browser, from `$app/env/public`. Leave `static` off: we build once and configure at runtime, and secrets are never available at build time.

```ts
// src/env.ts
import { defineEnvVars } from '@sveltejs/kit/env';
import * as v from 'valibot';

export const variables = defineEnvVars({
	DATABASE_URL: { schema: v.pipe(v.string(), v.url()) },
	API_URL: { schema: v.pipe(v.string(), v.url()) },
	INTERNAL_API_URL: { schema: v.optional(v.pipe(v.string(), v.url())) },
	PUBLIC_SUPPORT_EMAIL: { public: true, schema: v.pipe(v.string(), v.email()) }
});
```

```ts
import { DATABASE_URL } from '$app/env/private';
```

Nothing reads `process.env` except code that runs outside Kit: `vite.config.ts`, `drizzle.config.ts`, `playwright.config.ts`, `scripts/**` and `e2e/support/**`.

###  2.5. References (project structure)

- SvelteKit 3 [project structure](https://svelte.dev/docs/kit/project-structure) docs
- [Migrating to SvelteKit 3](https://svelte.dev/docs/kit/migrating-to-sveltekit-3)

##  3. Description of the most common patterns used to solve common problems

###  3.1. State management

- Most "global state" is server state. Keep it on the server and let remote queries cache it instead of copying it into a client store
- If a user could want to share, bookmark or reload a view, its state belongs in the URL
- The server is shared by every user: no module-level mutable state in server code, and no module-level state that SSR could leak between requests

####  3.1.1. Local state management

`$state` in the component is enough most of the time. Keep state as close as possible to the components that use it and lift it only when needed.

####  3.1.2. Global state management

Pick the simplest option that works, in this order:

1. **Server state.** Data that lives in a database or API is read with remote queries and changed with commands. The query cache is the "global store" for that data: don't duplicate it in a client store
2. **URL state.** Anything that describes *which* view the user is looking at: page, filters, search, sort, active tab. See [URL state](#313-url-state)
3. **Context.** For client state that many components read and that must not leak between users during SSR: current user, permissions, theme. Use `createContext` from `svelte` and pass getters, not unwrapped values, so reactivity survives the boundary
4. **`.svelte.ts` modules.** For complex client state (wizards, editors, dialog state, table state): a module that exports a factory returning an object with getters. No `svelte/store`, no `writable`

```ts
// src/routes/_shared/dialog-state.svelte.ts
export type DialogState<TName extends string, TItem> = {
	readonly selected: TItem | undefined;
	isOpen: (name: TName) => boolean;
	openFor: (name: TName, item?: TItem) => void;
	close: () => void;
};

export const createDialogState = <TName extends string, TItem>(): DialogState<TName, TItem> => {
	let open = $state<TName | undefined>(undefined);
	let selected = $state<TItem | undefined>(undefined);

	return {
		get selected() {
			return selected;
		},
		isOpen: (name) => open === name,
		openFor: (name, item) => {
			open = name;
			selected = item;
		},
		close: () => {
			open = undefined;
			selected = undefined;
		}
	};
};
```

```ts
// src/routes/_shared/current-user-context.svelte.ts
import { createContext } from 'svelte';

export type CurrentUserContext = { readonly isAdmin: boolean };

export const [getCurrentUserContext, setCurrentUserContext] = createContext<CurrentUserContext>();
```

```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
	import type { LayoutProps } from './$types';
	import { setCurrentUserContext } from './_shared/current-user-context.svelte';

	const { children, data }: LayoutProps = $props();

	setCurrentUserContext({
		get isAdmin() {
			return data.isAdmin;
		}
	});
</script>

{@render children()}
```

Ephemeral UI state (an open accordion, scroll position) is plain component state or a [snapshot](https://svelte.dev/docs/kit/snapshots), never a shared module.

####  3.1.3. URL state

The URL is the first place to put view state. Rules:

- Search params hold *view* state (`?page=2&query=svelte&sortBy=createdAt&direction=desc`); the path holds *identity* (`/posts/42`). Never put secrets or large payloads in either
- Use the same param names on every list page: `sortBy`, `direction` (`asc` | `desc`) and `query`. Multi-value filters repeat the param (`?tag=a&tag=b`) and are read with `searchParams.getAll()`
- Parse the params in one place, with defaults in that one place too. Omit a param when it has its default value
- Changing a filter or the search query sends the user back to the first page
- `page.url` from `$app/state` is read-only: copy it (`new URL(page.url.href)`) before changing `searchParams`

List pages don't need a loader. The component reads the initial state from `page.url`, the remote query awaits with those arguments during SSR, and later changes go the other way: update the URL first, then change the query arguments. New arguments mean a new cached query instance, which fetches by itself. Write the URL with `window.history.replaceState`, so no navigation, loader or `invalidate()` runs for a sort or filter change:

```ts
// src/routes/_shared/update-url-params.ts
export type UrlParamValue = string | string[] | undefined;

export const updateUrlParams = (params: Record<string, UrlParamValue>): void => {
	const url = new URL(window.location.href);

	for (const [key, value] of Object.entries(params)) {
		url.searchParams.delete(key);

		if (Array.isArray(value)) {
			value.forEach((item) => url.searchParams.append(key, item));
		} else if (value) {
			url.searchParams.set(key, value);
		}
	}

	window.history.replaceState(history.state, '', url);
};
```

```svelte
<!-- src/routes/posts/+page.svelte -->
<script lang="ts">
	import { page } from '$app/state';
	import { getPosts } from '#lib/remote-functions/posts/posts.remote.js';
	import { updateUrlParams } from '../_shared/update-url-params';

	let query = $state(page.url.searchParams.get('query') ?? '');
	let tags = $state(page.url.searchParams.getAll('tag'));

	const posts = $derived(await getPosts({ query, tags }));

	const handleQueryChange = (value: string) => {
		query = value;
		updateUrlParams({ query: value || undefined, page: undefined });
	};
</script>

<input value={query} onchange={(e) => handleQueryChange(e.currentTarget.value)} />
```

Use `onchange`, not `oninput`, on search fields so the query doesn't fire on every keystroke. When several list pages share this logic (pagination, sort, search, load more), extract it once into a `.svelte.ts` factory in `src/routes/_shared/` (for example `createTableState({ query: getPosts, extraParams: () => ({ tags }) })`) instead of repeating it in each page.

Shallow routing, for state that should create a history entry (a modal that the back button closes), is `goto(url, { shallow: true, state })`. `pushState` and `replaceState` from `$app/navigation` are deprecated.

###  3.2. Remote functions

Each domain gets a folder under `src/lib/remote-functions/`:

```
src/lib/remote-functions/posts/
|- types.ts                # valibot schemas + InferOutput types
|- posts.remote.ts         # the listing query
|- create-post.remote.ts   # one file per additional operation
|- edit-post.remote.ts
```

A file is a remote module because its name has the `remote` segment. A `.remote.ts` file can only export remote functions, so the schemas and their types live in `types.ts`. A remote module can't live in a `server/` directory.

| Use           | For                                                                                  |
| ------------- | ------------------------------------------------------------------------------------ |
| `query`       | Reads. Deduplicated per argument, cached while rendered, refreshable                 |
| `query.batch` | A query called once per row: batches the round trips and removes the N+1            |
| `command`     | Writes triggered from event handlers                                                 |
| `form`        | Writes driven by a native `<form>` that must work without JS (see [3.4](#34-forms)) |
| `prerender`   | Data that changes at most once per deploy                                            |
| `query.live`  | Server-pushed streams (async generator)                                              |

**Every remote function is a public HTTP endpoint.** So:

- Every remote function that takes an argument validates it with a valibot schema as its first parameter. `'unchecked'` is forbidden
- Authorization is the first line of the function body, and it comes from the session only. Never from a client-supplied field, and never from `url`, `params` or `route` of `getRequestEvent()`: inside a `query` reading them throws, and inside a `command` or `form` they describe the calling page, which the caller controls
- A remote function without an auth call is a public endpoint. That must be a deliberate decision, and it must only return data that is safe for anonymous callers
- Validate size too: bounded strings (`v.maxLength`) and bounded arrays (`v.maxLength` on `v.array`). A payload with 100,000 ids is a DoS

```ts
// src/lib/remote-functions/posts/types.ts
import * as v from 'valibot';

export const POST_SORT_COLUMNS = ['title', 'createdAt'] as const;

export const getPostsParams = v.object({
	page: v.optional(v.pipe(v.number(), v.integer(), v.minValue(0))),
	perPage: v.optional(v.pipe(v.number(), v.integer(), v.maxValue(100))),
	sortBy: v.optional(v.picklist(POST_SORT_COLUMNS)),
	direction: v.optional(v.picklist(['asc', 'desc'])),
	query: v.optional(v.pipe(v.string(), v.maxLength(200))),
	tags: v.optional(v.pipe(v.array(v.string()), v.maxLength(50)))
});
export type GetPostsParams = v.InferOutput<typeof getPostsParams>;

export const createPostParams = v.object({
	title: v.pipe(v.string(), v.trim(), v.minLength(1), v.maxLength(200)),
	body: v.pipe(v.string(), v.maxLength(20_000))
});
export type CreatePostParams = v.InferOutput<typeof createPostParams>;
```

```ts
// src/lib/remote-functions/posts/posts.remote.ts
import { and, ilike, inArray } from 'drizzle-orm';
import { query } from '$app/server';
import { getSessionOrRedirect } from '#lib/server/auth.js';
import { db } from '#lib/server/db/index.js';
import { postsTable } from '#lib/server/db/posts.js';
import { getPostsParams } from './types';

export const getPosts = query(getPostsParams, async ({ page = 0, perPage = 30, query = '', tags = [] }) => {
	getSessionOrRedirect();

	const whereConditions = and(
		query ? ilike(postsTable.title, `%${query}%`) : undefined,
		tags.length ? inArray(postsTable.tag, tags) : undefined
	);

	const items = await db.select().from(postsTable).where(whereConditions).limit(perPage).offset(page * perPage);
	return { items, totalCount: await db.$count(postsTable, whereConditions) };
});
```

List queries always return `{ items, totalCount }`.

Queries are keyed by their serialized argument: `getPosts({ page: 0 })` in two components is the same instance, and you never need to hold a reference to refresh it. `query`, `form` and `prerender` may `redirect()`; `command` can't, and it can't be called during render: return a value and let the caller navigate.

`load` functions (`+page.server.ts`) are only for data that can't come from a remote query. Most pages don't need one. When a page has a loader it stays pure (parse, await, return) and the component reads it with `const { data }: PageProps = $props()`.

###  3.3. Mutations

Components import the `.remote.ts` module and call commands from event handlers. After the mutation, update the cached queries in this order of preference:

1. **Patch in place.** When the command returns the updated row, set it on the loaded query instance with `.set()`. No round trip
2. **Single-flight mutation.** When the change affects data the client can't patch (inserts, reorders, counts), refresh the query inside the same request instead of making a second one. The server refreshes the queries it knows about (`void getPost(id).refresh()`, or `getPost(id).set(updated)`). For queries that depend on client arguments (filters, loaded pages), the client asks for them with `.updates(getPosts)` and the command accepts them with `requested(getPosts, limit).refreshAll()`. The `limit` is mandatory and must be a real worst case: the list comes from the client
3. Optimistic UI is `withOverride` or the instance's `.set()`, never a hand-copied array

A command that callers invoke with `.updates()` must refresh those queries when it succeeds: SvelteKit enforces it.

Never call `refreshAll()`, `invalidate()`, `invalidateAll()` (deprecated) or `goto()` after a mutation to "reload everything".

```ts
// src/lib/remote-functions/posts/create-post.remote.ts
import { command, requested } from '$app/server';
import { authAsAdminOrRedirect } from '#lib/server/auth.js';
import { db } from '#lib/server/db/index.js';
import { postsTable } from '#lib/server/db/posts.js';
import { MAX_REFRESHED_LIST_PAGES } from '../list-params';
import { getPosts } from './posts.remote';
import { createPostParams } from './types';

export const createPost = command(createPostParams, async ({ title, body }) => {
	await authAsAdminOrRedirect();

	const [post] = await db.insert(postsTable).values({ title, body }).returning();
	await requested(getPosts, MAX_REFRESHED_LIST_PAGES).refreshAll();

	return post;
});
```

```ts
// src/routes/posts/+page.svelte (script)
const handleCreatePost = async (params: CreatePostParams) => {
	dialog.close();
	await createPost(params).updates(getPosts);
};
```

###  3.4. Forms

Forms use [formisch](https://formisch.dev/) with a valibot schema on the client, and submit through a `command()`:

- The form component validates and hands typed values to an `onSubmit` callback prop. It doesn't know which command runs, so the same dialog serves "create" and "edit"
- The command's schema re-runs the validation on the server. No extra step needed
- Use the shared field wrappers in `src/lib/components/form/` (`form-input.svelte`, `form-date-picker.svelte`, `form-checkbox.svelte`) instead of wiring labels and errors in every form
- The client form schema can differ from the command schema (an empty string in the form becomes `null` in the payload). Keep it next to the form, in the route's `_shared/`, and convert explicitly in the submit handler

```ts
// src/routes/posts/_shared/post-form-schema.ts
import * as v from 'valibot';

export const postFormSchema = v.object({
	title: v.pipe(v.string(), v.minLength(1)),
	body: v.string()
});
export type PostFormValues = v.InferOutput<typeof postFormSchema>;
```

```svelte
<!-- src/routes/posts/_shared/create-post-dialog.svelte -->
<script lang="ts">
	import { createForm, Field } from '@formisch/svelte';
	import FormDialog from '#lib/components/form/form-dialog.svelte';
	import FormInput from '#lib/components/form/form-input.svelte';
	import type { CreatePostParams } from '#lib/remote-functions/posts/types.js';
	import { m } from '#lib/paraglide/messages.js';
	import { postFormSchema, type PostFormValues } from './post-form-schema';

	export type CreatePostDialogProps = {
		open?: boolean;
		onClose: () => void;
		onSubmit: (params: CreatePostParams) => void;
	};

	const { open, onClose, onSubmit }: CreatePostDialogProps = $props();

	const form = createForm({ schema: postFormSchema, initialInput: { title: '', body: '' } });

	const handleSubmit = (values: PostFormValues) => onSubmit(values);
</script>

<FormDialog {open} {form} {onClose} title={m['posts.create']()} submitLabel={m['common.create']()} onSubmit={handleSubmit}>
	{#snippet fields()}
		<Field of={form} path={['title']}>
			{#snippet children(field)}
				<FormInput id="title" label={m['posts.title']()} {field} />
			{/snippet}
		</Field>
	{/snippet}
</FormDialog>
```

We use formisch rather than SvelteKit's `form()` because it keeps real JS types (dates, `null`, nested arrays) instead of FormData strings, has field arrays and per-field touched and dirty state, validates on blur or input, works with non-native controls (bits-ui date pickers, comboboxes), and doesn't bind the form to one endpoint.

Reach for `form()` only when a form must work without JavaScript (a public sign-up or contact form). In that case spread its fields with `form.fields.<name>.as('text')` (a hand-written `name` attribute is rejected), and remember that `enhance()` doesn't reset the form: call `form.element.reset()`.

Business-rule errors that belong to a field come back from the command as a typed error body (for example `{ code: 'duplicate', field: 'title' }`) and are shown on that field.

###  3.5. External services

- One folder per external service under `src/lib/server/` (`src/lib/server/google/`, `src/lib/server/api/`, `src/lib/server/stripe/`), with its client, its types and its data transformations
- External services are only called from the server: remote functions, `+server.ts` endpoints, hooks. The browser talks to our remote functions, never to a third-party API with our credentials
- Prefer generated types over hand-written ones: Hey API for REST, GraphQL Code Generator for GraphQL

###  3.6. REST

- Generate the client and its types from the OpenAPI spec with [Hey API](https://heyapi.dev/) (`@hey-api/openapi-ts`) into `src/lib/server/api/generated/`
- Hand-write only `src/lib/server/api/client.ts` (base URL, auth headers, interceptors) and thin wrappers around the generated code
- The client lives under `src/lib/server/`, so it only ever runs on the server. When the platform exposes the API over an internal network, it must use that internal URL and fall back to the public one. Going out through the public hostname costs DNS, TLS and a round trip outside the network on every request
- Export the ready-to-use client, never the factory that takes a base URL. Resolving `INTERNAL_API_URL || API_URL` in each remote function is a step someone eventually forgets, and the cost shows up as latency, not as an error

```ts
// src/lib/server/api/client.ts
import { API_URL, INTERNAL_API_URL } from '$app/env/private';
import { createClient, createConfig } from './generated/client';

export const api = createClient(createConfig({ baseUrl: INTERNAL_API_URL ?? API_URL }));
```

```ts
// src/lib/remote-functions/invoices/invoices.remote.ts
import { query } from '$app/server';
import { getSessionOrRedirect } from '#lib/server/auth.js';
import { listInvoices } from '#lib/server/api/generated/sdk.gen.js';
import { api } from '#lib/server/api/client.js';
import { getInvoicesParams } from './types';

export const getInvoices = query(getInvoicesParams, async ({ page = 0 }) => {
	getSessionOrRedirect();
	const { data } = await listInvoices({ client: api, query: { page }, throwOnError: true });
	return data;
});
```

GraphQL follows the same shape: a server-only client in `src/lib/server/graphql/`, types from GraphQL Code Generator, and remote functions as the only way the browser reaches it.

###  3.7. Database

[Drizzle](https://orm.drizzle.team/) on PostgreSQL, in `src/lib/server/db/`:

- The app connects through [Bun SQL](https://bun.sh/docs/runtime/sql) (`drizzle-orm/bun-sql`), so anything that imports `#lib/server/db` must run on Bun. postgres.js stays as a dev dependency for code that runs outside Kit: drizzle-kit, `scripts/**` and `e2e/support/**`
- Bun SQL puts the SQLSTATE in `errno`, not in `code`. Wrap the check in one helper (`isUniqueViolation(error)`) instead of reading error codes in each remote function
- One table per file, re-exported from `schema.ts`. Types come from the table, never hand-written: `export type Post = typeof postsTable.$inferSelect`
- Constraints belong in the schema (`.notNull()`, `.references()`, `.unique()`), not in application code. Index every column that is regularly filtered, sorted or joined on
- Compose `where` conditions as values and pass them to both the count and the page query, so they can't drift apart. `and()` ignores `undefined`, so an absent filter is `undefined`
- Never run one query per row: fetch the set with `inArray(...)`, or use `query.batch` at the remote function layer
- Raw SQL goes through the `sql` template so values are parameterized
- Multi-statement writes run in `db.transaction(async (tx) => ...)`, and every statement inside uses `tx`
- Schema change → `mise run db:generate` → review the SQL → commit `drizzle/` together with the schema. Applied migrations are never edited. `db:push` is for throwaway local iteration only

DTOs in `src/lib/types/dtos/` import row types with `import type { Post } from '#lib/server/db/posts.js'`. The type import is erased, so it doesn't pull server code into the client bundle.

###  3.8. Routing

####  3.8.1. File roles

| File                | Role                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------- |
| `+page.svelte`      | Page component. Awaits remote queries; reads loader data (if any) with `const { data }: PageProps = $props()` |
| `+layout.svelte`    | Wraps its children and persists across navigation. Renders `{@render children()}`               |
| `+layout.server.ts` | Shell data only (for example `{ isAdmin }` from `locals`)                                        |
| `+page.server.ts`   | Thin, pure loader for data no remote query can provide. Most pages don't have one                |
| `+server.ts`        | REST, cron and webhook endpoints, only under `src/routes/api/**` (plus special cases such as logout) |
| `+error.svelte`     | Error boundary for its subtree                                                                    |

- `[id]` for route parameters, `[...rest]` for rest parameters, `[[optional]]` for optional ones, `(group)` for layout groups that add no URL segment
- Validate parameters with matchers in `src/params.ts`: `[id=uuid]`
- `+server.ts` handlers return `Response.json(body, { status })`. `json()` and `text()` from `@sveltejs/kit` are deprecated. A `204` returns no body at all

####  3.8.2. Route paths

Don't write a hand-made route map. Use `resolve()` from `$app/paths`: SvelteKit types it from the route tree, so a wrong path or a missing parameter is a type error and links can never drift from the folders.

```svelte
<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<a href={resolve('/posts')}>All posts</a>
<a href={resolve('/posts/[id]', { id: post.id })}>Read more</a>
```

Use `resolve()` for `redirect()` and `goto()` too. `base`, `assets` and `resolveRoute` from `$app/paths` no longer exist in SvelteKit 3; `asset()` is for files in `static/`.

####  3.8.3. Access route parameters

For a route like `/posts/[postId]/comments/[commentId]`:

```ts
// in a component
import { page } from '$app/state';
const { postId, commentId } = $derived(page.params);

// in a loader or +server.ts
export const load: PageServerLoad = ({ params }) => { ... };
```

A remote query can't read `params` from `getRequestEvent()` (it throws). Pass the parameter as an argument and validate it in the schema: `getPost({ id: page.params.postId })`.

###  3.9. Server and client code

There are no server components in Svelte: every page is rendered on the server and hydrated in the browser. The boundary is where code lives, not a directive:

- Anything that touches the database, secrets or `$app/env/private` lives under `src/lib/server/**` or inside a remote function. Kit refuses to bundle a server module for the browser, even through an unused re-export
- `import type { ... } from '#lib/server/...'` is the only allowed reference to a server module from client code
- Don't name a browser file `*.server.ts` or put it in a `server/` folder by accident

Imports that changed in SvelteKit 3:

| Need                                              | Import from                                     |
| ------------------------------------------------- | ----------------------------------------------- |
| Anything under `src/lib`                          | `#lib/...` (Node subpath imports in `package.json`). `$lib` no longer exists |
| `dev`, `browser`, `building`, `version`           | `$app/env`                                      |
| Env vars                                          | `$app/env/private`, `$app/env/public`           |
| `query`, `command`, `form`, `getRequestEvent`     | `$app/server`                                   |
| `Handle`, `HandleServerError`, `sequence`         | `@sveltejs/kit/hooks`                           |
| `error`, `redirect`, `invalid`, `RequestHandler`  | `@sveltejs/kit`                                 |
| `resolve`, `asset`, `match`                       | `$app/paths`                                    |
| `page`, `navigating`, `updated`                   | `$app/state` (`$app/stores` is deprecated)      |

```json
// package.json
"imports": {
	"#lib": "./src/lib/index.js",
	"#lib/*": "./src/lib/*"
}
```

###  3.10. Hooks, auth and errors

`src/hooks.server.ts` composes small `Handle` functions with `sequence` (security headers, i18n, auth). The auth handle validates the session cookie on every request and fills `event.locals`; remote functions then authorize from `locals` on their first line with helpers such as `getSessionOrRedirect()` and `authAsAdminOrRedirect()` from `#lib/server/auth.ts`.

```ts
// src/hooks.server.ts
export const handle: Handle = sequence(handleSecurityHeaders, handleParaglide, handleAuth);
```

- `resolve(event)` returns a `Promise<Response>`: `await` it
- Preload self-hosted fonts with the `preload` filter of `resolve`, not with a hand-written `<link rel="preload">`: SvelteKit 3 passes fonts to it. A filter replaces the default, so keep `js` and `css` in it: `preload: ({ type, filename }) => type === 'js' || type === 'css' || (type === 'font' && filename === PRELOADED_FONT)`
- `event.request` is read-only in `handle`
- Cookies: set `path: '/'` explicitly, `httpOnly`, `secure` and `sameSite`. Cookie names are ASCII only
- `redirect()` to another origin must opt in with an allowlist: `redirect(307, url, { external: ['https://accounts.google.com'] })`
- Mutating requests need a same-origin `Origin` header or a non-form `Content-Type`, or SvelteKit rejects them as CSRF. Cross-origin form posts are allowed only through `csrf.trustedOrigins`

Errors:

- Inside remote functions and loaders, throw `error(status, message)`. The second argument is a string, and extra `App.Error` fields go in the third
- Every error goes through `handleError` with a `kind`: `'app'` (thrown with `error()`), `'framework'` (404, 405, 413), `'validation'` (a remote argument failed its schema) or `'unknown'` (anything thrown raw)
- Log unknown errors message-only: database errors carry the bound parameters, which can include personal data. Never return them to the client

```ts
export const handleError: HandleServerError = ({ kind, error, event }) => {
	if (kind !== 'unknown') return;
	console.error(`[${event.request.method}] ${event.url.pathname} — ${describeError(error)}`);
	return { message: 'An unexpected error occurred' };
};
```

See our [Security guidelines](/guides/security/README.md) for the rest.

###  3.11. Internationalization

[Paraglide](https://inlang.com/m/gerre34r/library-inlang-paraglideJs) with message files in `messages/<locale>.json`. It compiles messages to tree-shakeable functions, so only the messages a page uses reach the browser. The `paraglideMiddleware` runs in `hooks.server.ts` and the Vite plugin writes the output to `src/lib/paraglide/`.

```svelte
<script lang="ts">
	import { m } from '#lib/paraglide/messages.js';
</script>

<h1>{m['posts.title']()}</h1>
```

Never hard-code user-facing strings in components.

###  3.12. Testing

- Unit tests: [Vitest](https://vitest.dev/) with two projects in `vite.config.ts`. `server` runs `*.test.ts` in Node; `client` runs `*.svelte.test.ts` in a real browser with [Vitest browser mode](https://vitest.dev/guide/browser/) and [vitest-browser-svelte](https://github.com/vitest-community/vitest-browser-svelte). Set `expect.requireAssertions: true`
- End-to-end tests: [Playwright](https://playwright.dev/) in `e2e/`, against the production build (`vite build && vite preview`), not the dev server
- Favour end-to-end tests over component tests, and cover critical paths rather than aiming for general coverage
- Keep business logic in pure functions and unit test them
- Every test stands alone: reset the database and seed what the test needs in a fixture (`e2e/support/fixtures.ts`). Import `test` and `expect` from that fixture, not from `@playwright/test`
- Nothing reaches a real third party: stub external services and mock network calls with `page.route()`
- Selectors: on multilingual apps, interactive elements use `data-testid`, because `getByRole(..., { name })` breaks when the copy changes. Headings, links, dialogs and assertions about what the user reads use role and text. Never target CSS or XPath structure
- Web-first assertions only (`await expect(locator).toBeVisible()`), which retry. No `page.waitForTimeout()`
- `page.request.post()` sends no `Origin` header, so SvelteKit rejects it as CSRF. Pass `headers: { origin: 'http://localhost:4173' }`

See also our [Testing guidelines](/guides/development/testing-guidelines.md).

##  4. Libraries

###  4.1. Recommended libraries

- Framework: [SvelteKit 3](https://svelte.dev/docs/kit) with [Svelte 5](https://svelte.dev/docs/svelte), [adapter-bun](https://svelte.dev/docs/kit/adapter-bun)
- Tooling: [Bun](https://bun.sh) as package manager and runtime; [Vite DevTools](https://github.com/vitejs/devtools) with the Svelte panels (`@sveltejs/vite-devtools-svelte`) in `vite dev`; mise, lefthook, dekit and Docker Compose as in the [meta tools guide](/guides/development/meta-tools-guide.md)
- Components: [shadcn-svelte](https://shadcn-svelte.com/) (built on [bits-ui](https://bits-ui.com/); copies the components into `src/lib/components/ui/`)
- Styling: [tailwindcss](https://tailwindcss.com/) v4, with [cn](https://www.npmjs.com/package/cn) for class merging and [tailwind-variants](https://www.tailwind-variants.org/) for variants. See our [CSS guidelines](/guides/development/css-guidelines.md)
- Validation: [valibot](https://valibot.dev/)
- Forms: [formisch](https://formisch.dev/) (`@formisch/svelte`)
- Data fetching and mutations: SvelteKit remote functions
- Database: [Drizzle ORM](https://orm.drizzle.team/) with [Bun SQL](https://bun.sh/docs/runtime/sql) ([postgres.js](https://github.com/porsager/postgres) only for drizzle-kit and scripts)
- Internationalization: [Paraglide](https://inlang.com/m/gerre34r/library-inlang-paraglideJs)
- Tables: [TanStack Table](https://tanstack.com/table) v9 through its official Svelte 5 adapter (`@tanstack/svelte-table`), not the shadcn-svelte `data-table` wrapper
- Dates: [@internationalized/date](https://react-spectrum.adobe.com/internationalized/date/) (what bits-ui date pickers use)
- Svelte utilities: [runed](https://runed.dev/) (runes-based helpers: debounce, element size, persisted state...), [mode-watcher](https://mode-watcher.svecosys.com/) for dark mode
- Icons: [phosphor-svelte](https://github.com/haruaki07/phosphor-svelte) or [@lucide/svelte](https://lucide.dev/guide/packages/lucide-svelte). One per project in app code; shadcn-svelte primitives ship with `@lucide/svelte` and keep it
- Typed REST client: [Hey API](https://heyapi.dev/)
- Utilities: [es-toolkit](https://es-toolkit.dev/)
- Testing: [Vitest](https://vitest.dev/) (browser mode), [vitest-browser-svelte](https://github.com/vitest-community/vitest-browser-svelte), [Playwright](https://playwright.dev/), [Testcontainers](https://testcontainers.com/) for a real database in tests
- Lint and format: [eslint-plugin-svelte](https://sveltejs.github.io/eslint-plugin-svelte/), [ESLint Stylistic](https://eslint.style/), [eslint-plugin-better-tailwindcss](https://github.com/schoero/eslint-plugin-better-tailwindcss)

##  5. Learning resources

- Svelte's interactive tutorial is the best starting point: https://svelte.dev/tutorial
- SvelteKit 3 docs: https://svelte.dev/docs/kit
- Remote functions: https://svelte.dev/docs/kit/remote-functions
- Migrating to SvelteKit 3: https://svelte.dev/docs/kit/migrating-to-sveltekit-3
- Svelte 5 runes: https://svelte.dev/docs/svelte/what-are-runes
