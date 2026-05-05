# /sync-contracts

Merge pending contract proposals into the canonical API spec and validate consistency.

## Usage

```
/sync-contracts
```

## What this command does

1. **Read proposals** — Load all files in `contracts/proposals/`:
   - `from-backend.md`
   - `from-frontend.md`
   - `from-quality.md`

2. **Detect conflicts** — Flag any proposals that contradict each other (e.g., different request shapes for the same endpoint). Present conflicts to the user and ask which proposal wins before merging.

3. **Merge into api.yaml** — Incorporate approved proposals into `contracts/api.yaml`:
   - Add new paths/operations
   - Update changed schemas
   - Bump the spec `info.version` (patch for additive, minor for new endpoints, major for breaking)

4. **Validate the result** — Check the merged `api.yaml` is valid OpenAPI 3.1.

5. **Clear proposals** — Empty the merged proposal files (leave headers intact).

6. **Report** — Print a summary of what changed in `api.yaml`.

## Notes

- Never auto-merge a breaking change (removing a field, changing a type) — always ask the user first
- If a proposal file is empty, skip it silently
