# Testing anti-patterns

Read this before adding a mock, a stub or a test helper. Each pattern below produces tests that pass while proving nothing about the real code.

## 1. Asserting on the mock

```typescript
// Bad — passes because the mock exists
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});

// Good — the real sidebar
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});
```

Ask: would this assertion still pass if the real code were broken? If so, it tests the mock. Unmock the collaborator, or assert on what the unit under test does with it.

## 2. Test-only methods in production code

```typescript
// Bad — destroy() exists only for afterEach
class Session {
  async destroy() {
    await this.workspaceManager?.destroyWorkspace(this.id);
  }
}

// Good — cleanup lives with the tests (test-utils/session.ts)
export async function cleanupSession(session: Session) {
  const workspace = session.getWorkspaceInfo();
  if (workspace) await workspaceManager.destroyWorkspace(workspace.id);
}
```

A method only tests call is a public API nobody designed, and it can be called in production by accident. Put it in test utilities.

## 3. Mocking without knowing what the real thing does

```typescript
// Bad — the mocked call is the one that writes the config this test relies on
vi.mock('ToolCatalog', () => ({
  discoverAndCacheTools: vi.fn().mockResolvedValue(undefined),
}));
await addServer(config);
await addServer(config); // should throw "duplicate" — never does

// Good — mock only the slow part, below the behaviour under test
vi.mock('MCPServerManager'); // server start-up only
await addServer(config);     // config written
await addServer(config);     // duplicate detected
```

Before mocking a method, list its side effects and check whether the test depends on any of them. When unsure, run the test against the real implementation first, then mock the slow or external part at the lowest level that works.

## 4. Partial mock data

```typescript
// Bad — only the fields this test reads
const response = { status: 'success', data: { userId: '123', name: 'Alice' } };

// Good — the shape the real API returns
const response = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 },
};
```

Code downstream may read the fields you left out: the test passes and the integration fails. Build mock data from the real schema or from a recorded response.

## 5. Mocks heavier than the test

Setup longer than the test body, a mock for everything the unit touches, tests that break whenever a mock changes: the test is now about the mocks. An integration test with real components is usually shorter and proves more.

## Quick check

| Symptom | Fix |
|---|---|
| Assertion targets a `*-mock` id or a stub's return value | Assert on real behaviour, or unmock |
| Method called only from test files | Move it to test utilities |
| "I'll mock it to be safe" | Understand the dependency first; mock the boundary only |
| Mock object with a handful of fields | Mirror the real structure |
| Mock setup is more than half of the test | Use real components |
