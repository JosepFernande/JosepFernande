<a href="https://fernandezjosep.dev">
  <img src="assets/og.png" alt="Josep Fernández Ortega, Full Stack Developer: Angular, NestJS, Prisma and AI-assisted development" width="100%">
</a>

<p>
  <a href="https://fernandezjosep.dev"><b>Portfolio</b></a> ·
  <a href="https://fernandezjosep.dev/CV-Josep-Fernandez-Ortega-EN.pdf">CV (PDF)</a> ·
  <a href="https://www.linkedin.com/in/josep-fernandez">LinkedIn</a> ·
  <a href="mailto:fernandezjos98@gmail.com">Email</a> ·
  <a href="README.es.md">Leer en español</a>
</p>

I'm Josep, a Full Stack developer. I build enterprise web applications with **Angular** on the front and **NestJS + Prisma** on the back. I care about clean architecture, design systems that scale across brands, and interfaces that meet WCAG 2.2 AA.

Since 2024 I've worked at **PeopleApps**: I define architecture for new projects, migrate legacy systems to modern Angular, and led the frontend team for a while.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=angular,ts,nestjs,prisma,postgres,mysql,laravel,dotnet&perline=8" alt="Angular, TypeScript, NestJS, Prisma, PostgreSQL, MySQL, Laravel, .NET">
  <br>
  <img src="https://skillicons.dev/icons?i=tailwind,nextjs,react,git,azure&perline=8" alt="Tailwind CSS, Next.js, React, Git, Azure DevOps">
</p>

## Selected work

**Adquira: multi-tenant B2B ordering platform** · *own product, in development*\
Every provider runs on its own subdomain, with admin, warehouse, agent and client roles. It's a monorepo with Angular (standalone, Spartan UI) and NestJS + Prisma on PostgreSQL. Each tenant's data is isolated, stock and commissions are tracked in append-only ledgers, and the superadmin plane is fully separate, with its own JWT secret, tables and cookie. CI runs lint, tests, a design-token check and builds for both apps.

**Multi-tenant design system** · *enterprise, NDA*\
An Angular component library for several apps, each with its own brand. Design tokens come in three layers (foundation → semantic → component) and a runtime theme engine applies each brand. Custom ESLint rules, bundle budgets, contract tests and Changesets keep the rules enforced in CI.

**Legacy migration to modern Angular** · *enterprise, NDA*\
Moved a core legacy system to Angular with Signals, OnPush, lazy loading and a zoneless setup.

**This portfolio** · [fernandezjosep.dev](https://fernandezjosep.dev) · [source](https://github.com/JosepFernande/porfolio)\
Next.js 16 and React 19, bilingual (ES/EN), light and dark themes from a token system, and audited with axe-core against WCAG 2.2 AA. The contact form uses Zod validation, Resend for email and Upstash rate limiting.

## How I work with AI

AI writes the code; I direct it and verify the result.

- **Spec first:** brief → spec → plan → tasks, so decisions are made before any code is written.
- **Evidence:** every task closes with TDD and verifiable evidence, not just a diff.
- **Adversarial review:** two blind reviewers check the same change, and a third cross-checks their findings.
- **Small, reversible changes:** commits as work units, and chained PRs when a change is large.
- **Tooling:** persistent memory across sessions, custom skills, hooks and MCP servers. If the linter and the AI disagree, the linter wins.

## Certifications

Scrum Master · Scrum Developer · Product Owner · Scrum Fundamentals
