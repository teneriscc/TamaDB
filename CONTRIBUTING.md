# Contributing to TamaDB

Thank you for your interest in TamaDB. This repository is a **published snapshot** of the project: development happens in a separate, private repository, and each release is copied here. That shapes how contributions work, so please read the section on pull requests before you start.

## Ways to help

- **Report a bug.** Open an issue with the *Bug report* form. The form asks for the version, how you ran TamaDB and the steps to reproduce, which is what makes a bug fixable.
- **Ask a question or share an idea.** Use [Discussions](https://github.com/teneriscc/TamaDB/discussions): *Q&A* for questions about running TamaDB, *Ideas* for things that are missing.
- **Request a feature.** Open an issue with the *Feature request* form, after reading the scope note below.
- **Report a security problem.** Do not open an issue. Follow [SECURITY.md](SECURITY.md) and report it privately.

## Scope: what TamaDB is, and is not

TamaDB is a transmission cache. It receives JSON documents, validates them against a schema, keeps versioned state, and delivers the current state to consumers. It is deliberately **not** a general-purpose database and does not apply business logic, derive new values, aggregate across documents, run complex queries or joins, or store data permanently. Requests in those directions will be declined, however useful they are in themselves. Requests that make validated, versioned delivery better are welcome.

## Pull requests

**Pull requests are not accepted at this time.** Because this repository is overwritten by each published release, a change merged here would be lost at the next publish.

If you have a fix or an improvement, please open an issue or a discussion that describes the problem and your approach. A patch, a diff or a link to your branch is welcome as part of that. If it fits the project's scope, it is applied in the development repository and shipped in a later release, with credit if you want it. This policy may change; this file will say so when it does.

## Running TamaDB from source

You need Node.js 22 or later.

```bash
npm ci
npm run build
npm test
npm start
```

The [README](README.md) covers the Docker image, and the [user manual](docs/user-manual.md) walks through registering a schema, ingesting documents and subscribing to updates.

## Conduct

Everyone taking part in issues and discussions is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
