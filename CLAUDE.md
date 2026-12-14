# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

React 19, TypeScript (strict), Vite, React Router 8, SWR, Vitest with Testing Library. Node.js 22.22 or newer. Deployed on Vercel from `main`.

## Commands

```bash
npm i              # install dependencies
npm run dev        # dev server on http://localhost:3000
npm run check      # type check
npm run lint       # ESLint
npm run format     # format all files with Prettier
npm run format:check   # report unformatted files
npm run build      # production build (does not type check)
npm run serve      # preview the production build
npm run test:run   # all tests once
npm run coverage   # tests with coverage, lcov report in coverage/

npx vitest run <file>           # one test file
npx vitest run -t "<name>"      # tests matching a name
```

## Conventions

- Import routing from `react-router`, not `react-router-dom`.
- Styles go in the global `src/styles.css`. Check it for an existing class before adding one.
- `test`, `expect` and `vi` are test globals; jest-dom matchers are already set up.
- Format according to `.prettierrc.json`.

## Off limits

- Never use `npm test`, which starts watch mode. Run `npm run test:run`.
- Never change a test to make it pass.
- Never lower a threshold or disable a rule to make a check green.
- Only do what the current issue asks for.
- Do not read, list or summarise `.github/templates/`, `.github/scripts/` or this repo's GitHub issues unless asked about a specific one.
- Do not read or commit `.env` or `.env.*` files.
