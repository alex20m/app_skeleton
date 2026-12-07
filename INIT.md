# Start here

You are about to turn this skeleton into a specific app. Read this file to the
end before running anything — the order below exists because each step produces
something the next one needs, and doing them out of order half-works, which is
worse than failing.

This file is for the person or agent doing the setup **once**. After that it is
dead weight: delete it in the same change that finishes step 6.

---

## What you are starting from

- **Next.js + TypeScript**, building clean, with `lint`, `typecheck`, `test` and
  `build` all wired and passing.
- **An end-to-end suite gated at 100 % UI coverage** — Playwright against the
  production build, the API faked at the network boundary (`e2e/fakeApi.ts`),
  and a teardown that fails the run unless every `'use client'` module is fully
  covered. There is no client code yet, so it holds nothing until you add some;
  from your first client component on, it holds all of it.
- **CI as two workflows** — one per event, checks only. Nothing in Actions
  deploys or migrates, and `tests/pipeline.test.ts` fails if that changes.
- **Deploys from the platform's Git integration.** No deploy job, no
  `VERCEL_*` secrets.
- **Migrations inside the build** (`vercel.json`), so the schema lands before
  the code that needs it — `node-pg-migrate`, plain `.sql` files, conventions
  enforced by `tests/migrationFiles.test.ts`.
- **A database seam** (`lib/db.ts`) and an **auth seam** (`lib/auth.ts`) with
  Neon Auth wired into it, inert until its variables exist — see step 4.
- **A health endpoint** (`/api/health`) that reports what is configured, which
  is what every setup step below checks itself against.
- **The workflow rules** (`AGENTS.md`, which Claude Code reads directly) and **the skills** (`.claude/skills/`, mirrored
  byte-identical in `.agents/skills/`) that this project's agents are expected
  to follow, regardless of which agent tool is doing the work.

## What is deliberately missing

- **A provisioned auth project.** The wiring is here and the code path is
  live; what is missing is the Neon project and its two variables (step 4).
- **Any domain model.** `db/migrations/0001_example.sql` and `examples` exist to
  exercise the migration path. Delete them with your first real migration.
- **Styling.** No CSS framework is chosen for you. Add one deliberately if the
  app needs it.

---

## The order

### 1. Make it yours

- `package.json` → `name`, `description`.
- `app/layout.tsx` → `metadata`.
- `README.md` → what this app *is*, replacing the skeleton's own text.
- Delete `app/page.tsx`'s placeholder content.

Run `npm install` and then `npm test` before touching anything else. A green
suite here is your baseline; if it is red on a fresh clone, fix that first
rather than building on it.

### 2. Provision, by CLI

**Read `.claude/skills/cli-first-provisioning/SKILL.md` and follow it.** It has
the order the pieces must be created in, how to drive each CLI
non-interactively, and the handful of steps that genuinely need a human. Do not
improvise this from memory — the traps it documents (variables that need a
redeploy, proxied DNS records, auth redirect domains) fail quietly.

The short version, expanded in that skill and in `SETUP.md`:

1. Create the hosting project and link it (`vercel link`) — everything else
   attaches to it.
2. Add the database as a platform integration, not as a separate account.
3. Add your own variables for every environment you will use.
4. Connect the Git integration and leave automatic deploys **on**.

### 3. Get the schema in place

```bash
npx vercel env pull .env.local
npm run migrate
```

Then write your first real migration and delete the example:

```bash
npm run migrate:new -- add_whatever_you_need
```

Additive only. The migration runs during the build while the *previous*
deployment is still serving, so old code meets the new schema. Nullable columns
now; renames and drops in a later change once nothing reads the old shape.

### 4. Turn auth on

Neon Auth is **already wired** — `lib/neonAuth.ts` implements the provider
against `@neondatabase/auth`, and `app/api/auth/[...path]/route.ts` proxies its
endpoints. Nothing happens until its two variables exist, and until then every
request resolves to anonymous, which is why the skeleton builds and tests
without a Neon project.

The trap to know first: most of what is written about "Neon Auth" describes the
older **Stack Auth** integration — `@stackframe/stack`, `NEXT_PUBLIC_STACK_*` —
which is closed to new projects. The current product is managed Better Auth, and
identity lives in the `neon_auth` schema of your own database.

```bash
npx neonctl neon-auth enable --project-id <id> --branch main
npx neonctl neon-auth status --project-id <id> --output json   # read names back
npx neonctl neon-auth domain add https://<your-app-url> --project-id <id>

npx vercel env add NEON_AUTH_BASE_URL production,preview,development --value "<base url>" --yes
npx vercel env add NEON_AUTH_COOKIE_SECRET production,preview --value "$(openssl rand -base64 32)" --sensitive --yes
echo "NEON_AUTH_COOKIE_SECRET=$(openssl rand -base64 32)" >> .env.development.local
```

Environments are **comma-separated**; with spaces, the CLI (`vercel@62.2.0`)
takes the second word as a git branch. `NEON_AUTH_COOKIE_SECRET` is yours to
generate, and **at least 32 characters** or the SDK throws. Store it as a
**Secret** (`--sensitive`): Vercel flags a credential stored as readable Config.
`vercel env pull` cannot read a Secret back, so local development keeps its own
value in `.env.development.local`. Next loads that file in `next dev`, and a
pull never overwrites it.

There is nothing to switch on in code: `defaultAuth` in `lib/auth.ts` uses Neon
Auth as soon as both variables exist and loads the SDK only then. Do not move
activation into a `setAuthProvider` call "at startup" — a Next app has no
startup hook that every route's module graph is guaranteed to share, so a
provider set in one entry point can be invisible to another, and the symptom is
a configured deployment where everyone is signed out.

If the app grants anything by email address — an invite, a share, a role — turn
on email verification and check `session.emailVerified` before granting it;
otherwise anyone can sign up with someone else's address and take it. See the
`cli-first-provisioning` skill for the `neonctl` command.

Check `/api/health` reports `authConfigured: true`, and remember that variables
apply at build time — set them and redeploy.

Two things to keep as they are. The default fails closed — without its
variables every request is anonymous — so a half-finished setup denies rather
than exposes. And the session mapping stays in `lib/neonSession.ts`, apart from the SDK: importing
`@neondatabase/auth` pulls in `next/headers`, which only resolves inside a Next
runtime, so anything importing it cannot be unit-tested.

`tests/auth.test.ts` and `tests/neonSession.test.ts` cover the contract —
anonymous is refused, an anonymous response leaks nothing, a signed-in caller
gets their account, and the account is identified by id rather than by email.
Those should keep passing against the real provider; if they need loosening, the
implementation is wrong, not the tests.

The SDK was **pre-1.0 and beta-tagged** when this was written
(`0.5.0-beta`), which is why it is pinned to an exact version. Before upgrading,
read the installed package's own `llms.txt` — `npm pack @neondatabase/auth` and
look inside the tarball — rather than a search result.

A different provider is a fine choice when it suits the app better. Decide it
deliberately, say why in `SETUP.md`, implement `AuthProvider` against it, and set
it up by CLI like everything else.

### 5. Prove it end to end

```bash
curl https://<your-app>/api/health
```

Every field should read true. `databaseConfigured: false` on a deployment means
the variable is set but the deployment predates it — redeploy; variables apply
at build time.

### 6. Finish the handover

- Rewrite `SETUP.md` so it describes *this* app: someone holding the tokens must
  be able to run it top to bottom without opening a browser. Keep the "has to be
  done by hand" section honest.
- Delete this file.
- Commit, open a PR, let CI go green, merge.

---

## Rules that outlive this file

`AGENTS.md` is the standing contract — read it, not just this. The parts most
often violated by a fresh project:

- **Never commit to `main`.** One task, one branch, one PR.
- **Tests are the review.** Nobody reads these PRs. Write the test first, watch
  it fail for the right reason, then make it pass.
- **The UI stays at 100 % end-to-end coverage.** Replace `e2e/home.spec.ts`
  with tests of your real screens as you build them, not afterwards.
- **Every bug fix ships a regression test** that fails without the fix.
- **Keep the pipeline tests.** They are what stop a later change from quietly
  removing the gate that makes all the other tests matter.
