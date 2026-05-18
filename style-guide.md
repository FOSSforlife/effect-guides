(Effect-TS style guide based on [my preferred standards](https://github.com/FOSSforlife/writings/blob/main/coding%20style.md))

## 1. Generators Over Pipes — Almost Everywhere

Their first principle is **conciseness before unreadability**. This person would almost certainly gravitate heavily toward Effect's generator syntax over pipe chains, because it dramatically reduces nesting and reads like imperative code:

```typescript
// They would HATE this:
const program = pipe(
  getUser(id),
  Effect.flatMap((user) =>
    pipe(
      getOrders(user.id),
      Effect.flatMap((orders) =>
        pipe(
          calculateTotal(orders),
          Effect.map((total) => ({ user, orders, total }))
        )
      )
    )
  )
)

// They would STRONGLY prefer this:
const program = Effect.gen(function* () {
  const user = yield* getUser(id)
  const orders = yield* getOrders(user.id)
  const total = yield* calculateTotal(orders)
  return { user, orders, total }
})
```

The generator style is more concise, reads top-to-bottom, and **describes what the app does and why** — their second principle. It looks like pseudocode for the business logic.

## 2. Thin, Descriptive Service Interfaces

They'd want services to act as a **vocabulary for the domain** — short, self-documenting, no ambiguity about what they do:

```typescript
class OrderService extends Context.Tag("OrderService")<
  OrderService,
  {
    readonly getByUser: (userId: string) => Effect.Effect<Order[], OrderNotFound>
    readonly calculateTotal: (orders: Order[]) => Effect.Effect<number, never>
  }
>() {}
```

No extra methods "just in case." Each method name reads like a sentence. The typed error channel documents **why** something might fail.

## 3. One Canonical Project Structure

Given their "one correct way" principle, they'd likely push for a rigid, documented project layout and resist deviation:

```
src/
├── services/          # Context.Tag definitions + implementations
│   ├── OrderService.ts
│   └── UserService.ts
├── policies/          # Retries, timeouts, schedules
│   └── retries.ts
├── programs/          # Composed business logic (gen functions)
│   └── processOrder.ts
├── layers/            # Wiring — one file, one dependency graph
│   └── main.ts
└── index.ts           # Only entry point: Layer.launch or runPromise
```

They'd want a **style guide** that says: "Services go here. Composition goes here. Layers are assembled here. No exceptions."

## 4. Layers Assembled in One Place

They'd resist scattering `Layer.provide` throughout the codebase. Instead, they'd want a single composition root — one place where the dependency graph is visible:

```typescript
// layers/main.ts — THE source of truth
const MainLive = OrderServiceLive.pipe(
  Layer.provideMerge(UserServiceLive),
  Layer.provideMerge(DatabaseLive),
  Layer.provideMerge(HttpClientLive)
)

// index.ts
program.pipe(Effect.provide(MainLive), Effect.runPromise)
```

This satisfies **"code should describe what the app does"** — you can look at one file and see the entire application's dependency tree.

## 5. Aggressive Wrapping of Verbose Patterns

Wherever Effect's verbosity leaks into business logic, this person would extract it into named helpers that read like domain language:

```typescript
// Instead of inline retry + timeout everywhere:
const withStandardResilience = <A, E, R>(
  effect: Effect.Effect<A, E, R>
) =>
  effect.pipe(
    Effect.retry(retryPolicy),
    Effect.timeout("5 seconds"),
    Effect.withSpan("resilient-call")
  )

// Usage becomes one line:
const orders = yield* withStandardResilience(getOrders(userId))
```

## 6. Minimal, Opinionated Error Types

They'd define a small, closed set of domain errors and resist proliferation:

```typescript
class NotFound extends Data.TaggedError("NotFound")<{ entity: string; id: string }> {}
class ValidationError extends Data.TaggedError("ValidationError")<{ message: string }> {}
class ExternalServiceError extends Data.TaggedError("ExternalServiceError")<{ cause: unknown }> {}
```

Three errors. Maybe five. Not fifteen. **One correct way.**

---

## Summary Philosophy

This person would essentially try to make Effect **disappear** into the background — using it as plumbing that enforces correctness, while keeping the surface-level code looking like a concise, readable description of business logic. Generators for flow, services for vocabulary, layers assembled once, verbosity hidden behind named abstractions.

They'd treat Effect the way they described transpilers: **let it do the heavy lifting, so the code you read feels like an extension of your thinking.**
