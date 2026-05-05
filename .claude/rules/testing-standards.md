# Testing Standards

## Principles

- Tests verify behavior, not implementation details
- A test that passes when the feature is broken is worse than no test
- Prefer integration tests over unit tests for backend routes
- Prefer component tests over E2E tests for UI behavior

## Backend

### What to test

- Every route: happy path + common error cases (404, 401, 403, 400)
- Service functions with complex logic: pure unit tests
- Database queries with joins or aggregations: integration tests against real Postgres

### What not to test

- SQLAlchemy internals
- Pydantic validation (it's already tested by the library)
- Framework plumbing (dependency injection wiring)

### Fixtures and factories

- All test data created via `factory-boy` factories, never hand-crafted dicts
- DB session rolls back after each test (no truncation, no test ordering dependencies)
- Secrets and env vars provided via `pytest-env` or `.env.test`

```python
# Good
async def test_get_slide_returns_404_for_unknown_id(client, auth_headers):
    response = await client.get("/api/v1/slides/nonexistent-id", headers=auth_headers)
    assert response.status_code == 404
    assert response.json()["code"] == "SLIDE_NOT_FOUND"
```

## Frontend

### What to test

- Custom hooks: all state transitions and side effects
- Components with user interaction: clicks, form submission, keyboard navigation
- Error and loading states
- Conditional rendering based on data

### What not to test

- Styling (Tailwind class names)
- React internals
- Third-party library behavior (OpenSeadragon, React Query internals)

### MSW setup

All API calls mocked via MSW handlers in `src/tests/handlers.ts`. Import and override per-test when needed.

```typescript
// Good
it('shows error message when slide fetch fails', async () => {
  server.use(
    http.get('/api/v1/slides/:id', () => new HttpResponse(null, { status: 404 }))
  )
  render(<SlideDetail slideId="abc" />)
  expect(await screen.findByText(/not found/i)).toBeInTheDocument()
})
```

## Coverage

Run coverage in CI only. Do not gate individual commits on coverage numbers — gate on meaningful test presence for new features.

Coverage reports: `pytest --cov=app` / `vitest --coverage`
