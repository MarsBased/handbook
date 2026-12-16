# MarsBased NestJS Style Guide

We build TypeScript APIs with [NestJS](https://nestjs.com/) 12 on [Node.js](https://nodejs.org/) when a project needs the Node ecosystem or a client's team already works with Nest. Nest gives us dependency injection and a module system. On top of that we write one schema per request and response: it validates the input, shapes the output and documents the endpoint, and the front end generates its client from that documentation. This guide targets NestJS 12 (see [1.2](#12-know-what-changed-in-nestjs-12)). For the front ends that consume these APIs, see the [Frontend & mobile](/guides/navigation/frontend-and-mobile.md) section.

<!-- vscode-markdown-toc -->

- 1. [Do's and Don'ts](#1-dos-and-donts)
  - 1.1. [Use TypeScript](#11-use-typescript)
  - 1.2. [Know what changed in NestJS 12](#12-know-what-changed-in-nestjs-12)
  - 1.3. [Write ESM](#13-write-esm)
  - 1.4. [Controllers are thin](#14-controllers-are-thin)
  - 1.5. [Never pass the request around](#15-never-pass-the-request-around)
  - 1.6. [Schemas are the single source of truth](#16-schemas-are-the-single-source-of-truth)
  - 1.7. [Inject through the constructor](#17-inject-through-the-constructor)
  - 1.8. [No circular dependencies](#18-no-circular-dependencies)
  - 1.9. [Document every route](#19-document-every-route)
  - 1.10. [Read configuration in one place](#110-read-configuration-in-one-place)
  - 1.11. [Lint with oxlint, format with Prettier](#111-lint-with-oxlint-format-with-prettier)
  - 1.12. [Use what Nest ships before adding a library](#112-use-what-nest-ships-before-adding-a-library)
- 2. [General project organization and architecture](#2-general-project-organization-and-architecture)
  - 2.1. [Project structure](#21-project-structure)
  - 2.2. [Dependency arrows](#22-dependency-arrows)
  - 2.3. [Deciding where a file goes](#23-deciding-where-a-file-goes)
  - 2.4. [Module file layout](#24-module-file-layout)
  - 2.5. [Tooling](#25-tooling)
- 3. [Description of the most common patterns used to solve common problems](#3-description-of-the-most-common-patterns-used-to-solve-common-problems)
  - 3.1. [Controllers](#31-controllers)
  - 3.2. [Services](#32-services)
  - 3.3. [Models and validation](#33-models-and-validation)
  - 3.4. [Modules and providers](#34-modules-and-providers)
  - 3.5. [Authentication and authorization](#35-authentication-and-authorization)
  - 3.6. [Error handling](#36-error-handling)
  - 3.7. [API conventions](#37-api-conventions)
  - 3.8. [OpenAPI documentation](#38-openapi-documentation)
  - 3.9. [API clients](#39-api-clients)
  - 3.10. [Background jobs](#310-background-jobs)
    - 3.10.1. [Choosing a job library](#3101-choosing-a-job-library)
    - 3.10.2. [pg-boss](#3102-pg-boss)
    - 3.10.3. [BullMQ](#3103-bullmq)
  - 3.11. [Logging](#311-logging)
  - 3.12. [Testing](#312-testing)
  - 3.13. [Database access](#313-database-access)
- 4. [Libraries](#4-libraries)
  - 4.1. [Recommended libraries](#41-recommended-libraries)
  - 4.2. [Libraries to avoid](#42-libraries-to-avoid)
- 5. [Learning resources](#5-learning-resources)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->

<!-- /vscode-markdown-toc -->

## 1. Do's and Don'ts

### 1.1. Use TypeScript

Every Nest project is written in TypeScript and follows our [TypeScript guidelines](/guides/typescript-guidelines.md). Keep `strict` on, and never weaken a controller or a provider with `any` or a type assertion.

### 1.2. Know what changed in NestJS 12

Most tutorials, forum answers and AI suggestions still show NestJS 10 or 11 code. These are the changes this guide relies on:

- The Nest packages ship as ESM only. `nest new` asks whether the project is CommonJS or ESM, and we choose ESM (see [1.3](#13-write-esm)).
- Validation accepts any [Standard Schema](https://standardschema.dev/) (Zod, Valibot, ArkType). Route decorators take a `schema` option and `StandardSchemaValidationPipe` enforces it. `class-validator` is still supported, but we don't use it (see [1.6](#16-schemas-are-the-single-source-of-truth)).
- A schema shapes responses too, through `StandardSchemaSerializerInterceptor` and `@SerializeOptions({ schema })`.
- Exceptions carry a machine-readable code: `new ConflictException("...", { errorCode: "conflict" })`.
- New ESM projects test with [Vitest](https://vitest.dev/) instead of Jest.
- `nest new` sets up [oxlint](https://oxc.rs/docs/guide/usage/linter) and Prettier, and no longer ESLint. We keep both (see [1.11](#111-lint-with-oxlint-format-with-prettier)).
- `@nestjs/config` validates with a Standard Schema, so Joi is no longer needed.
- Lifecycle hooks run by component hierarchy level, so their order can differ from NestJS 11.
- Terminus removed the legacy `HealthIndicator` class and `HealthCheckError`. Custom indicators use `HealthIndicatorService`.
- The CLI deprecates Webpack in favour of `--builder rspack`.

```ts
// Don't: class-validator DTO
export class CreateTeamDto {
  @IsString()
  @Length(1, 80)
  name: string;
}

@Post()
create(@Body() body: CreateTeamDto) {}

// DO: one schema, passed to the route decorator
@Post()
create(@Body({ schema: teamWrite }) body: TeamWrite) {}
```

To migrate a NestJS 11 project, run `nest upgrade --dry-run`, then `nest upgrade`, and review the result against the [migration guide](https://docs.nestjs.com/migration-guide). The upgrade keeps the project's module format, so moving to ESM is a separate change.

### 1.3. Write ESM

New projects set `"type": "module"` and use the `tsconfig.json` that `nest new` generates (`module` and `moduleResolution` set to `nodenext`).

- Relative imports carry the `.ts` extension of the file they point to: `import { TeamsService } from "./teams.service.ts"`. Set `"rewriteRelativeImportExtensions": true` in `tsconfig.json`, so the compiler turns them into the extension Node needs in the build output.
- Never write a `.js` extension in an import, and never add a JavaScript file to the project: scripts and tool configuration are TypeScript too (`vitest.config.ts`, `src/scripts/openapi.ts`).
- `__dirname` and `require()` do not exist in ESM. Use `import.meta.dirname`.
- An existing CommonJS project may stay CommonJS on NestJS 12. If you migrate it to ESM, do it in its own pull request, apart from any feature.

### 1.4. Controllers are thin

A controller validates the input, calls a service with plain arguments and maps the result to a response DTO. Business rules and database access live in the domain, never in the controller.

### 1.5. Never pass the request around

Don't hand the request object to a service, and don't inject it with `@Inject(REQUEST)`. Injecting it makes the provider request-scoped (see [1.7](#17-inject-through-the-constructor)), and either way the business logic ends up tied to HTTP. Extract the values in the controller with decorators and pass the service only what it needs.

Don't use `@Res()` either. It switches the route to manual response handling, so interceptors, serialization and the exception filter no longer apply.

```ts
// Don't
@Post()
create(@Req() request: Request) {
  return this.teams.create(request);
}

// DO
@Post()
create(@Body({ schema: teamWrite }) body: TeamWrite) {
  return this.teams.create(body.name);
}
```

### 1.6. Schemas are the single source of truth

Declare request and response shapes once as [Zod](https://zod.dev/) schemas and derive the TypeScript types from them. Never hand-write an interface or a decorated class that duplicates a schema.

```ts
import { z } from "zod";

export const team = z
  .object({
    id: z.uuid(),
    name: z.string(),
    createdAt: z.iso.datetime(),
  })
  .meta({ id: "Team" });

export type Team = z.infer<typeof team>;
```

Give every response schema an `id` with `.meta()`. The OpenAPI document then lists it once under that name and references it, so the generated client gets a named `Team` type instead of an anonymous one per route.

### 1.7. Inject through the constructor

- Dependencies are `private readonly` constructor parameters. Don't use property injection, and don't call `ModuleRef.get()` for a provider that could be injected.
- Providers are singletons. Don't use `Scope.REQUEST`: a request-scoped provider makes every provider that depends on it request-scoped, so Nest builds that whole chain again on each request.
- Never import an injected class with `import type`. Nest resolves a constructor parameter from the class reference that TypeScript emits, and a type-only import erases that reference. Neither the compiler nor the linter reports the mistake: the app fails at boot with "Nest can't resolve dependencies".

```ts
// Don't: the class is erased at compile time
import type { TeamsService } from "../../domains/teams/teams.service.ts";

// DO
import { TeamsService } from "../../domains/teams/teams.service.ts";
```

### 1.8. No circular dependencies

Never use `forwardRef()`. A cycle between two modules or two providers means the shared piece belongs in a third module (see [2.2](#22-dependency-arrows)).

### 1.9. Document every route

Every controller declares `@ApiTags()` and every route `@ApiOperation({ summary })`. Body and response schemas come from the Zod models. Don't write a schema by hand inside a decorator. See [OpenAPI documentation](#38-openapi-documentation).

### 1.10. Read configuration in one place

`@nestjs/config` validates the environment variables once, at boot, against a Zod schema in `platform/config/`. Nothing else in `src/` reads `process.env`: a variable read outside the schema is never validated, and nobody reading the schema knows the app depends on it. The app refuses to start with an invalid configuration, and `ConfigService` returns the values the schema produced, so a port declared as `z.coerce.number()` is read as a number.

```ts
// src/platform/config/config.module.ts
ConfigModule.forRoot({ isGlobal: true, validationSchema: configSchema });
```

Providers read values through `ConfigService<Config, true>`, typed by the schema: `config.get("REDIS_HOST", { infer: true })`.

The [meta tools guide](/guides/development/meta-tools-guide.md#environment) explains where the variables come from in development.

### 1.11. Lint with oxlint, format with Prettier

Keep the tools `nest new` installs: [oxlint](https://oxc.rs/docs/guide/usage/linter) for linting and [Prettier](https://prettier.io/) for formatting. The generators and `nest upgrade` assume them, and a Nest developer who joins the project already knows the setup. Don't add ESLint.

The generated scripts stay as they are:

```json
"lint": "oxlint --type-aware src/ test/",
"format": "prettier --write \"src/**/*.ts\" \"test/**/*.ts\""
```

We change two things in the generated `.oxlintrc.json`: we make `any` an error (the template turns the rule off) and we restrict the imports this guide forbids.

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "rules": {
    "typescript/no-explicit-any": "error",
    "typescript/no-floating-promises": "error",
    "no-restricted-imports": ["error", {
      "paths": [
        { "name": "class-validator", "message": "Validate with a Zod schema (1.6)." },
        { "name": "class-transformer", "message": "Shape responses with a Zod schema (1.6)." },
        { "name": "@nestjs/common", "importNames": ["forwardRef"], "message": "Break the cycle instead (1.8)." }
      ]
    }]
  },
  "env": {
    "node": true
  }
}
```

- Lint with type information. `--type-aware` needs the `oxlint-tsgolint` package that `nest new` installs, and without it `no-floating-promises` reports nothing.
- To disable a rule, change `.oxlintrc.json` and give the reason in the pull request. Don't use inline disable comments.
- Remove `singleQuote` from the generated `.prettierrc` and keep `"trailingComma": "all"`. We write double quotes, as in the rest of our TypeScript code.
- Prettier owns formatting. Don't turn on style rules in oxlint.
- oxlint does not report compile errors, so the `typecheck` task (`tsc --noEmit`) is mandatory next to `lint`.
- Never let a rule or an automatic fix turn the import of an injected class into `import type` (see [1.7](#17-inject-through-the-constructor)).

The [meta tools guide](/guides/development/meta-tools-guide.md) explains how `lint`, `format` and `typecheck` run locally, in Git hooks and in CI.

### 1.12. Use what Nest ships before adding a library

Nest and its official `@nestjs/*` packages cover most of what an API needs. Use them before reaching for a third-party library. They are released together with the framework, they plug into dependency injection, and the next developer already knows them.

| Need | Use |
|---|---|
| Configuration | `@nestjs/config` |
| OpenAPI | `@nestjs/swagger` |
| Database | `@nestjs/drizzle`, with [Drizzle ORM](https://orm.drizzle.team/) |
| Background jobs on Redis | `@nestjs/bullmq` |
| Scheduled tasks | `@nestjs/schedule` |
| Rate limiting | `@nestjs/throttler` |
| Caching | `@nestjs/cache-manager` |
| In-process events | `@nestjs/event-emitter` |
| Health checks | `@nestjs/terminus` |
| Testing | `@nestjs/testing` |

We choose a third-party library over Nest's own in four cases:

- Validation uses [Zod](https://zod.dev/) instead of `class-validator` (see [1.6](#16-schemas-are-the-single-source-of-truth)). Nest 12 accepts Zod schemas natively, so no adapter library is needed.
- Authentication uses [Better-Auth](https://www.better-auth.com/), the authentication library of our TypeScript projects (see [3.5](#35-authentication-and-authorization)).
- Logging uses [pino](https://getpino.io/) through nestjs-pino, as our [sensitive data logging guide](/guides/security/sensitive-data-logging.md) requires (see [3.11](#311-logging)).
- Background jobs in a project without Redis use [pg-boss](https://github.com/timgit/pg-boss) (see [3.10](#310-background-jobs)). A few jobs do not justify running a new service.

To add any other library, explain in the pull request what Nest lacks and why a provider of our own is not enough.

## 2. General project organization and architecture

A Nest app is a modular monolith. Business logic lives in domain modules. Everything that starts work in the app (an HTTP request, a background job, a cron) goes through a thin adapter that delegates to the domains. The usual Nest layout puts controller, service and entity in one folder per resource. That breaks down as soon as a resource is exposed at two URLs, a job needs the same logic as an endpoint, or a process spans several entities. With the logic in domains, each of those cases has one place to go.

### 2.1. Project structure

```
src/
|- main.ts                # entry point: create the app, mount the docs, listen
|- app.module.ts          # composition: platform modules + the API surface
|- api/                   # HTTP adapters; the folder path IS the URL prefix
|  |- api.module.ts       # imports every API module in one explicit list
|  |- health/
|  |  |- health.module.ts
|  |  |- health.controller.ts   # @Controller("health")
|  |- teams/
|  |  |- teams.module.ts        # imports the Teams domain module
|  |  |- teams.controller.ts    # @Controller("api/teams")
|  |  |- teams.model.ts         # DTOs (Zod) and row-to-DTO mappers
|  |  |- teams.controller.spec.ts
|  |- issues/
|     |- issues.controller.ts   # @Controller("api/issues")
|     |- events/                # nested resource: /api/issues/:issueId/events
|        |- events.controller.ts
|- domains/               # business logic, one module per entity or aggregate
|  |- teams/
|  |  |- teams.module.ts        # provides and exports TeamsService
|  |  |- teams.model.ts         # domain types
|  |  |- teams.service.ts
|  |  |- teams.repository.ts
|  |- issues/
|- queues/                # queue adapters: processors that delegate to domains
|  |- dispatch-alert/
|- workflows/             # orchestration across several domains, named by verb
|  |- dispatch-alert/
|- views/                 # read-only models that fan in over several domains
|  |- project-setup/
|- platform/              # framework plumbing with no domain meaning
   |- auth/
   |- config/
   |- database/
   |- error-filter/
   |- jobs/
   |- log/
   |- openapi/
```

- `api/<url-path>/` holds only controllers and DTOs. The `@Controller()` path equals the folder path and the routes are relative to it, so never repeat the prefix in the route decorators.
- Don't call `app.setGlobalPrefix()`. The prefix is written once, in the controller, where a search for the URL finds it.
- A domain module exports its service. An API module imports the domain modules it needs and declares only controllers.
- Don't create empty categories up front. Create a folder when its first file arrives.
- In a monorepo (see [Workspaces](/guides/development/meta-tools-guide.md#workspaces-one-repository-many-packages)), the database schema and shared queries live in their own package (`packages/db`). Only the Nest app imports it, because the front end never talks to the database.

### 2.2. Dependency arrows

```
api / queues   ->  workflows, views, domains, platform
workflows      ->  domains
views          ->  domains (read-only)
domains        ->  other domains (sparingly, one-way), platform
platform       ->  nothing above it
```

- Domains never import from `api/`, `queues/`, `workflows/` or `views/`.
- A module's `imports` array follows the same arrows. A two-way dependency between two domains means the shared piece belongs in a third domain.
- `app.module.ts` is the only file that imports from every category, and it contains no logic.

### 2.3. Deciding where a file goes

1. HTTP mapping or validation (controller, DTO)? `api/<url-path>/`
1. Another entry point (job processor, cron)? `queues/<name>/`
1. A rule about one entity? `domains/<noun>/`
1. A process spanning several entities? `workflows/<verb>/`
1. A read across several entities? `views/<name>/`
1. Framework plumbing? `platform/<item>/`

### 2.4. Module file layout

Every module has the same shape, whatever its category, and keeps Nest's file suffixes so that `nest generate` output fits without renaming:

```
<category>/<name>/
|- <name>.module.ts        # the Nest module
|- <name>.controller.ts    # adapters in api/ only
|- <name>.service.ts       # logic: no HTTP types
|- <name>.repository.ts    # data access, domains only
|- <name>.model.ts         # schemas and types (DTOs only in api/)
|- <name>.service.spec.ts  # tests next to the code
```

### 2.5. Tooling

Versions, environment, tasks, Git hooks, development processes and local services follow our [meta tools guide](/guides/development/meta-tools-guide.md). A Nest project adds these specifics:

- The runtime is the current Node.js LTS, pinned in `.nvmrc`. The Nest 12 CLI needs Node 22.22.3, 24.15 or 26 and later.
- The package manager is [Bun](https://bun.sh/), pinned in `.bun-version`: `bun install`, `bun add`, `bun run <script>`, and `bun.lock` committed. Create the project with `nest new --package-manager bun`.
- Bun only installs packages and starts scripts. The app, the Nest CLI and the tests run on Node. Never pass `--bun` to `bun run` or `bunx`: it swaps the runtime, so you would test on Bun and deploy on Node.
- The `dev:api` task, which dekit runs, is `nest start --watch`.
- The `typecheck` task is mandatory (see [1.11](#111-lint-with-oxlint-format-with-prettier)).
- The HTTP adapter is Express, the default. Move to Fastify only for a measured performance need, and check every library that touches the request first.

## 3. Description of the most common patterns used to solve common problems

### 3.1. Controllers

```ts
// src/api/teams/teams.controller.ts
import { Body, ConflictException, Controller, Get, Post } from "@nestjs/common";
import { ApiOperation, ApiTags } from "@nestjs/swagger";
import { Roles } from "@thallesp/nestjs-better-auth";
import { TeamsService } from "../../domains/teams/teams.service.ts";
import { ApiErrors, ApiResult } from "../../platform/openapi/decorators.ts";
import { type Team, type TeamWrite, team, teamOf, teamWrite } from "./teams.model.ts";

@ApiTags("Teams")
@Roles(["admin"])
@Controller("api/teams")
export class TeamsController {
  constructor(private readonly teams: TeamsService) {}

  @Get()
  @ApiOperation({ summary: "List teams" })
  @ApiResult(200, team, { isArray: true })
  @ApiErrors(401, 403)
  async list(): Promise<Team[]> {
    return (await this.teams.list()).map(teamOf);
  }

  @Post()
  @ApiOperation({ summary: "Create a team" })
  @ApiResult(201, team)
  @ApiErrors(400, 401, 403, 409)
  async create(@Body({ schema: teamWrite }) body: TeamWrite): Promise<Team> {
    const result = await this.teams.create(body.name.trim());

    if (!result.ok) {
      throw new ConflictException("A team with that name already exists.", {
        errorCode: "conflict",
      });
    }

    return teamOf(result.team);
  }
}
```

- `@ApiResult()` and `@ApiErrors()` are small project decorators (see [3.8](#38-openapi-documentation)). Declare every status the route can answer, because the front end's client gets its error types from the OpenAPI spec.
- Nest answers `201` to `@Post()` and `200` to everything else. Use `@HttpCode()` for any other success status (`204` on a delete).
- For a non-2xx answer, throw one of Nest's HTTP exceptions from the controller with an `errorCode`. Services never throw them (see [3.2](#32-services)).
- Several thin controllers may expose the same domain service at different URLs.

### 3.2. Services

- A service is an `@Injectable()` class in a domain module. From `@nestjs/common` it imports only `Injectable` and `Logger`, so it cannot throw an HTTP exception or touch a request type.
- Domain services return rows or domain types. They never see request or response DTOs.
- Return expected failures as values instead of throwing. A discriminated result (`{ ok: true, team } | { ok: false, reason: "not_found" }`) lets the controller map each case to a status, and TypeScript checks that none is forgotten.
- Data access goes through a repository provider that the service receives in its constructor (see [3.13](#313-database-access)), so a test replaces the database with `overrideProvider()` instead of mocking modules.
- Logic that depends on the request (the session, the client IP) reaches a service as plain arguments from the controller.

```ts
// src/domains/teams/teams.service.ts
import { Injectable } from "@nestjs/common";
import { TeamsRepository } from "./teams.repository.ts";
import type { CreateTeamResult } from "./teams.model.ts";

@Injectable()
export class TeamsService {
  constructor(private readonly repository: TeamsRepository) {}

  async create(name: string): Promise<CreateTeamResult> {
    if (await this.repository.existsByName(name)) {
      return { ok: false, reason: "name_taken" };
    }

    return { ok: true, team: await this.repository.insert({ name }) };
  }
}
```

### 3.3. Models and validation

Register the validation pipe, the response serializer and the exception filter once, in `app.module.ts`:

```ts
// src/app.module.ts
providers: [
  { provide: APP_PIPE, useValue: new StandardSchemaValidationPipe() },
  { provide: APP_INTERCEPTOR, useClass: StandardSchemaSerializerInterceptor },
  { provide: APP_FILTER, useClass: ApiExceptionFilter },
],
```

- The `schema` option on `@Body()`, `@Query()` and `@Param()` only attaches the schema. The global pipe is what validates, and without it every request passes.
- Path and query values arrive as strings. Coerce them in the schema: `@Param("id", { schema: z.coerce.number().int().positive() })`.
- Be strict on your own API: the DTO of a write is a `z.strictObject()`. An unknown property is a caller's mistake, and answering 200 while ignoring it hides the mistake.
- Be permissive on payloads you don't control (webhooks, third-party SDKs): `z.object()` accepts and drops unknown fields. Strict validation there breaks the integration the day the sender adds a field.
- Never return a raw database row. Map it to the response DTO, with camelCase keys and ISO-8601 UTC timestamps. The serializer then runs the response through the route's schema: it drops any field the schema lacks and answers `500` when the response does not match. Keep the mapper next to the DTO:

```ts
// src/api/teams/teams.model.ts
export const teamWrite = z.strictObject({
  name: z.string().min(1).max(80),
});

export type TeamWrite = z.infer<typeof teamWrite>;

export function teamOf(row: TeamRow): Team {
  return { id: row.id, name: row.name, createdAt: row.createdAt.toISOString() };
}
```

### 3.4. Modules and providers

- A module exports only what other modules need. Everything else stays private to it.
- Each module declares its dependencies in `imports`, even if a parent already imports the same module. Nest instantiates a module once, however many times it is imported.
- `@Global()` is for `platform/` modules that nearly everything needs (config, logging, database). A domain module is never global.
- A module that takes options is a dynamic module with `forRoot()` / `forRootAsync()`. Its async factory receives `ConfigService` and never reads `process.env`.
- Guards, pipes, interceptors and filters that apply to the whole app are registered as providers (`APP_GUARD`, `APP_PIPE`, `APP_INTERCEPTOR`, `APP_FILTER`). The `app.useGlobal*()` calls in `main.ts` cannot inject dependencies, and a test cannot override them.
- A request goes through middleware, guards, interceptors, pipes, the handler and the interceptors again; exception filters handle anything thrown on the way. Authorization belongs in a guard, never in a middleware or an interceptor.
- Resources that open connections close them in `onApplicationShutdown()`, and `main.ts` calls `app.enableShutdownHooks()`.

### 3.5. Authentication and authorization

We use [Better-Auth](https://www.better-auth.com/), mounted in Nest with [`@thallesp/nestjs-better-auth`](https://github.com/ThallesP/nestjs-better-auth). The front end uses only Better-Auth's session client.

```ts
// src/main.ts
const app = await NestFactory.create(AppModule, {
  // Better Auth reads the raw body; the auth module re-adds the parsers for the other routes
  bodyParser: false,
});
```

```ts
// src/platform/auth/auth.module.ts
@Module({ imports: [AuthModule.forRoot({ auth })] })
export class PlatformAuthModule {}
```

The module registers a global guard, so every route requires a session unless it says otherwise. Each route states its own rule with a decorator. The role names in this example belong to the project:

```ts
// src/api/articles/articles.controller.ts (schemas and docs left out to keep the example short)
@Controller("api/articles")
export class ArticlesController {
  constructor(private readonly articles: ArticlesService) {}

  // A public route
  @Get()
  @AllowAnonymous()
  async list(): Promise<Article[]> {
    return (await this.articles.listPublished()).map(articleOf);
  }

  // Any signed-in user: the default
  @Get("drafts")
  async drafts(@Session() session: UserSession): Promise<Article[]> {
    return (await this.articles.listDraftsOf(session.user.id)).map(articleOf);
  }

  // Editors and admins; other roles get a 403
  @Post()
  @Roles(["editor", "admin"])
  async create(
    @Session() session: UserSession,
    @Body({ schema: articleWrite }) body: ArticleWrite,
  ): Promise<Article> {
    return articleOf(await this.articles.create(session.user.id, body));
  }

  // Admins only
  @Delete(":id")
  @Roles(["admin"])
  @HttpCode(204)
  async remove(@Param("id", { schema: z.uuid() }) id: string): Promise<void> {
    await this.articles.remove(id);
  }
}
```

- Because routes are protected by default, a route added without a decorator still requires a session.
- `@Roles()` has no notion of "at least": it lists the roles that pass, so name every role allowed.
- Validate the session on the server on every request.
- A resource outside the user's scope answers `404`, so the response does not reveal that it exists. `403` means "you can see it, but your role forbids the action".
- Cookie-authenticated APIs must refuse a `POST` whose body is not JSON (`415`): an HTML form can send one cross-origin without a preflight. Keep CORS closed for every route the browser does not need to call directly.
- Limit the sign-in routes with `@nestjs/throttler`.
- A route that authenticates with a shared secret (an incoming webhook, a call from another service) is `@AllowAnonymous()` and checks the secret itself. Compare it in constant time: hash both values so they have the same length, then use `timingSafeEqual` from `node:crypto`. A `===` comparison takes longer the more leading characters match, and that difference can be measured.

See also our [security guidelines](/guides/security/README.md).

### 3.6. Error handling

One global exception filter gives every error in the API the same shape:

```json
{ "error": { "code": "validation_failed", "message": "name: Too small: expected string to have >=1 characters" } }
```

```ts
// src/platform/error-filter/api-exception.filter.ts
import { type ArgumentsHost, Catch, type ExceptionFilter, HttpException, Logger } from "@nestjs/common";
import { HttpAdapterHost } from "@nestjs/core";
import { apiError, codeOf, messageOf } from "./api-error.ts";

@Catch()
export class ApiExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(ApiExceptionFilter.name);

  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const { httpAdapter } = this.httpAdapterHost;
    const response = host.switchToHttp().getResponse();

    if (exception instanceof HttpException && exception.getStatus() < 500) {
      const body = apiError(codeOf(exception), messageOf(exception));
      httpAdapter.reply(response, body, exception.getStatus());
      return;
    }

    // Anything else is a bug, including a response that fails its schema
    this.logger.error(exception);
    httpAdapter.reply(response, apiError("internal_server_error", "Something went wrong"), 500);
  }
}
```

- `codeOf()` returns the exception's `errorCode`, or a default per status (`400` is `validation_failed`, `401` is `unauthenticated`, `404` is `not_found`) for exceptions Nest throws itself.
- `code` is a stable string for programs and `message` is text for people. Clients branch on `code`, never on `message`.
- Never return stack traces or internal messages to the client. Log the error and answer a generic 500.
- The filter is there for errors nobody planned for. The controller throws the planned ones (not found, conflict) as HTTP exceptions with an `errorCode`.

### 3.7. API conventions

- Every endpoint is a REST resource. A resource does not have to be a database entity: an export or a resolution is a resource too. Use an action verb (`POST /api/issues/:id/resolve`) only when no noun fits. See our [Back-end guidelines](/guides/development/back-end-development-guidelines.md).
- We don't version in the URL, so don't use Nest's URI versioning (`VersioningType.URI`). Version through `Accept`-header content negotiation with a vendor media type (`application/vnd.<app>+json; version=1`). An unknown version answers `406`; plain `application/json` means the current version.
- List endpoints paginate by opaque cursor (keyset, never `OFFSET`): `?limit=&cursor=` returns `{ items, nextCursor }`.
- `PUT` and `DELETE` are idempotent: adding a member twice leaves one membership, and removing a member that is not there succeeds.

### 3.8. OpenAPI documentation

Serve the docs with `@nestjs/swagger`, configured in `platform/openapi/`.

- Request schemas need no extra work: `@nestjs/swagger` reads the `schema` option of `@Body()`, `@Query()` and `@Param()`. This needs Zod 4.2 or later.
- Response schemas have to be declared. Use one project decorator that sets the serializer schema and the documented response together, so the two cannot drift apart:

```ts
// src/platform/openapi/decorators.ts
import { applyDecorators, SerializeOptions } from "@nestjs/common";
import { ApiResponse } from "@nestjs/swagger";
import type { z } from "zod";
import { errorResponse } from "../error-filter/api-error.ts";

export function ApiResult(status: number, schema: z.ZodType, options: { isArray?: boolean } = {}) {
  return applyDecorators(
    SerializeOptions({ schema }),
    ApiResponse({ status, standardSchema: schema, isArray: options.isArray }),
  );
}

export function ApiErrors(...statuses: number[]) {
  return applyDecorators(
    ...statuses.map((status) => ApiResponse({ status, standardSchema: errorResponse })),
  );
}
```

- Each API module has one tag, named like the module and registered with a description in the `DocumentBuilder`.
- Add a `description` to `@ApiOperation()` when the summary alone does not explain the behaviour (uniqueness rules, idempotency, side effects).
- To keep a route out of the public docs, use `@ApiExcludeEndpoint()`. Leaving the decorators off only produces an undocumented route.
- Add a test that walks the generated spec and fails on any operation without tags or a summary. Don't weaken it to make an undocumented route pass.
- `SwaggerModule.setup()` serves the UI and the JSON to anyone, because guards do not run for those routes. Mount it only outside production, or behind the platform's own access control.

### 3.9. API clients

Front ends consume the API with a client generated from the OpenAPI spec, in a monorepo and in separate repositories alike. The spec is a contract that every consumer can read: our front ends, a mobile app, a client's team. The guides in the [Frontend & mobile](/guides/navigation/frontend-and-mobile.md) section say which generator to use and where the client lives.

- The spec has to be complete: every route documented, with a response schema for every status it can answer (see [3.8](#38-openapi-documentation)). Anything missing from the spec is missing from the client.
- Nobody edits the generated client by hand. To change it, change the API's schemas and regenerate.
- Produce the spec with a script that creates the app without listening. The script lives in `src/scripts/` and runs from the build (`nest build && node dist/scripts/openapi.js`), because Node cannot run a TypeScript file that contains decorators. In a monorepo the front end generates from that file; in separate repositories, publish it as a build artifact.
- Regenerate in CI and fail the build when the generated code differs from what is committed. A stale client still compiles, so no other check catches it.

```ts
// src/scripts/openapi.ts
import { writeFile } from "node:fs/promises";
import { NestFactory } from "@nestjs/core";
import { SwaggerModule } from "@nestjs/swagger";
import { AppModule } from "../app.module.ts";
import { documentConfig } from "../platform/openapi/document.ts";

const app = await NestFactory.create(AppModule, { logger: false });
const document = SwaggerModule.createDocument(app, documentConfig);

await writeFile("openapi.json", JSON.stringify(document, null, 2));
await app.close();
```

### 3.10. Background jobs

These rules apply to both job libraries:

- Every worker is idempotent, because a job can be retried or delivered twice. Check the state before acting, or make the repeated write a no-op.
- Payloads carry identifiers (`issueId`), never entity snapshots. The worker reads the current state through the domain.
- The worker is a thin adapter, like a controller: it validates the payload against a Zod schema, delegates to a workflow or domain service, and logs the outcome. The side effect (a webhook call, a deletion) lives in the service, where callers can see it.
- Throw from the worker to hand the job back to the retry policy. Swallowing the error marks a failed job as done.
- Use one queue per job kind. Don't share a catch-all queue. Queue names and payload schemas live with the owning domain.
- Only `platform/jobs/` and `queues/` import the job library. Domains enqueue through a provider they receive in the constructor, so the library can change without touching them.
- Keep the handler logic in a method a test can call without the queue.
- When a front end caches content that the API owns, the API tells it when that content changes. Enqueue a job for the change and let the worker call the front end's revalidation webhook, with the token read through `ConfigService`. A failed call is then retried, and visitors don't keep getting the old page.
- Call `app.enableShutdownHooks()` so `SIGTERM` waits for the running jobs before the process exits.
- `@nestjs/schedule` runs its crons in every instance. Recurring work that must run once, however many instances are up, uses the job library's scheduler.

#### 3.10.1. Choosing a job library

Choose by the infrastructure the project already has:

| | [pg-boss](https://github.com/timgit/pg-boss) | [BullMQ](https://docs.bullmq.io/) |
|---|---|---|
| Backed by | PostgreSQL | Redis |
| Extra infrastructure | None | A Redis instance that must never evict keys |
| Enqueue inside the database transaction | Yes | No |
| Throughput | Enough for most products | High |
| Rate limiting, job flows, dashboards | Basic or missing | Built in |
| Nest integration | A provider of our own | `@nestjs/bullmq`, maintained by Nest |

- Use BullMQ when the project already runs Redis, or needs high volume, rate limiting or job flows.
- Use pg-boss when the project only has PostgreSQL and a modest volume of jobs. That leaves one fewer service to run, and a job is committed together with the data it refers to.
- Don't add Redis only to run a few low-volume jobs.

#### 3.10.2. pg-boss

pg-boss has no Nest module. Wrap it in one provider in `platform/jobs/` that starts it in `onModuleInit()` and stops it in `onApplicationShutdown()`.

- Jobs live in the application database, so pg-boss needs no connection settings of its own.
- Enqueue inside the same transaction as the write that causes the job. Either both are committed or neither is, so a rolled-back row leaves no job behind and a committed row always has its job.
- `send()` only joins the transaction when it receives it: pass the Drizzle transaction through `fromDrizzle(tx, sql)` as the `db` option of the call. Without it the job is written on pg-boss's own connection and survives a rollback.
- Workers run in the API process until their load justifies a process of their own.
- Recurring work uses `schedule()`, not a system cron.
- pg-boss polls the database. Don't use it for thousands of jobs per second or for sub-second scheduling.

```ts
// src/platform/jobs/jobs.service.ts
import { Injectable, type OnApplicationShutdown, type OnModuleInit } from "@nestjs/common";
import { sql } from "drizzle-orm";
import { fromDrizzle, PgBoss } from "pg-boss";
import type { Transaction } from "../database/database.model.ts";

@Injectable()
export class JobsService implements OnModuleInit, OnApplicationShutdown {
  constructor(private readonly boss: PgBoss) {}

  async onModuleInit(): Promise<void> {
    await this.boss.start();
  }

  async onApplicationShutdown(): Promise<void> {
    await this.boss.stop();
  }

  // Domains call this inside their transaction, so they never import pg-boss
  enqueueIn(tx: Transaction, queue: string, payload: object): Promise<string | null> {
    return this.boss.send(queue, payload, { db: fromDrizzle(tx, sql) });
  }
}
```

#### 3.10.3. BullMQ

BullMQ uses `@nestjs/bullmq`. `BullModule.forRootAsync()` lives in `platform/jobs/` and takes the connection from `ConfigService`, with one `registerQueue()` per job kind.

- A processor extends `WorkerHost` and implements `process()`. BullMQ has no `@Process("name")`, and with one queue per job kind there is nothing to switch on.
- Run the workers in their own process. `src/worker.ts` calls `NestFactory.createApplicationContext(WorkerModule)`, which builds the same domains without an HTTP server. A busy queue then does not slow down the API, and each side scales separately.
- Pass connection options (`host`, `port`) instead of a client instance, so BullMQ creates and configures every connection it needs.
- Redis must not evict keys: set `maxmemory-policy noeviction`. An evicted key is a lost job, so jobs and cache never share a Redis instance.
- Limit what Redis keeps with `removeOnComplete` and `removeOnFail` in the queue defaults.
- Set `attempts` and an exponential `backoff` in the queue defaults. Throw `UnrecoverableError` when a retry cannot help.
- Use `jobId` to deduplicate an enqueue that may be repeated.
- Recurring work uses job schedulers (`upsertJobScheduler`), not a system cron.
- BullMQ cannot enqueue inside a database transaction. Enqueue after the transaction commits, never inside it. A job that must not be lost needs an outbox table, or a handler that tolerates a row that is not there.
- Redis runs in Docker Compose locally, as the [meta tools guide](/guides/development/meta-tools-guide.md#docker-local-services) describes.

```ts
// src/queues/dispatch-alert/dispatch-alert.processor.ts
import { Processor, WorkerHost } from "@nestjs/bullmq";
import { Logger } from "@nestjs/common";
import type { Job } from "bullmq";
import { alertSignal, DISPATCH_ALERT_QUEUE } from "../../domains/alerts/alerts.model.ts";
import { DispatchAlertWorkflow } from "../../workflows/dispatch-alert/dispatch-alert.workflow.ts";

@Processor(DISPATCH_ALERT_QUEUE, { concurrency: 5 })
export class DispatchAlertProcessor extends WorkerHost {
  private readonly logger = new Logger(DispatchAlertProcessor.name);

  constructor(private readonly workflow: DispatchAlertWorkflow) {
    super();
  }

  async process(job: Job): Promise<void> {
    const signal = alertSignal.safeParse(job.data);

    if (!signal.success) {
      this.logger.error({ jobId: job.id }, "Discarding a dispatch-alert job with an invalid payload");
      return;
    }

    await this.workflow.run(signal.data);
  }
}
```

### 3.11. Logging

- The app has one logger: [pino](https://getpino.io/) through [nestjs-pino](https://github.com/iamolegga/nestjs-pino), configured once in `platform/log/`. Never call `console.log`.
- Pass `bufferLogs: true` to `NestFactory.create()` and call `app.useLogger(app.get(Logger))`, so the framework's own boot messages go through pino too.
- Classes log through Nest's `Logger` (`new Logger(TeamsService.name)`), which nestjs-pino backs, so domains never import the logging library.
- Pass structured data first and the message second: `this.logger.error({ jobId }, "Job failed")`. With the arguments the other way round, pino drops the object and logs only the message.
- The request log records method, path, status and duration. It never records headers, bodies or query strings.
- Log the fields you chose (`{ userId, action }`), never a whole object. Configure redaction paths at startup as the [sensitive data logging guide](/guides/security/sensitive-data-logging.md#pino-in-nestjs) shows, and add new sensitive field names in the same change that introduces them.
- Routes polled by probes (health checks) log only failures.

### 3.12. Testing

- Tests use Vitest, as `nest new` configures it. Unit tests are named `*.spec.ts` and live next to the code; HTTP tests that boot the whole app are named `*.e2e-spec.ts` and live in `test/`. These are Nest's conventions, and its generators produce files with those names. Browser end-to-end tests belong to the front end (see [Frontend & mobile](/guides/navigation/frontend-and-mobile.md)).
- Run them through the standard `test` and `e2e` tasks of the [meta tools guide](/guides/development/meta-tools-guide.md#standard-task-names).
- Test a service without HTTP: build it with `Test.createTestingModule()` and a stub repository.
- Test a controller over HTTP with [supertest](https://github.com/forwardemail/supertest), the client the Nest testing docs use, against `app.getHttpServer()`, which opens no port.
- Import the real `AppModule`. The test then runs the real pipe, serializer, guard and exception filter, and asserts on the status codes and bodies a client would get.
- Replace the domain's dependencies with `overrideProvider()` instead of mocking modules.

```ts
// test/teams.e2e-spec.ts
import type { INestApplication } from "@nestjs/common";
import { Test } from "@nestjs/testing";
import request from "supertest";
import { afterAll, beforeAll, describe, expect, it } from "vitest";
import { AppModule } from "../src/app.module.ts";
import { TeamsRepository } from "../src/domains/teams/teams.repository.ts";

describe("GET /api/teams", () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
      .overrideProvider(TeamsRepository)
      .useValue(stubTeamsRepository())
      .compile();

    app = moduleRef.createNestApplication({ bodyParser: false });
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it("answers 401 when nobody is signed in", async () => {
    const response = await request(app.getHttpServer()).get("/api/teams");

    expect(response.status).toBe(401);
    expect(response.body.error.code).toBe("unauthenticated");
  });
});
```

See also our [Testing guidelines](/guides/development/testing-guidelines.md).

### 3.13. Database access

We use [Drizzle ORM](https://orm.drizzle.team/) on PostgreSQL through `@nestjs/drizzle`, the module Nest maintains. It creates the database client, makes it injectable and closes the connection pool when the app shuts down.

```ts
// src/platform/database/database.module.ts
import { Module } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";
import { DrizzleModule } from "@nestjs/drizzle";
import { drizzle } from "drizzle-orm/node-postgres";
import type { Config } from "../config/config.model.ts";

@Module({
  imports: [
    DrizzleModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService<Config, true>) => ({
        drizzle,
        connection: config.get("DATABASE_URL", { infer: true }),
      }),
    }),
  ],
})
export class DatabaseModule {}
```

```ts
// src/domains/teams/teams.repository.ts
import { Injectable } from "@nestjs/common";
import { InjectDrizzle } from "@nestjs/drizzle";
import { eq } from "drizzle-orm";
import type { Database } from "../../platform/database/database.model.ts";
import { teams } from "../../platform/database/schema.ts";

@Injectable()
export class TeamsRepository {
  constructor(@InjectDrizzle() private readonly db: Database) {}

  async existsByName(name: string): Promise<boolean> {
    const rows = await this.db.select({ id: teams.id }).from(teams).where(eq(teams.name, name)).limit(1);

    return rows.length > 0;
  }
}
```

- Only repositories inject the database. Anything else that needs data (a service, a controller, a processor) asks a repository.
- A repository belongs to one domain and returns rows or domain types, never DTOs.
- The module creates the Drizzle client and closes the pool, so don't write a provider for the client or close the pool by hand. `app.enableShutdownHooks()` makes that happen on `SIGTERM` too.
- The `Database` and `Transaction` types are declared once, in `platform/database/`, from the driver's own types.
- An operation that must be atomic runs inside `db.transaction()`, and every query in it uses the transaction it receives, not `this.db`.
- Migrations use Drizzle Kit (`drizzle-kit generate`, `drizzle-kit migrate`), run through the standard tasks of the [meta tools guide](/guides/development/meta-tools-guide.md#standard-task-names). The app never migrates at boot.
- Pin `@nestjs/drizzle` to an exact version. The package is still at 0.0.x and its API can change.

## 4. Libraries

### 4.1. Recommended libraries

- Runtime: [Node.js](https://nodejs.org/) LTS
- Package manager: [Bun](https://bun.sh/)
- Framework: [NestJS](https://nestjs.com/) 12 on the Express adapter
- Validation: [Zod](https://zod.dev/) 4.2 or later, through Nest's Standard Schema support
- Configuration: `@nestjs/config`
- OpenAPI: `@nestjs/swagger`
- Health checks: `@nestjs/terminus`
- API client for front ends: generated from the OpenAPI spec (see [Frontend & mobile](/guides/navigation/frontend-and-mobile.md))
- Database: [PostgreSQL](https://www.postgresql.org/) with [Drizzle ORM](https://orm.drizzle.team/), through `@nestjs/drizzle`
- Authentication: [Better-Auth](https://www.better-auth.com/) with [`@thallesp/nestjs-better-auth`](https://github.com/ThallesP/nestjs-better-auth)
- Rate limiting: `@nestjs/throttler`
- Background jobs: [BullMQ](https://docs.bullmq.io/) with `@nestjs/bullmq` when the project has Redis, [pg-boss](https://github.com/timgit/pg-boss) on PostgreSQL when it does not (see [3.10.1](#3101-choosing-a-job-library))
- Scheduled tasks: `@nestjs/schedule`
- Logging: [pino](https://getpino.io/) with [nestjs-pino](https://github.com/iamolegga/nestjs-pino)
- Testing: `@nestjs/testing` with [Vitest](https://vitest.dev/) and [supertest](https://github.com/forwardemail/supertest)
- Lint and format: [oxlint](https://oxc.rs/docs/guide/usage/linter) and [Prettier](https://prettier.io/), as `nest new` installs them
- Tooling: mise, lefthook, dekit and Docker Compose as in the [meta tools guide](/guides/development/meta-tools-guide.md)

### 4.2. Libraries to avoid

- `class-validator` and `class-transformer`: they describe every DTO a second time, as decorators that the types cannot check. Zod schemas replace both.
- ESLint and its plugins: `nest new` generates oxlint and Prettier, and we keep them (see [1.11](#111-lint-with-oxlint-format-with-prettier)).
- [nestjs-zod](https://github.com/BenLorantfy/nestjs-zod): NestJS 12 covers validation, serialization and OpenAPI for Zod schemas natively. Version 5.6 does not declare NestJS 12 as a supported peer.
- `@nestjs/bull`: it is in maintenance mode. Use `@nestjs/bullmq`.
- Joi: `@nestjs/config` validates with the same Zod we already use.
- `@nestjs/passport` on new projects: Better-Auth covers sessions, providers and roles.
- Community modules for something Nest already ships (see [1.12](#112-use-what-nest-ships-before-adding-a-library)), and any module that has not declared NestJS 12 support. When the need is small, write a provider of your own.

## 5. Learning resources

- NestJS docs: https://docs.nestjs.com/ (start with modules, providers and the request lifecycle)
- NestJS 12 migration guide: https://docs.nestjs.com/migration-guide
- Standard Schema: https://standardschema.dev/
- Zod docs: https://zod.dev/
- Vitest docs: https://vitest.dev/
