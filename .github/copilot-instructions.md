## Quick context for AI coding agents

This is a small monorepo (Yarn workspaces) with two main packages:

- `packages/parser` — TypeScript implementation of the ERML parser (lexer, parsing pipeline, small API). Entry: `src/engine/index.ts`. Key files: `src/engine/lexer.ts`, `src/engine/parser/pipeline.ts`, `src/engine/parser/identifiers.ts`.
- `packages/visualizer` — React + Vite visualizer that embeds Monaco and depends on `@erml/parser`. Key files: `src/index.tsx`, `src/ERML.ts` (Monaco language config + tokenizer).

Data flow / why: The visualizer consumes ERML text, uses the `@erml/parser` to tokenize & parse it to an AST, then renders diagrams. The parser is intentionally small and exposes a single entry function (`ERMLParser` in `src/engine/index.ts`) and `API` on that export.

Project scripts and developer workflows

- Root: Yarn workspaces. Install dependencies at repo root (`yarn` or `npm install` depending on your package manager). The root `package.json` only contains formatting scripts.
- Parser package: `cd packages/parser` — build with `yarn build` (runs `tsc`), run tests with `yarn test` (Jest + ts-jest). There is a `watch` script for development (`tsc --watch`).
- Visualizer package: `cd packages/visualizer` — run dev server with `yarn dev` (Vite, default port configured to 8080), build with `yarn build`, preview with `yarn serve`.

Codebase-specific conventions & patterns for fixes/features

- Parsing pipeline: functions in `src/engine/parser/*` are small, composable pipeline steps. Pipeline functions take `(token, tokenIndex)` and return either a new index or `void`. Look for `walkPipeline` in `pipeline.ts`.
- Tokens: produced in `lexer.ts` as objects { value, position, line } — helpers assume tokens are not whitespace/comments (lexer filters). Use `stringLiteralRegexp` for string parsing.
- Error handling: parser throws `SyntaxError`, `ReferenceError`, `TypeError`, or `RangeError` with token position and line; prefer preserving those messages when modifying parser behavior.
- Export style: `packages/parser/src/engine/index.ts` uses CommonJS `export = ERMLParser` style; be careful when changing module boundaries or build outputs.

Integration points

- Visualizer imports the parser via package dependency (`@erml/parser`). When editing parser package, run a local build and ensure the visualizer picks the updated package (yarn workspaces or `yarn build` in parser + restart `yarn dev` in visualizer).
- Monaco language rules live in `packages/visualizer/src/ERML.ts` — if you change token names/keywords in the parser, keep Monaco rules in sync.

Tests and quick checks

- Parser tests: `packages/parser` uses Jest. Look in `packages/parser/src/tests` for spec examples that show expected AST shapes. Run `yarn test` in that package.
- Visual smoke test: run `yarn dev` in `packages/visualizer` and open http://localhost:8080 to verify editor + AST viewer.

Where to look for examples

- Parsing entry and API: `packages/parser/src/engine/index.ts`
- Lexer/token format: `packages/parser/src/engine/lexer.ts`
- Pipeline control flow: `packages/parser/src/engine/parser/pipeline.ts`
- Editor and Monaco config: `packages/visualizer/src/ERML.ts` and `packages/visualizer/src/index.tsx`

If anything in this file is unclear or missing, tell me which area (parser internals, visualizer setup, build/test workflow) you want expanded and I will iterate.
