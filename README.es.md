<a href="https://fernandezjosep.dev">
  <img src="assets/og.png" alt="Josep Fernández Ortega, desarrollador Full Stack: Angular, NestJS, Prisma y desarrollo asistido por IA" width="100%">
</a>

<p>
  <a href="https://fernandezjosep.dev"><b>Portfolio</b></a> ·
  <a href="https://fernandezjosep.dev/CV-Josep-Fernandez-Ortega-ES.pdf">CV (PDF)</a> ·
  <a href="https://www.linkedin.com/in/josep-fernandez">LinkedIn</a> ·
  <a href="mailto:fernandezjos98@gmail.com">Email</a> ·
  <a href="README.md">Read in English</a>
</p>

Soy Josep, desarrollador Full Stack. Construyo aplicaciones web empresariales con **Angular** en el front y **NestJS + Prisma** en el back. Me importan la arquitectura limpia, los sistemas de diseño que escalan a varias marcas y las interfaces que cumplen WCAG 2.2 AA.

Desde 2024 trabajo en **PeopleApps**: defino la arquitectura de proyectos nuevos, migro sistemas legacy a Angular moderno y lideré el equipo de frontend durante un tiempo.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=angular,ts,nestjs,prisma,postgres,mysql,laravel,dotnet&perline=8" alt="Angular, TypeScript, NestJS, Prisma, PostgreSQL, MySQL, Laravel, .NET">
  <br>
  <img src="https://skillicons.dev/icons?i=tailwind,nextjs,react,git,azure&perline=8" alt="Tailwind CSS, Next.js, React, Git, Azure DevOps">
</p>

## Proyectos destacados

**Adquira: plataforma B2B multi-tenant de pedidos** · *producto propio, en desarrollo*\
Cada proveedor funciona en su propio subdominio, con roles de administración, almacén, agente y cliente. Es un monorepo con Angular (standalone, Spartan UI) y NestJS + Prisma sobre PostgreSQL. Los datos de cada tenant están aislados, el stock y las comisiones se registran en ledgers append-only y el panel de superadmin está totalmente separado, con su propio secreto JWT, sus tablas y su cookie. La CI ejecuta lint, tests, una verificación de design tokens y el build de las dos apps.

**Sistema de diseño multi-tenant** · *empresa, bajo NDA*\
Una librería de componentes Angular para varias aplicaciones, cada una con su propia marca. Los design tokens se organizan en tres capas (fundación → semántica → componente) y un motor de temas en runtime aplica cada marca. Reglas de ESLint propias, presupuestos de bundle, tests de contrato y Changesets hacen cumplir las reglas en la CI.

**Migración de legacy a Angular moderno** · *empresa, bajo NDA*\
Migré un sistema legacy central a Angular con Signals, OnPush, lazy loading y un enfoque zoneless.

**Este portfolio** · [fernandezjosep.dev](https://fernandezjosep.dev) · [código](https://github.com/JosepFernande/porfolio)\
Next.js 16 y React 19, bilingüe (ES/EN), con temas claro y oscuro basados en tokens y auditado con axe-core contra WCAG 2.2 AA. El formulario de contacto usa validación con Zod, Resend para el envío de correos y rate limiting con Upstash.

## Cómo trabajo con IA

La IA escribe el código; yo la dirijo y verifico el resultado.

- **Primero la especificación:** brief → spec → plan → tareas, para tomar las decisiones antes de escribir código.
- **Evidencia:** cada tarea se cierra con TDD y evidencia verificable, no solo con un diff.
- **Revisión adversarial:** dos revisores ciegos analizan el mismo cambio y un tercero contrasta sus hallazgos.
- **Cambios pequeños y reversibles:** commits como unidades de trabajo y PRs encadenados cuando el cambio es grande.
- **Herramientas:** memoria persistente entre sesiones, skills propias, hooks y servidores MCP. Si el linter y la IA no coinciden, gana el linter.

## Certificaciones

Scrum Master · Scrum Developer · Product Owner · Scrum Fundamentals
