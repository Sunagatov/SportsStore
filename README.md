# Sports Store

An early Angular storefront scaffold retained as a frontend learning project.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>

## Current state

The repository contains an Angular starter component, routing/module files and
development-server configuration. It does not yet implement a working product
catalogue, cart or checkout.

For the more developed catalogue/cart exercise, see
[SportsStoreDraft](https://github.com/Sunagatov/SportsStoreDraft).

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

## ☕ Support the project

If this project helps you learn or build, you can support its development.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>
