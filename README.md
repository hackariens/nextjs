# Welcome to @hackariens/nextjs 👋

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg?cacheSeconds=2592000)
![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/hackariens/nextjs/graphs/commit-activity)
![Continuous Integration](https://github.com/hackariens/nextjs/actions/workflows/ci.yml/badge.svg?branch=develop)

> Templates pour la création d'un nouveau projet nextjs

## 🏠 [Homepage](https://github.com/hackariens/nextjs#readme)

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
![All Contributors](https://img.shields.io/badge/all_contributors-5-orange.svg?style=flat-square)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

## Need

Software:

- [task](https://taskfile.dev/)
- [nodejs](https://nodejs.org/) (see `.nvmrc`)
- [lampy](https://github.com/koromerzhin/lampy)

Config:

- docker swarm
- external network `proxylampy`

Hosts:

- nextjs.traefik.me

## Download

```sh
git clone --recursive git@github.com:hackariens/nextjs.git nextjs
cd nextjs
```

The `taskfiles/` directory is a git submodule; `--recursive` is required.

## Environment

```sh
cp .env.example .env   # or: task env:init
```

`.env` drives the Taskfile variables: `STACK=nextjs`,
`FOLDERPHAR=apps`, `FOLDERLAMPY=./lampy`,
`DOCKERCOMPOSEFILE=docker-compose-lampy.yml`.

## Create apps

```sh
task create:apps
```

Scaffolds `apps/` via `create-next-app` (TypeScript, ESLint, Tailwind,
App Router, no src dir, no import alias, npm, no turbopack). The step is
skipped when `apps/` already exists. Runs non-interactively.

## Launch

```sh
task hooks:install   # once, to enable committed git hooks
task exec            # pull images, create apps, deploy, wait, list
```

Open `https://nextjs.traefik.me` once the `www` service is ready.

Shell into the running container:

```sh
task bash
```

## Lint

```sh
task lint:all
```

Runs yamllint, markdownlint, actionlint and `docker compose config`.

## Release

```sh
npm run release
```

release-it; requires the `main` branch and runs `task lint:all` first.

## Author

👤 **koromerzhin**

- Website: [https://www.letoullec.fr](https://www.letoullec.fr)
- Twitter: [@koromerzhin](https://twitter.com/koromerzhin)
- Github: [@koromerzhin](https://github.com/koromerzhin)
- LinkedIn: [@koromerzhin](https://linkedin.com/in/koromerzhin)

## 🤝 Contributing

Contributions, issues and feature requests are welcome! Feel free to check
the [issues page](https://github.com/hackariens/nextjs/issues). You can
also read the [contributing guide](https://github.com/hackariens/nextjs/blob/develop/CONTRIBUTING.md)
and `AGENTS.md`.

## Show your support

Give a ⭐️ if this project helped you!

## 📝 License

Copyright © 2019 [koromerzhin](https://github.com/koromerzhin).

This project is
[MIT](https://github.com/hackariens/nextjs/blob/develop/LICENSE) licensed.

## ✨ Contributors

Thanks goes to these wonderful people
([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/koromerzhin"><img src="https://avatars0.githubusercontent.com/u/308012?v=4" width="100px;" alt=""/><br /><sub><b>Le TOULLEC Martial</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.mend.io/free-developer-tools/renovate/"><img src="https://avatars.githubusercontent.com/u/25180681?v=4" width="100px;" alt=""/><br /><sub><b>Mend Renovate</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/mend-bolt-for-github"><img src="https://avatars.githubusercontent.com/in/16809?v=4" width="100px;" alt=""/><br /><sub><b>mend-bolt-for-github[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/renovate"><img src="https://avatars.githubusercontent.com/in/2740?v=4" width="100px;" alt=""/><br /><sub><b>renovate[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/dependabot"><img src="https://avatars.githubusercontent.com/in/29110?v=4" width="100px;" alt=""/><br /><sub><b>dependabot[bot]</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the
[all-contributors](https://github.com/all-contributors/all-contributors)
specification. Contributions of any kind welcome!

---

_This README was generated with ❤️ by
[readme-md-generator](https://github.com/kefranabg/readme-md-generator)_
