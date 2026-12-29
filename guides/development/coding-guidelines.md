# Coding guidelines

AI agents write most of our code, but we remain responsible for every line that we ship. These guidelines set the baseline for all our code, whether you or an AI agent wrote it. Use them to guide your agent and to review its output. See our [AI Augmented Development guide](/guides/development/ai-augmented-development.md) for how we work with AI agents.

Focus on code readability. Code should tell a story. Code should be easy for anyone to understand and reason about.

## Scope and precedence

These guidelines apply by default to every language and framework we use. When a language or framework guide says something different, follow that guide. For example, by default we [keep code close to where it is used](#id-1.1.13-keep-code-close-to-where-it-is-used), but in Nuxt projects we follow the [Vue guidelines](/guides/development/vue-guidelines.md#21-nuxt-project-structure) and use Nuxt's standard folders.

If the specific guide says nothing about a topic, the rule here applies.

Specific guides: [TypeScript](/guides/typescript-guidelines.md), [React](/guides/development/react-guidelines.md), [React Native](/guides/development/react-native-guidelines.md), [Vue](/guides/development/vue-guidelines.md), [CSS](/guides/development/css-guidelines.md), [Back-end](/guides/development/back-end-development-guidelines.md), [Ruby & Rails](/guides/development/ruby-guidelines.md) and [Elysia](/guides/development/elysia-guidelines.md).

## Project tooling

Our [meta tools](/guides/development/meta-tools-guide.md) are a core part of every application, whatever its language or framework. Anyone should be able to get any project running with the same three commands:

```bash
mise install    # language runtimes and CLI tools, pinned by the project
mise run setup  # .env, dependencies, database, migrations, seeds
mise run dev    # every development process, one task each
```

In development, people and AI agents run the project's [mise tasks](/guides/development/meta-tools-guide.md#tasks), not the commands behind them.

Set up these tools when you create the project:

- mise installs the right versions, loads the environment variables and runs the project's tasks.
- Docker Compose runs the local services, such as PostgreSQL or Redis.
- lefthook runs the checks before each commit.
- dekit starts the development processes. An application with a single process and no local services doesn't need it.

Pin the exact version of languages and tools in the repository, so everyone works with the same one. See [Tool versions](/guides/development/meta-tools-guide.md#tool-versions) in our meta tools guide.

Some clients have their own tooling. Suggest ours, and use theirs if they can't change it.

## Table of contents

- [1. Do's and Don'ts](#id-1.-dos-and-donts)
  - [1.1 Do's](#id-1.1-dos)
    - [1.1.1 Keep code simple and small](#id-1.1.1-keep-code-simple-and-small)
    - [1.1.2 Naming is key](#id-1.1.2-naming-is-key)
    - [1.1.3 Remove unused code](#id-1.1.3-remove-unused-code)
    - [1.1.4 Write meaningful code comments](#id-1.1.4-write-meaningful-code-comments)
    - [1.1.5 Extract code when you can name it](#id-1.1.5-extract-code-when-you-can-name-it)
    - [1.1.6 Pass only the data that is needed](#id-1.1.6-pass-only-the-data-that-is-needed)
    - [1.1.7 Define each thing once](#id-1.1.7-define-each-thing-once)
    - [1.1.8 Refactor only when needed, and separately](#id-1.1.8-refactor-only-when-needed-and-separately)
    - [1.1.9 Follow the conventions of the language and framework](#id-1.1.9-follow-the-conventions-of-the-language-and-framework)
    - [1.1.10 Let tools decide the code style](#id-1.1.10-let-tools-decide-the-code-style)
    - [1.1.11 Use one approach for each problem](#id-1.1.11-use-one-approach-for-each-problem)
    - [1.1.12 Read the documentation of the version you use](#id-1.1.12-read-the-documentation-of-the-version-you-use)
    - [1.1.13 Keep code close to where it is used](#id-1.1.13-keep-code-close-to-where-it-is-used)
    - [1.1.14 Organize folders so code is easy to find](#id-1.1.14-organize-folders-so-code-is-easy-to-find)
    - [1.1.15 Keep business logic out of the entry points](#id-1.1.15-keep-business-logic-out-of-the-entry-points)
    - [1.1.16 Make side effects explicit](#id-1.1.16-make-side-effects-explicit)
    - [1.1.17 Isolate external services](#id-1.1.17-isolate-external-services)
    - [1.1.18 Generate code from its source, and don't edit it](#id-1.1.18-generate-code-from-its-source-and-dont-edit-it)
    - [1.1.19 Read configuration in one place](#id-1.1.19-read-configuration-in-one-place)
    - [1.1.20 Use i18n from the start](#id-1.1.20-use-i18n-from-the-start)
    - [1.1.21 Validate data where it enters the application](#id-1.1.21-validate-data-where-it-enters-the-application)
    - [1.1.22 Check permissions on the server](#id-1.1.22-check-permissions-on-the-server)
    - [1.1.23 Limit the data you load](#id-1.1.23-limit-the-data-you-load)
    - [1.1.24 Make background jobs safe to repeat](#id-1.1.24-make-background-jobs-safe-to-repeat)
    - [1.1.25 Test the behavior you add or change](#id-1.1.25-test-the-behavior-you-add-or-change)
  - [1.2 Don'ts](#id-1.2-donts)
    - [1.2.1 Premature optimization](#id-1.2.1-premature-optimization)
    - [1.2.2 Unnecessary dependencies](#id-1.2.2-unnecessary-dependencies)
    - [1.2.3 Don't make typos](#id-1.2.3-dont-make-typos)
    - [1.2.4 Don't hide errors](#id-1.2.4-dont-hide-errors)
    - [1.2.5 Don't expose secrets or personal data](#id-1.2.5-dont-expose-secrets-or-personal-data)
    - [1.2.6 Don't mix data from different users](#id-1.2.6-dont-mix-data-from-different-users)

## 1. Do's and Don'ts

### 1.1 Do's

#### 1.1.1 Keep code simple and small

Code should be simple and easy to understand. Use good names for variables and methods. Keep methods short and classes small. Code should be properly organized for this purpose. Sometimes we can think of some design patterns that could be applied or some (complex) abstractions, but these can lead to over-engineering. Your code has a purpose, focus on that. Let the patterns, the abstractions and the complexity come to you instead of driving you.

The less code, the better. The fewer code changes, the better. As we like to build one thing at a time, we should also build it as simple and focused as possible. Less code is easier to understand, and fewer code changes make it much more accessible for you and for our colleagues as reviewers.

[Keep it simple, stupid](https://en.wikipedia.org/wiki/KISS_principle).

#### 1.1.2 Naming is key

Pay special attention to class, method and variable names. Use long and descriptive names for both functions/methods and variables. Avoid single-letter names, except in conventional idioms such as loop indexes (`i`) or exception variables (`e`). Remember you are writing code for others and for yourself, so make it the best. Push to give the readers a good time.

Name values as well: replace an unexplained number or color with a constant or a design token.

Naming is key!

#### 1.1.3 Remove unused code

When we stop using a feature or part of it, we should remove that code and any code that becomes unused as a consequence, in the same pull request. Remember, we don't want "dead" code around. It will give you a hard time later when you need to understand it again.

If you find unrelated dead code or legacy code, don't remove it in the same pull request. Create a Linear issue and do the cleanup in a separate pull request.

Don't comment out code to remove it, just delete it. We have Git for god's sake. We can always check a previous commit to find the deleted code.

#### 1.1.4 Write meaningful code comments

Code should explain itself. Before writing a comment, try to make it unnecessary: use a better name, [extract the code](#id-1.1.5-extract-code-when-you-can-name-it) or simplify it.

Don't comment on the WHAT of a piece of code, only on the WHY, and only if necessary. Comments should exist if you believe that the solution you've chosen might need extra context to be understood, such as a business constraint, a workaround for a bug in a library or a decision that looks wrong at first sight. Always focus on the WHY instead of the WHAT, as the WHAT is already there: it is our code.

AI agents often add comments that only repeat the WHAT. They also add comments that describe the history of the development session, for example:

```ruby
# Simplified this per your feedback, removed the retry logic we added earlier
```

This history is not a WHY that helps the reader. It belongs in the commit message or the pull request description, not in the code. Look for these comments and remove them. See our [AI guidelines](/guides/ai-guidelines.md#remove-ai-generated-code-comments-that-add-no-value).

Avoid comments with TODOs. If you think that something should be done, create an issue for it. Maybe it will be done right after, or maybe some weeks after. Let that decision be where it belongs: in your project management tool. Your code is not the place to leave task descriptions or memos.

#### 1.1.5 Extract code when you can name it

Extract a piece of code into its own function, component, class or service when you can answer yes to both questions:

1. Can you name what it does? The name should describe the result, without "and" and without listing the steps. `calculate_invoice_total` is a good name. `validate_and_save_user` describes two things, and `process_data` doesn't say anything.
2. Do we gain something by separating it? At least one of these should be true:
   - It has its own state, dependencies or side effects.
   - It has details that you don't need to know to understand the code around it.
   - It has enough logic to deserve its own tests.
   - The same rule is needed in another place (see [1.1.7](#id-1.1.7-define-each-thing-once)).

If you can't find a good name, the piece probably has the wrong boundaries. Leave the code where it is until you see them clearly.

Length tells you when to ask these questions. Review any function over 30 lines and any component or class over 150. If the code is long but does a single thing and reads well from top to bottom, leave it as it is. Short code can also be worth extracting: a condition of two lines that represents a business rule deserves a name.

After extracting it, check that you can understand the original code without opening the new piece. If you need to read both at the same time, or you have to pass it many parameters, put them back together.

```ruby
# Before: the reader has to work out what the condition means
refund(order) if order.paid? && order.shipped_at.nil? && order.paid_at >= 14.days.ago

# After: the rule has a name and its own tests
refund(order) if order.refundable?
```

#### 1.1.6 Pass only the data that is needed

Give a function or component the values it uses, not the whole request, context or a large object that contains them. Its signature then shows what it depends on, and we can test it and reuse it without building the rest.

```ts
// Before: the service depends on the framework and hides what it needs
createTeam(context);

// After: the call shows that it only needs a name
createTeam(body.name);
```

If it uses most of an object, pass the object: `<UserCard user={user} />` is better than ten separate props.

#### 1.1.7 Define each thing once

Each business rule, type, schema or constant should have a single definition. Derive the rest from it. When the same rule lives in two places, sooner or later someone changes only one of them. The same applies to state: calculate a value from its source instead of keeping a copy that you have to synchronize.

Two pieces of code that look alike but change for different reasons can stay separate, because a wrong abstraction is harder to undo than some repetition. Repetition is also fine in tests, see our [testing guidelines](/guides/development/testing-guidelines.md).

#### 1.1.8 Refactor only when needed, and separately

Wait until something is painful to change or understand. Remember that we should keep it small and simple. Refactoring without a purpose can lead to complexity, unnecessary abstractions and miscommunication about what you are trying to achieve.

Don't build new features and refactor at the same time unless that feature demands it. Focus on your current code and use code refactoring as a tool to achieve our goal. Refactoring an unrelated part of the code that has nothing to do with that feature will not bring any value to you, to the reviewer or to your codebase.

#### 1.1.9 Follow the conventions of the language and framework

Write idiomatic code and use the project structure that the framework expects. Anyone who knows the framework can then find their way around the project, and we don't spend time working against its conventions.

Create new projects with the official generator, such as `create-next-app` or `rails new`, and keep the structure it creates. The React, React Native and Vue guides say which generator and options to use.

#### 1.1.10 Let tools decide the code style

The project's linter and formatter define the code style. Run them before every commit with [Git hooks](/guides/development/meta-tools-guide.md#lefthook-git-hooks). If you need to disable a rule, do it for the smallest possible piece of code and explain why in a comment.

#### 1.1.11 Use one approach for each problem

Use a single formatter, a single state management library and so on in each project. With two, everyone has to decide which one to use every time.

If the project already has an approach, follow it, even if you would choose a different one today. If you want to replace it, plan a dedicated migration. Don't introduce the new one little by little as part of other features. The exception is a small, self-contained piece, such as a legacy component: you can migrate it when you have to change it anyway.

#### 1.1.12 Read the documentation of the version you use

Frameworks change between major versions, and many tutorials and AI answers still show the old way. Check the version installed in the project and read its documentation before using an API you don't know well. Tell your AI agent which version the project uses.

#### 1.1.13 Keep code close to where it is used

Start by placing code next to the only place that uses it. When a second place needs it, move it to the **nearest common ancestor**: the closest folder that contains every place that uses it. Don't share code "just in case": once it is in a shared folder, it is harder to change or delete.

Keep tests next to the code they test, so they are easy to find and we move both together.

If the framework has a fixed place for each kind of file, use that place (see [1.1.9](#id-1.1.9-follow-the-conventions-of-the-language-and-framework)).

#### 1.1.14 Organize folders so code is easy to find

Pages and API routes go in folders that mirror their URLs: `/teams/:id/members` lives in `teams/[id]/members`, or the equivalent in your framework. Anyone who knows the URL can then find the code. GraphQL has a single URL, so group its schema and resolvers by domain instead. Mirror the URLs only in the entry points. Organize business logic by domain, because several URLs can use the same logic.

#### 1.1.15 Keep business logic out of the entry points

Controllers, route files, job workers and pages should be thin: they read the input, call the code that does the work and return the result. If the business logic doesn't depend on the framework, we can test it on its own and call it from another entry point.

Don't add a layer that only forwards calls. If the framework solves a simple case directly, use it (see [1.1.1](#id-1.1.1-keep-code-simple-and-small)).

#### 1.1.16 Make side effects explicit

Sending an email, calling an external API or enqueuing a job should be visible in the code that triggers it. Don't hide side effects in persistence callbacks, or in functions whose name suggests that they only read or calculate something.

#### 1.1.17 Isolate external services

Put the code that talks to each external service or SDK in its own module, and expose only the functions that the application needs. The rest of the code uses that module and never the service directly. We then configure the service only once and can replace it easily in tests. Changing provider also means changing a single module.

#### 1.1.18 Generate code from its source, and don't edit it

Generate as much code as possible. If a tool can derive it from something that already exists, such as an API specification or a GraphQL schema, don't write it by hand. Handwritten types stop matching the API when it changes, and nobody notices until something fails.

In TypeScript projects we use:

- [Hey API](https://heyapi.dev/) to generate the client and types from an OpenAPI specification.
- [GraphQL Code Generator](https://the-guild.dev/graphql/codegen) to generate the types and operations from a GraphQL schema.

Make the generator a [task of the project](/guides/development/meta-tools-guide.md#tasks), so anyone can run it again.

Never edit generated files: they are overwritten the next time the generator runs, and your changes are lost. Change the source (the schema, the specification or the generator configuration) and generate them again.

Components that a tool copies into the project for us to adapt, such as those from shadcn/ui, are our code and can be edited.

#### 1.1.19 Read configuration in one place

Read and validate all the environment variables when the application starts, and use the resulting values everywhere else. If a variable is missing, the application should refuse to start and say which one. Otherwise we find out later, from a strange error in the middle of a request.

Document every variable in a `.env.example` file, without real secrets. See our [meta tools guide](/guides/development/meta-tools-guide.md#environment) for how to load the variables in development.

#### 1.1.20 Use i18n from the start

Put every user-facing text in the translation files, even if the application has a single language. Extracting them once the application is finished is much more work.

#### 1.1.21 Validate data where it enters the application

Don't trust data that comes from outside: user input, API responses, webhooks, job payloads or environment variables. Validate it as soon as it enters and handle missing values there too. The rest of the code can then rely on that data without repeating the same checks in every function.

#### 1.1.22 Check permissions on the server

Treat every endpoint as public, because anyone can call it directly. In every request, check on the server who the user is and what they can do, even if the interface already hides the button. See our [security guidelines](/guides/security/README.md).

#### 1.1.23 Limit the data you load

Never load a list without a limit: a single query that returns too much data can take down the whole application. Paginate the lists that you show or return from an API. If you need to process many records, do it in batches and outside the web request.

Avoid N+1 queries: load the related records together instead of running one query for each record in a list. Check the logs during development to find them.

Filter using SQL as much as possible (but keep a balance to avoid over-complicating the code).

#### 1.1.24 Make background jobs safe to repeat

Job queues and webhooks can deliver the same message more than once. Running the same job twice should have the same result as running it once. Send only the identifiers of the records, so the job reads the current data when it runs.

#### 1.1.25 Test the behavior you add or change

Include the tests in the same pull request as the code. When you fix a bug, add a test that fails without the fix. Run the tests with `mise run test`, one of the [standard tasks](/guides/development/meta-tools-guide.md#standard-task-names) that every project has. See our [testing guidelines](/guides/development/testing-guidelines.md) for what to test and how.

### 1.2 Don'ts

#### 1.2.1 Premature optimization

In general, don't do premature optimization, but always keep in mind that there are some basic techniques that can have a big impact, such as [avoiding N+1 queries](#id-1.1.23-limit-the-data-you-load). There are problems that can be avoided at first, but don't go too deep blindly if there isn't any reason to.

#### 1.2.2 Unnecessary dependencies

Before adding a 3rd party library or a dependency, think carefully about whether it's really necessary and about the compromises you are making. We don't want to reinvent the wheel, but sometimes it could be better to build what we need instead of depending on a library that does that and much more.

When adding a new library to an application, make sure:

- It's well maintained (check when the last commit was made and the number of open issues).
- It's not unnecessarily big and does not introduce a lot of extra dependencies under the hood.
- The license fits within the policy used in the application. Some projects only allow libraries with the MIT license, for example. Before adding a library with a more restrictive license, check with the team.

#### 1.2.3 Don't make typos

Be careful with your typing. Class, method and variable names, code comments, literal strings, page copy and documentation should be free of typos.

Let your editor help you by installing a spell checker. Check [this plugin](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) if you are using Visual Studio Code. Remember, checking typos is part of code reviews.

#### 1.2.4 Don't hide errors

Don't catch an error only to ignore it. Catch it where you can do something about it, such as retrying or telling the user. Otherwise, let it reach the global error handler, which reports it.

Expected outcomes, such as a record that doesn't exist or a form with invalid data, are part of the normal flow. Handle them explicitly.

Never show stack traces or internal messages to the user.

#### 1.2.5 Don't expose secrets or personal data

Never commit passwords, API keys or tokens, and never send them to the browser or include them in a mobile app. If a secret reaches the repository, revoke it and create a new one, because it stays in the Git history even if you delete it.

Keep secrets and personal data out of the logs as well. See our guide about [sensitive data in logs](/guides/security/sensitive-data-logging.md).

#### 1.2.6 Don't mix data from different users

Anything that several requests share, such as a cache or a global variable on the server, must not contain data that depends on the user's session, or one user can end up seeing another user's data.

If you need to cache data for each user, include everything that changes the result in the cache key, such as the user, the company or the language. Clear that data from the device when the user logs out.
