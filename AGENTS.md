# @hackariens/nextjs

Template repo for scaffolding a Next.js app (`apps/`) and running it in a
Docker Swarm service (`www`, node image) behind Traefik at
`https://nextjs.traefik.me`. No app code lives here; `apps/` is generated.

## Prerequisites

- `task` (go-task), Node per `.nvmrc` (24), Docker + Swarm, external
  network `proxylampy`
- `lampy` infra checked out at `./lampy` (CI uses `koromerzhin/lampy`
  ref `6.1.1`)
- Git submodules initialized (`taskfiles/`): clone with `--recursive`

## Setup

```sh
git clone --recursive git@github.com:hackariens/nextjs.git nextjs
cd nextjs
cp .env.example .env   # or: task env:init
```

`.env` drives Taskfile vars: `STACK=nextjs`, `FOLDERPHAR=apps`,
`FOLDERLAMPY=./lampy`, `DOCKERCOMPOSEFILE=docker-compose-lampy.yml`.

## Commands

- `task create:apps` — scaffold `apps/` via `create-next-app` (TS, ESLint,
  Tailwind, App Router, no src dir, no import alias, npm, no turbopack)
- `task exec` — full launch: pull images, create:apps, deploy stack, wait
  for `www`, list services
- `task shell` — shell into the `www` container
- `task lint:all` — yamllint (`*.yml`), markdownlint (`*.md`, CHANGELOG
  excluded), actionlint (`.github/workflows`), `docker compose config`
- `task hooks:install` — point `core.hooksPath` at committed `.githooks/`
  (run once after clone)
- `npm run release` — release-it (requires branch `main`; runs
  `task lint:all` in `before:init`)

## Lint notes

Root `task lint:all` ignores `taskfiles,apps` for yml/md. `taskfiles/` is a
separate submodule repo with its own Taskfile and lint setup; do not treat
its files as this repo's.

## Architecture

- `Taskfile.yml` includes sub-taskfiles from
  `./taskfiles/{docker,utils,env,nodejs,download,lint}` (submodule).
- `docker-compose-lampy.yml` defines service `www` (image `node:26.8`,
  mounts `${PWD}/apps:/app`, runs `npm install && npm run dev`, port 3000)
  on external network `proxylampy`, Traefik labels for
  `nextjs.traefik.me`.
- CI (`.github/workflows/ci.yml`): `test` job lints; `launch` job sets up
  lampy, deploys both stacks, runs Cypress e2e (continue-on-error), tears
  down.

## Ignored / generated (do not commit)

`/node_modules`, `/apps`, `.env`, `docker-compose-*.yml` (except
`docker-compose-lampy.yml`).

## Gotchas

- `apps/` is gitignored and created by `task create:apps`; never commit it.
- `task exec` runs `create:apps` every time; re-running overwrites or
  regenerates `apps/`.
- Release requires `main` branch even though default branch is `develop`.
- Node version mismatch: `.nvmrc` = 24 (used by CI/npm) vs Docker image
  `node:26.8`; do not "fix" one without the other.
- Cypress config (`cypress.config.js`) injects `.env` into `config.env`.
- Git hooks live in `.githooks/` but are not auto-enabled; run
  `task hooks:install` once (or `git config core.hooksPath .githooks`).
