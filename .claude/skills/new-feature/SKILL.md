# Skill: new-feature

Invoke the `/new-feature` command workflow as a reusable skill.

## Trigger

When the user says something like:
- "add a new feature for X"
- "build the X feature"
- "implement X end-to-end"
- `/new-feature X`

## Behavior

Execute the steps defined in `.claude/commands/new-feature.md`.

Coordinate agents in this order:
1. Draft contract proposal (quality agent or inline)
2. Backend agent (in `backend/` worktree)
3. Frontend agent (in `frontned/` worktree)
4. Quality agent (root, cross-check)

## Inputs

- `feature_name` — short kebab-case name for the feature
- `description` — optional one-paragraph description; if missing, ask before proceeding

## Outputs

- Updated `contracts/api.yaml` (or a proposal in `contracts/proposals/`)
- Backend route + service + migration
- Frontend hook + component
- Tests for both layers
- A printed checklist of completed items
