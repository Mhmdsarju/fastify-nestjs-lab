# npm vs pnpm

## Overview

npm and pnpm are package managers used to install, update,
remove, and manage JavaScript and TypeScript dependencies.

## npm

npm is the default package manager distributed with Node.js.

### Characteristics

- Uses a node_modules directory.
- Maintains dependency versions through package-lock.json.
- Supports workspaces.
- Uses dependency hoisting and deduplication.
- Maintains a local package cache.

## pnpm

pnpm stands for Performant npm. It focuses on efficient
dependency storage, strict dependency resolution, and
workspace management.

### Internal Architecture

pnpm uses a content-addressable store to maintain package
files based on their content.

Package files are imported into the project using hard links,
reflinks, or copies, depending on the filesystem and
configuration.

Symbolic links connect dependencies within the virtual store
and expose the required packages to the application.

### Content-Addressable Store

Identical package content can be reused across projects,
reducing duplicate disk usage.

### Hard Links

Hard links allow multiple filesystem entries to reference
the same underlying file data.

### Symbolic Links

Symbolic links reference another filesystem path.
pnpm uses them to construct the dependency graph.

## Phantom Dependencies

A phantom dependency is a package that an application imports
without explicitly declaring it in its package.json.

Traditional dependency hoisting can accidentally expose
transitive dependencies.

pnpm's default isolated dependency layout helps prevent
accidental access to undeclared dependencies.

## Comparison

| Feature              | npm                             | pnpm                             |
| -------------------- | ------------------------------- | -------------------------------- |
| Lockfile             | package-lock.json               | pnpm-lock.yaml                   |
| Storage              | Project installations and cache | Shared content-addressable store |
| Dependency layout    | Hoisted by default              | Isolated by default              |
| Workspace support    | Yes                             | Yes                              |
| Disk efficiency      | Good                            | Generally higher                 |
| Dependency isolation | Less strict by default          | Stricter by default              |

## Common Commands

| Operation              | npm                       | pnpm                   |
| ---------------------- | ------------------------- | ---------------------- |
| Initialize             | npm init                  | pnpm init              |
| Install                | npm install               | pnpm install           |
| Add package            | npm install fastify       | pnpm add fastify       |
| Development dependency | npm install -D typescript | pnpm add -D typescript |
| Remove package         | npm uninstall fastify     | pnpm remove fastify    |
| Run script             | npm run dev               | pnpm dev               |
| Execute binary         | npm exec                  | pnpm exec              |

## Why We Selected pnpm

- Efficient disk utilization.
- Strong workspace support.
- Strict dependency management.
- Convenient package filtering.
- Reproducible dependency installations.
- Suitable for monorepo-based applications.

## Interview Questions

1. What is a content-addressable store?
2. What is the difference between hard links and symbolic links?
3. What are phantom dependencies?
4. How does pnpm reduce disk usage?
5. Why should lockfiles be committed?
6. How does pnpm manage monorepo dependencies?
