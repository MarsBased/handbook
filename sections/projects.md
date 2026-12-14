# Project types

## Before the project: sales

We don’t take every project. Bad matches include: People who want to pay with equity, companies unlikely to understand our working methods, unreasonable and/or arbitrary deadlines, companies competing with our existing customers and so on.

Our sales workflow is mostly executed by Àlex and complemented by someone from the tech team doing the estimates for the quote (usually Xavi and/or Jordi).

## How we build: AI-augmented development

Every engineer at MarsBased works with [Claude Code](https://claude.ai/download), and AI writes most of the code in our projects. That changes how our engineers spend their time, not who is responsible for the result. Engineers decide what to build and how, review everything that gets written, and own the quality of what we deliver.

We don't "vibe code". Every task follows our **Research / Plan / Implement** methodology:

1. **Research:** understand the codebase, the constraints and the problem before writing any code.
2. **Plan:** write a step-by-step plan for the change. An engineer reviews it before anything is built.
3. **Implement:** Claude Code carries out the plan, and an engineer checks the result against the requirements and the plan.

An engineer checks the work at each of these three points, not only at the end. Writing the code is no longer the slow part, so most of our time now goes into understanding the problem, choosing the right architecture, testing and reviewing.

What this means for a project:

* **Same quality bar.** Every change still goes through code review, automated tests and linters. Our reviews focus on functionality, architecture, best practices and duplication.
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

We have been working both with AWS and DigitalOcean as hosting providers. We have worked with PaaS alternatives as Heroku, EngineYard or Cloud66, and normally Xavi and the client's team will agree on a set of tools we will use in the project. However, we've got experience with other platforms like Microsoft Azure, Google Cloud Platform and more.

We ask the clients to contract the hosting services themselves and give us access to them, so we can manage them without having to charge them for the overhead.

Halfway through the project, we offer them the maintenance contract for the post-release phase.

## Maintenance & ongoing development

We don't believe in maintenance projects _per se_. We believe that software is never finished, so even if the main release has been already delivered, we usually keep working on the project for as long as clients want.

What we don't do is to work with bank of hours models or on-demand.

We work with a minimum commitment of two full-time software engineers per project, plus the Tech Lead and Project Manager roles, who do a fraction of that time. Usually, for every 40h of development, we do 10 of project management plus ten of tech lead.

AI-augmented development doesn't change this setup: the engineers direct and review Claude Code's work, and the Tech Lead and Project Manager roles stay the same.

## Our techstack

At MarsBased we like to use state-of-the-art technologies. For that reason, we are always searching and testing new features of our current technologies and experimenting with new programming languages and frameworks.

However, there are a few principles that we always apply when we decide to choose a new technology or a new library for a programming language:

* Use the technology that really fits your needs for a given project. All technologies have their advantages and drawbacks. There’s not a one-size-fits-all solution to every problem.
* Prefer technologies that embrace readability as one of their principles. AI writes most of our code, but people still read, review and maintain it, so readable code matters more than ever.
* Choose technologies that increase your productivity. We want you to be happy, and we know that it can only be achieved if you feel productive.
* Prefer technologies with a strong community behind them. They are likely to be better battle-tested, they will get improvements over time, and AI tools know them well.
* Be sure to check the license terms of a technology before start using it. We always work with Open Source technologies.

Our current techstack is Ruby on Rails, Python or Node.js for the backend and Angular, Vue.js or React for the frontend, with Claude Code as our development tool across all of them.
