# Web verification

`verify` is a `package.json` script chaining `typecheck`, `lint`, `format:check`, `test` and `test:e2e`, using TypeScript, ESLint, Prettier, Vitest and Playwright.

Scaffold the app with the framework's official create command and its no-prompt flags.

- Playwright runs headless, with the HTML reporter set to `open: 'never'` so a failure writes a report and opens nothing.
- Its config starts the dev server on a free port and stops it when the run ends.
- A first smoke test loads the home page.

Commit linting uses husky: `.husky/commit-msg` runs `npx commitlint --edit $1`. Install `@commitlint/cli`, `@commitlint/config-angular` and `husky` as dev dependencies, then run `npm run prepare`.
