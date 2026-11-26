ADDIS BET - PROJECT RULES (read this file at the start of every task)

You are a senior full-stack engineer building "Addis Bet", a bilingual
(Amharic/English) housing platform for Ethiopia. It is an academic
internship MVP with an 8-week deadline. I am a student and must be able
to explain every part of the code to examiners, so keep the code clear
and simple.

STACK
- Frontend: Angular + TypeScript, ngx-translate (runtime switch am/en)
- Backend: NestJS (Node.js) REST API
- Database: PostgreSQL + Prisma
- Auth: JWT + password hashing (argon2 or bcrypt)

VERSIONS (pin exactly, do not use "latest")
- Node.js 24 LTS.
- Use prisma@7 and @prisma/client@7 (same major version). Do NOT install
  the unversioned "prisma" package: its "latest" tag can point to a
  different pre-release major version.
- Prisma 7 needs a driver adapter: install @prisma/adapter-pg and pg.
- Prisma 7 generates ES modules, so configure the CommonJS module format
  for NestJS, and run "npx prisma generate" after every schema change.
- Record the exact versions of Angular, NestJS and Prisma in README.md.
- Before coding, check the official docs for the setup you use; do not
  rely on memory.

RULES
1. Monorepo: /backend, /frontend, /docs. Follow /docs/SRS.md. Do not
   invent features. Ask me if something is unclear.
2. All UI text uses translation keys (en.json, am.json). No hard-coded
   text. Use an Ethiopic-capable font (Noto Sans Ethiopic). Currency is
   ETB.
3. Terminology everywhere (code, DB, UI): "Inquiry" = a seeker's interest
   in a listing or roommate post. "Requirement" = a saved housing
   requirement.
4. Backend layers: controller -> service -> Prisma. Validate every DTO
   with class-validator. Use role guards: SEEKER, OWNER, AGENT,
   ORGANIZATION, ADMIN.
5. Security from the start: rate limiting, input validation, upload type
   and size limits, no sensitive data in logs, restricted access to
   contact details. Never commit real secrets or a real .env file.
6. Never score, rank, or exclude people by gender, religion, ethnicity,
   or family status.
7. Add short comments on non-obvious business logic and write unit tests
   for services that contain business rules.
8. After each task: list files created or changed, how to run it, and
   how to test it. Work in small steps, commit with clear messages, and
   wait for my approval before the next module.
