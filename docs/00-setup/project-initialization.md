# Project Initialization

## Objective

Initialize a maintainable TypeScript backend learning
repository for Fastify, NestJS, and NestJS with Fastify.

## Technology Stack

- Node.js
- TypeScript
- pnpm
- Fastify
- NestJS
- Git and GitHub
- Prettier

## Initialization

    mkdir fastify-nestjs-lab
    cd fastify-nestjs-lab
    pnpm init

## package.json

The package.json file contains project metadata,
dependency declarations, scripts, and runtime configuration.

### Important Properties

| Property        | Responsibility                                |
| --------------- | --------------------------------------------- |
| name            | Package identifier                            |
| version         | Package version                               |
| private         | Prevents accidental package publishing        |
| description     | Project description                           |
| scripts         | Executable project commands                   |
| dependencies    | Runtime dependencies                          |
| devDependencies | Development dependencies                      |
| type            | JavaScript module system                      |
| packageManager  | Declares the intended package manager version |
| devEngines      | Development environment requirements          |
| license         | Package licensing information                 |

## ES Modules

The following configuration enables ES module interpretation
for JavaScript files within the package scope.

    "type": "module"

ES modules use import and export syntax.

CommonJS uses require and module.exports.

## Dependency Categories

### Runtime Dependencies

Packages required by the application during execution.

Examples:

- fastify
- @nestjs/core

### Development Dependencies

Packages required during development, testing, formatting,
or compilation.

Examples:

- typescript
- prettier
- @types/node

## Lockfile

pnpm-lock.yaml records resolved dependency information.

It should be committed to version control to support
consistent and reproducible installations.

## CI Installation

    pnpm install --frozen-lockfile

This prevents unexpected lockfile changes during CI builds.

## Engineering Principles

- Keep dependencies explicit.
- Avoid unnecessary packages.
- Separate runtime and development dependencies.
- Commit the lockfile.
- Maintain consistent package manager versions.
- Never commit secrets or generated dependency directories.
