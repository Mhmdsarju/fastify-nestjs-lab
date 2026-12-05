# Monorepo Architecture

## Definition

A monorepo is a single version-controlled repository
containing multiple applications or packages.

## Project Structure

    fastify-nestjs-lab/
    ├── apps/
    │   ├── fastify-api/
    │   ├── nestjs-api/
    │   └── nestjs-fastify-api/
    ├── docs/
    ├── benchmarks/
    ├── .github/workflows/
    ├── package.json
    └── pnpm-workspace.yaml

## Application Responsibilities

### fastify-api

Learn standalone Fastify and its internal architecture.

### nestjs-api

Learn NestJS using its default HTTP adapter.

### nestjs-fastify-api

Understand NestJS integration with the Fastify adapter.

## Monorepo vs Polyrepo

| Feature               | Monorepo                | Polyrepo              |
| --------------------- | ----------------------- | --------------------- |
| Repositories          | Single                  | Multiple              |
| Git history           | Shared                  | Independent           |
| Code sharing          | Easier                  | Additional setup      |
| Cross-project changes | Atomic commits possible | Multiple repositories |
| Tooling               | Centralized             | Independent           |
| Access control        | Repository-level        | Repository-specific   |

## Monorepo vs Monolith

A monorepo describes source code organization.

A monolith describes application architecture and
deployment boundaries.

A monorepo can contain independently deployable
microservices.

## Advantages

- Centralized development tooling.
- Consistent formatting and conventions.
- Easier shared package management.
- Atomic cross-package changes.
- Simplified local development.
- Shared documentation.

## Challenges

- Repository growth.
- CI execution time.
- Dependency boundaries.
- Repository-level access control.
- Increased coordination requirements.

## Monorepo Tools

### pnpm Workspaces

Manages packages, dependencies, and workspace commands.

### Turborepo

Provides task orchestration and build caching.

### Nx

Provides project graphs, generators, task orchestration,
and caching.

## Architecture Decision

Use pnpm Workspaces initially.

Avoid additional orchestration tools until project
complexity justifies them.

Introduce shared packages only when genuine reusable
functionality exists.
