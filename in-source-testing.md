> Prompt: How do I accomplish in-source testing with Effect-TS and Vitest?

# In-Source Testing with Effect-TS and Vitest

In-source testing allows you to write tests directly alongside your implementation code, co-located within the same file. Here's how to set it up with Effect-TS and Vitest.

## 1. Configure Vitest for In-Source Testing

In your `vitest.config.ts` (or `vite.config.ts`), enable the `includeSource` option:

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    includeSource: ['src/**/*.{js,ts}'],
  },
  define: {
    // Tree-shake test code in production builds
    'import.meta.vitest': 'undefined',
  },
});
```

## 2. Add TypeScript Support

In your `tsconfig.json`, add the `import.meta.vitest` type reference:

```json
{
  "compilerOptions": {
    "types": ["vitest/importMeta"]
  }
}
```

## 3. Write In-Source Tests with Effect-TS

Now you can write tests directly in your source files using Effect-TS patterns:

```typescript
// src/services/user.ts
import { Effect, pipe } from "effect";

export class UserNotFoundError {
  readonly _tag = "UserNotFoundError";
  constructor(readonly userId: string) {}
}

export const getUser = (userId: string) =>
  pipe(
    Effect.succeed({ id: userId, name: "Alice" }),
    Effect.filterOrFail(
      (user) => user.id.length > 0,
      () => new UserNotFoundError(userId)
    )
  );

// In-source tests — stripped from production builds
if (import.meta.vitest) {
  const { it, expect, describe } = import.meta.vitest;

  describe("getUser", () => {
    it("should return a user for a valid ID", async () => {
      const result = await Effect.runPromise(getUser("123"));
      expect(result).toEqual({ id: "123", name: "Alice" });
    });

    it("should fail with UserNotFoundError for empty ID", async () => {
      const result = await Effect.runPromise(
        pipe(
          getUser(""),
          Effect.catchAll((error) => Effect.succeed(error))
        )
      );
      expect(result).toBeInstanceOf(UserNotFoundError);
    });
  });
}
```

## 4. Using `@effect/vitest` for Ergonomic Testing

If you're using the `@effect/vitest` package, you can leverage its helpers for more idiomatic Effect testing:

```typescript
// src/services/counter.ts
import { Effect, Ref } from "effect";

export const makeCounter = Effect.gen(function* () {
  const ref = yield* Ref.make(0);
  return {
    increment: Ref.update(ref, (n) => n + 1),
    get: Ref.get(ref),
  };
});

if (import.meta.vitest) {
  const { it } = await import("@effect/vitest");
  const { expect } = import.meta.vitest;

  it.effect("counter increments correctly", () =>
    Effect.gen(function* () {
      const counter = yield* makeCounter;
      yield* counter.increment;
      yield* counter.increment;
      const value = yield* counter.get;
      expect(value).toBe(2);
    })
  );
}
```

## 5. Testing with Layers and Services

```typescript
// src/services/database.ts
import { Effect, Context, Layer } from "effect";

export class Database extends Context.Tag("Database")<
  Database,
  { readonly query: (sql: string) => Effect.Effect<unknown[]> }
>() {}

export const findAll = (table: string) =>
  Effect.gen(function* () {
    const db = yield* Database;
    return yield* db.query(`SELECT * FROM ${table}`);
  });

if (import.meta.vitest) {
  const { it } = await import("@effect/vitest");
  const { expect } = import.meta.vitest;

  const TestDatabase = Layer.succeed(Database, {
    query: (_sql: string) => Effect.succeed([{ id: 1 }, { id: 2 }]),
  });

  it.effect("findAll returns rows", () =>
    Effect.gen(function* () {
      const rows = yield* findAll("users");
      expect(rows).toHaveLength(2);
    }).pipe(Effect.provide(TestDatabase))
  );
}
```

## 6. Tree-Shaking in Production

The `define: { 'import.meta.vitest': 'undefined' }` config ensures that the entire `if (import.meta.vitest)` block is dead-code eliminated during production builds, so your test code never ships to users.

## Key Benefits

- **Co-location**: Tests live next to the code they test, making it easy to keep them in sync.
- **Private access**: You can test private/unexported functions directly.
- **Zero overhead**: Test code is tree-shaken in production.
- **Fast feedback**: Run `vitest` and your in-source tests execute alongside regular test files.

## Running Tests

```bash
npx vitest        # Watch mode
npx vitest run    # Single run
```

Vitest will automatically discover and run both your regular `*.test.ts` files and any in-source tests defined via `import.meta.vitest`.
