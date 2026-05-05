# Code Style

## General

- No comments that explain *what* the code does — names should do that
- Comments only for non-obvious *why*: hidden constraints, workarounds, domain invariants
- No dead code, no `TODO` comments committed to main — use issues instead
- Functions do one thing; if you need "and" in the name, split it

## Python (backend)

- Formatter: `ruff format` (Black-compatible)
- Linter: `ruff check` — all rules enabled, project-level exceptions in `pyproject.toml`
- Type hints on every function signature; `mypy --strict` must pass
- `async def` for all route handlers and service functions
- Prefer `dataclasses` or Pydantic models over plain dicts for structured data
- No mutable default arguments
- Imports order: stdlib → third-party → local (ruff handles this)

### Naming

| Construct | Style |
|-----------|-------|
| Variables, functions | `snake_case` |
| Classes | `PascalCase` |
| Constants | `UPPER_SNAKE_CASE` |
| Private helpers | `_leading_underscore` |
| Pydantic models | `<Resource>Create`, `<Resource>Read`, `<Resource>Update` |

## TypeScript (frontend)

- Formatter: Prettier (`.prettierrc` in `frontned/`)
- Linter: ESLint with `@typescript-eslint` strict rules
- No `any`; no `as unknown as T` casting; no `// @ts-ignore`
- `interface` for object shapes, `type` for unions/intersections/aliases
- `const` by default; `let` only when reassignment is genuinely needed
- React components: function declarations (not arrow functions at top level)
- Hooks: named exports, file named `use<Name>.ts`

### Naming

| Construct | Style |
|-----------|-------|
| Variables, functions | `camelCase` |
| React components | `PascalCase` |
| Types, interfaces | `PascalCase` |
| Constants | `UPPER_SNAKE_CASE` |
| CSS class helpers | `camelCase` (Tailwind via `clsx`) |
| Files | `kebab-case.tsx` for components, `camelCase.ts` for non-components |

## Commit Messages

Format: `<type>(<scope>): <subject>`

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`
Scope: `backend`, `frontend`, `contracts`, `db`, `infra`

Example: `feat(backend): add slide status polling endpoint`
