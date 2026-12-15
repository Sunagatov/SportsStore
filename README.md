<div align="center">
  <h1>Sports Store</h1>
  <p><strong>🏪 Explore the starter components, routing and build configuration of an early Angular storefront.</strong></p>
  <p>
    <a href="#repository-map">🗂️ Repository map</a> ·
    <a href="#toolchain-status">🧰 Toolchain</a> ·
    <a href="https://github.com/Sunagatov/SportsStoreDraft">🛒 Cart exercise</a> ·
    <a href="https://github.com/Sunagatov/SportsStore/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="package.json"><img alt="Angular" src="https://img.shields.io/badge/Angular-B42348?style=flat-square"></a>
    <a href="package.json"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2019 project.** The instructions use the original toolchain. Use an isolated local environment.

## 🧭 Two storefront exercises

| If you want to study… | Start with… |
| --- | --- |
| How Angular connects the root component to its module | [Root component](src/app/app.component.ts) and [application module](src/app/app.module.ts) |
| How browser navigation is configured | [Routing module](src/app/app-routing.module.ts) |
| How the cart and checkout work | [SportsStoreDraft](https://github.com/Sunagatov/SportsStoreDraft) |

Read the [toolchain notes](#toolchain-status) before installing dependencies. The starter mixes two generations of Angular tooling.

## Current state

The repository contains an Angular starter component, routing/module files and
development-server configuration. It does not yet implement a working product
catalogue, cart or checkout.

## Repository map

| File or directory | Purpose |
| --- | --- |
| [src/app](src/app) | Starter Angular components and routing |
| [package.json](package.json) | Angular 2.2, TypeScript 2.0 and lite-server scripts |
| [angular.json](angular.json) | Angular CLI workspace configuration |
| [tsconfig.json](tsconfig.json) | TypeScript compilation settings |
| [index.html](index.html) | Root development page |

## Development commands

The checked-in npm scripts are:

```bash
npm install
npm start
```

`npm start` runs the TypeScript watcher and lite-server concurrently.
`npm run tsc` invokes the TypeScript compiler directly.

## Toolchain status

The dependency manifest uses Angular 2.2/TypeScript 2.0, while parts of the source
and workspace configuration come from a later Angular CLI scaffold. The
`postinstall` script also expects a typings configuration that is not included.
These pieces need to be reconciled before this checkout can be treated as a
reproducible application; the commands above describe the existing scripts.
