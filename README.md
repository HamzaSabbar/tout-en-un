# Tout en Un

An EdTech project for Moroccan Baccalaureate students, focused on structured revision, practice and feedback in mathematics and physics-chemistry.

## Repository

- [tout-en-un-app/](tout-en-un-app/) — Next.js and TypeScript application with a PostgreSQL database and Prisma.
- [tout-en-un-landing-php/](tout-en-un-landing-php/) — standalone PHP landing page.
- [Architecture documentation](tout-en-un-app/docs/architecture.md) and [roadmap](tout-en-un-app/docs/roadmap.md).

The application includes student learning flows, content administration, subject-level access, assessments and learning-event tracking. The repository contains unit and end-to-end test suites and a CI workflow.

## Local development

From `tout-en-un-app/`, follow the application setup and architecture documentation, copy the environment template and configure an isolated development database. Install packages with `pnpm install --frozen-lockfile` and run `npm run dev` once the database and environment are configured.

Quality commands: `npm run typecheck`, `npm run lint`, `npm test`, and `npm run test:e2e` (requires a configured test environment).

Do not commit live student data, passwords, tokens, or paid learning content. The project is under development; the roadmap distinguishes implemented and planned functionality.
