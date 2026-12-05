# pnpm Workspaces

## Overview

pnpm Workspaces enable multiple packages to be managed
within a single repository.

## Configuration

File: pnpm-workspace.yaml

    packages:
      - "apps/*"

pnpm discovers packages matching the configured glob
patterns that contain a package.json file.

The workspace root is also a workspace package.

## Workspace Structure

Each application can maintain its own:

- package.json
- Dependencies
- Development dependencies
- Scripts
- Source code
- Tests
- Build configuration

## Root Dependencies

Install shared development tooling at the workspace root.

    pnpm add -Dw prettier

The -D flag declares a development dependency.

The -w flag targets the workspace root.

## Package Filtering

Install a dependency into a specific package.

    pnpm --filter fastify-api add fastify

Execute a package script.

    pnpm --filter fastify-api dev

Filter by directory.

    pnpm --filter "./apps/fastify-api" dev

## Recursive Execution

Execute scripts across workspace packages.

    pnpm -r build
    pnpm -r test

## Workspace Protocol

The workspace protocol explicitly references a local
workspace package.

Example dependency declaration:

    "@lab/shared-utils": "workspace:*"

This requires the dependency to resolve to a local
workspace package instead of silently falling back
to the npm registry.

## Shared Lockfile

By default, workspace packages share pnpm-lock.yaml.

The lockfile records dependency resolution for the
workspace packages.

## Dependency Boundaries

Each application should explicitly declare the
dependencies it imports.

Root development tools can be shared where appropriate,
but application runtime dependencies should remain
explicitly declared.

## Useful Commands

    pnpm install
    pnpm install --frozen-lockfile
    pnpm -r list --depth -1
    pnpm --filter fastify-api list
    pnpm -r build
    pnpm -r test

## Interview Questions

1. What is a workspace?
2. How does pnpm discover workspace packages?
3. What is the workspace protocol?
4. What is the difference between -w and --filter?
5. How does recursive script execution work?
6. What is the difference between pnpm and Turborepo?
