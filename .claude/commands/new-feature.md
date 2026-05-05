# /new-feature

Scaffold a new end-to-end feature across the backend and frontend.

## Usage

```
/new-feature <feature-name>
```

Example: `/new-feature annotation-export`

## What this command does

1. **Clarify scope** — Ask the user for a one-paragraph description of the feature: what users can do, which domain objects are involved, and any constraints.

2. **Draft the contract** — Propose the new or modified endpoints in `contracts/proposals/from-backend.md`. Cover:
   - URL, method, request body, response shape
   - Auth requirements
   - Error cases

3. **Backend tasks** — Delegate to the `backend` agent:
   - New/updated Pydantic schemas
   - Service function(s)
   - Route handler(s)
   - Migration if models change
   - Integration tests

4. **Frontend tasks** — Delegate to the `frontend` agent:
   - API client update (`npm run generate-api`)
   - React Query hook(s)
   - Component(s)
   - Route registration if new page
   - Component tests

5. **Quality check** — Invoke the `quality` agent to verify contract ↔ implementation alignment.

## Checklist output

At the end, print a checklist so the user can track what was completed vs still needed.
