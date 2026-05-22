> Prompt: This may seem like a weird question but is there any way to put the tests next to the code instead of in separate files?

That's not a weird question at all! It's actually a practice some developers prefer — co-locating tests with implementation code. There are several ways to achieve this, depending on your tooling and preferences.

## Options for Co-locating Tests with Code

### 1. Vitest's `in-source testing`

This is the most direct solution. Vitest natively supports **in-source testing**, which lets you write tests directly in your implementation files:

```typescript
// src/services/UserRepository.ts
import { Effect, Context, Layer } from "effect"

export class UserNotFound {
  readonly _tag = "UserNotFound"
  constructor(readonly id: string) {}
}

export class UserRepository extends Context.Tag("UserRepository")<
  UserRepository,
  {
    readonly findById: (id: string) => Effect.Effect<User, UserNotFound>
  }
>() {}

export const LiveUserRepository = Layer.succeed(UserRepository, {
  findById: (id) =>
    id === "123"
      ? Effect.succeed({ id: "123", name: "Alice" })
      : Effect.fail(new UserNotFound(id))
})

// 👇 Tests live right here, next to the code
if (import.meta.vitest) {
  const { it, expect } = import.meta.vitest

  it("should find a user by id", async () => {
    const program = Effect.gen(function* () {
      const repo = yield* UserRepository
      const user = yield* repo.findById("123")
      return user
    }).pipe(Effect.provide(LiveUserRepository))

    const result = await Effect.runPromise(program)
    expect(result.name).toBe("Alice")
  })

  it("should fail with UserNotFound for unknown id", async () => {
    const program = Effect.gen(function* () {
      const repo = yield* UserRepository
      return yield* repo.findById("nonexistent")
    }).pipe(Effect.provide(LiveUserRepository))

    await expect(Effect.runPromise(program)).rejects.toThrow()
  })
}
```

#### Vitest Configuration

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config"

export default defineConfig({
  define: {
    "import.meta.vitest": "undefined" // strips tests from production builds
  },
  test: {
    includeSource: ["src/**/*.ts"] // tells Vitest to look for in-source tests
  }
})
```

**Key benefit:** The `import.meta.vitest` block is **completely removed** from production builds via the `define` config, so there's zero runtime cost.

### 2. Using `@effect/vitest` with In-Source Testing

You can combine Effect's test helpers with in-source testing, though you'll need to use `Effect.runPromise` manually since `it.effect` comes from the `@effect/vitest` wrapper:

```typescript
// src/services/EmailService.ts
import { Effect, Layer, Ref } from "effect"

export class EmailService extends Context.Tag("EmailService")<
  EmailService,
  {
    readonly send: (to: string, body: string) => Effect.Effect<void>
  }
>() {}

export const makeTestEmailService = Effect.gen(function* () {
  const sent = yield* Ref.make<Array<{ to: string; body: string }>>([])
  return {
    service: EmailService.of({
      send: (to, body) => Ref.update(sent, (arr) => [...arr, { to, body }])
    }),
    sent
  }
})

if (import.meta.vitest) {
  const { it, expect } = import.meta.vitest

  it("should track sent emails", async () => {
    const program = Effect.gen(function* () {
      const { service, sent } = yield* makeTestEmailService
      yield* service.send("alice@example.com", "Hello!")
      yield* service.send("bob@example.com", "Hi!")
      return yield* Ref.get(sent)
    })

    const result = await Effect.runPromise(program)
    expect(result).toHaveLength(2)
    expect(result[0].to).toBe("alice@example.com")
  })
}
```

### 3. `.test.ts` Files as Siblings (Co-located but Separate)

If in-source testing feels too coupled, a middle ground is placing test files **next to** the source files:

```
src/
  services/
    UserRepository.ts
    UserRepository.test.ts    ← right next to it
    EmailService.ts
    EmailService.test.ts      ← right next to it
```

Configure Vitest to find them:

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    include: ["src/**/*.test.ts"]
  }
})
```

## Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **In-source (`import.meta.vitest`)** | Maximum locality; you see tests while editing code; encourages small focused tests | File can get long; only works with Vitest; unfamiliar to some teams |
| **Co-located `.test.ts` files** | Clear separation; works with any test runner; easy to exclude from builds | Still requires switching files (though they're adjacent) |
| **Separate `tests/` directory** | Clean source tree; conventional | Tests are far from code; harder to maintain in sync |

## My Recommendation for Effect-TS TDD

The **in-source testing** approach works particularly well with Effect-TS because:

1. **Services are small and focused** — Effect encourages small, composable services, so files stay manageable even with tests included.
2. **Immediate feedback** — When you change a service interface, the test is *right there* reminding you what behavior you promised.
3. **Test layers as documentation** — Having the test implementation next to the real implementation shows readers exactly how the service is meant to be used.

It aligns beautifully with the TDD philosophy: the test *is* part of the code, not an afterthought living in a distant directory.
