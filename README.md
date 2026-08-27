# Hi, I'm Denis 👋

Web developer in Romania. I work on enterprise systems for public administration by day, and run [Lumax](https://lumax.agency) — a one-person web studio — the rest of the time.

## What I work on

I help migrate a large public-administration platform — the systems Romanian local councils use for tax administration, document registry and agricultural records — from legacy VB.NET desktop modules to Vue 3 and .NET.

The screens are the easy half. The hard half is proving the migration does not quietly lose behaviour, so I built the tooling for it:

- a converter that extracted **1,187 Crystal Report definitions** out of the legacy format into JSON
- a golden-file harness that runs legacy and rewritten output side by side, per module
- a dead-code sweep that found **73 of 435 reports had no caller** anywhere in the VB source, and took them out of scope
- a verification registry wired into pre-commit hooks, so a module cannot be marked done without evidence behind it

Alongside the tooling I build the Vue modules themselves — agricultural register, e-library, tax administration — and the desktop shell that hosts the registry client (C#/.NET 8, WinForms + WebView2, Inno Setup installer).

On a separate GDPR compliance platform I built the risk assessment decision flow, the processing-activities register, the incidents module, and the bilingual layer covering all 82 routes.

These are systems where role-based permissions, audit trails and uptime are requirements rather than features.

## Selected work

Independent projects, built end to end — design, front end, and where relevant the backend.

- **[Car Zone](https://car-zone-five.vercel.app/)** — automotive marketplace: filterable inventory, vehicle detail pages, financing calculator, enquiry flows. *HTML/SCSS/JS · [case study](https://www.lumax.agency/work/car-zone) · [source](https://github.com/Ciokapick/car-zone-portfolio)*
- **[Glam Essence](https://glam-essence.netlify.app/)** — editorial storefront with a full shopping flow and a transactional SQLite commerce backend. *React, TypeScript, Node · [case study](https://www.lumax.agency/work/glam-essence) · [source](https://github.com/Ciokapick/glam-essence)*
- **[AutoCar X](https://autocarx.netlify.app/)** — automotive service site with a cost estimator and workshop lead management. *React, TypeScript, Node · [case study](https://www.lumax.agency/work/autocarx) · [source](https://github.com/Ciokapick/autocarx)*
- **[APEX Detailing](https://apex-detailing-six.vercel.app/)** — detailing and ceramic coating landing page, editorial art direction on reusable UI primitives. *Next.js, TypeScript, Tailwind · [source](https://github.com/Ciokapick/apex-detailing)*

## Also

A medical practice management platform (React, NestJS, Prisma, PostgreSQL) — privacy-by-design, built with a practising doctor. Currently on hold while she is abroad.

Automotive is a niche I know from both sides: I build the sites, and I know what a timing chain costs.

## Stack

`Vue 3` `React` `Next.js` `TypeScript` `Node / NestJS` `C# / .NET 8` `SQL Server` `PostgreSQL` `SQLite` `Prisma` `Pinia` `Tailwind` `SignalR` `Docker`

## Contact

[lumax.agency](https://lumax.agency) · contact@lumax.agency
