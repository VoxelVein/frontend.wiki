# NexVaultX Wiki

Welcome to the **NexVaultX Wiki**.

NexVaultX is an open-source platform for discovering, sharing, and managing Minecraft community content, including mods, plugins, resource packs, datapacks, shaders, and more.

This Wiki contains technical documentation for contributors and developers working on NexVaultX.

## Documentation

### Getting Started

* [Getting Started](Getting-Started)
* [Development Setup](Development-Setup)
* [Environment Configuration](Environment-Configuration)

### Development

* [Project Structure](Project-Structure)
* [Architecture](Architecture)
* [Frontend](Frontend)
* [Development Workflow](Development-Workflow)
* [Code Style](Code-Style)

### Deployment

* [Deployment](Deployment)
* [Production Workflow](Production-Workflow)

### Contributing

* [Contributing](Contributing)
* [Pull Requests](Pull-Requests)
* [Commit Guidelines](Commit-Guidelines)

### Reference

* [Configuration](Configuration)
* [FAQ](FAQ)
* [Troubleshooting](Troubleshooting)
* [Roadmap](Roadmap)

## Project

**Repository:** [[NexVaultX/frontend](https://github.com/NexVaultX/frontend)](https://github.com/NexVaultX/frontend)

**License:** Apache-2.0

## Technology

NexVaultX frontend is built with:

* React 19
* TypeScript
* TanStack Start
* TanStack Router
* TanStack Query
* Tailwind CSS
* shadcn/ui
* PNPM
* Ultracite

## Development Workflow

The repository uses a development-to-production workflow:

`main → prod → production`

The `main` branch is used for active development. Tested and ready changes are merged into `prod`, which triggers the production deployment.

## Status

NexVaultX is actively under development. Documentation will evolve alongside the platform.

If you are contributing to NexVaultX, start with **[Getting Started](Getting-Started)** and then review the **[Development Workflow](Development-Workflow)**.