# Project types

## Before the project: sales

We don’t take every project. Bad matches include: People who want to pay with equity, companies unlikely to understand our working methods, unreasonable and/or arbitrary deadlines, companies competing with our existing customers and so on.

Our sales workflow is mostly executed by Àlex and complemented by someone from the tech team doing the estimates for the quote (usually Xavi and/or Jordi).

## How we build: AI-augmented development

Every engineer at MarsBased works with [Claude Code](https://claude.ai/download), and AI writes most of the code in our projects. That changes how our engineers spend their time, not who is responsible for the result. Engineers decide what to build and how, review everything that gets written, and own the quality of what we deliver.

We use Claude Code from the start of a task to the end: exploring the codebase, writing the code and the tests, and fixing what comes up in review. For larger or less clear changes, we plan the approach first and agree on it before building. Whatever the size of the task, an engineer reviews the result and checks it against the requirements.

Writing the code is no longer the slow part, so most of our time now goes into understanding the problem, choosing the right architecture, testing and reviewing. The quality of what AI produces depends on what we give it: issues with clear acceptance criteria, a defined data model, a well-structured design system and good project instructions. Getting those right is part of the job.

What this means for a project:

* **Same quality bar.** Every change still goes through code review, automated tests, linters and QA. Our reviews focus on functionality, architecture, best practices and duplication. AI-generated code isn't automatically good code, and reviewing it properly takes real time.
* **You pay for judgment, not keystrokes.** What we bring to a project is our engineers' judgment and our accountability for the result, not the hours spent typing code.
* **Cheaper iterations.** Trying an approach, throwing it away and trying another takes far less effort than it used to, so we can explore options with the client before committing to one.
* **Client code and data stay protected.** Claude Code runs sandboxed on our machines, and hooks stop it from reading secrets and credential files. It follows the same security policies as the rest of our work.

The details are in our [AI Augmented Development guide](/guides/development/ai-augmented-development.md) and our [AI guidelines](/guides/ai-guidelines.md).

## End-to-end development

We like to work on all the phases in the product lifecycle: from the conception of the idea to the maintenance. We are a one-stop shop.

However, in some cases we're hired to jump directly into the phase of development, to complement an existing team. In that case, we adapt to the team's conventions and tools.

When we run the whole project, we do it as follows.

First, we design and conceive the idea together with the customer, defining the user experience (UX) and the key screens. We build a clickable prototype with Claude Code, in the same stack we'll use for the product, and deploy it so the client can try it in a real browser. Because AI makes changes cheap, we can go through several rounds of feedback in a short time.

Once the client approves the prototype, we start the development. We can’t start the development otherwise, and we only develop what has been defined in the definition document or what exists in the prototype.

As with the prototype, we normally work on a test environment, shared with the customer with a public URL and protected with a username/password, so that they can validate the results in real time, show it to investors, etc.

We work with the main cloud providers (AWS, Google Cloud Platform and Microsoft Azure) as well as simpler platforms such as DigitalOcean or Render. For each project, Xavi and the client's team agree on the provider and the tools we'll use.

We ask the clients to contract the hosting services themselves and give us access to them, so we can manage them without having to charge them for the overhead.

Halfway through the project, we offer them the maintenance contract for the post-release phase.

## Maintenance & ongoing development

We offer maintenance services that adapt to the size and needs of each client.

For clients who don't want to keep developing new features or changes, we offer a basic annual maintenance plan. It covers dependency updates, security patches and bug fixes, and nothing else.

For clients who want to keep evolving the platform, we work with a weekly hours model. One or more engineers from the project team stay involved in the project and use that weekly dedication to keep evolving the platform.

When the changes are small or only come up from time to time, we also offer a bank of hours.

The difference between the two is that the weekly hours model is a proactive service. The team implements the changes and features the client asks for, and also proposes improvements on its own initiative. The bank of hours is purely reactive and on-demand: the client requests each change or action one by one.

### 24/7 support for critical incidents

Since September 2026, we also offer 24/7 support for critical incidents: active monitoring to spot problems, and a quick response when something affects an application's availability or operation. For now, we provide it together with a specialised technology partner, whose team gives us round-the-clock capacity.

There are several levels of coverage, with a first response within 15, 30 or 60 minutes. That's the time to the first response, not to the fix, which depends on the incident. We agree the right level with each client based on the hours they need covered, the project and how many incidents they expect each month.

It works for applications built with TypeScript, Python or Ruby on Rails, hosted on AWS, Azure, Google Cloud or platforms such as Render or Vercel. Before we set it up, we review the project's architecture.

## Our techstack

At MarsBased we like to use state-of-the-art technologies. For that reason, we are always searching and testing new features of our current technologies and experimenting with new programming languages and frameworks.

However, there are a few principles that we always apply when we decide to choose a new technology or a new library for a programming language:

* Use the technology that really fits your needs for a given project. All technologies have their advantages and drawbacks. There’s not a one-size-fits-all solution to every problem.
* Prefer technologies that embrace readability as one of their principles. AI writes most of our code, but people still read, review and maintain it, so readable code matters more than ever.
* Choose technologies that increase your productivity. We want you to be happy, and we know that it can only be achieved if you feel productive.
* Prefer technologies with a strong community behind them. They are likely to be better battle-tested, they will get improvements over time, and AI tools know them well.
* Be sure to check the license terms of a technology before start using it. We always work with Open Source technologies.

Our current techstack is Ruby on Rails, Python or Node.js for the backend and Angular, Vue.js or React for the frontend, with Claude Code as our development tool across all of them.
