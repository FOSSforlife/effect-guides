> Prompt: Write a detailed introduction and guide to Effect-TS, with persuasion based on these [principles](https://github.com/FOSSforlife/writings/blob/main/coding%20style.md):
> 
> - Code should describe what the app does and why.
> - Whenever possible, code should be written as reusable deep modules that compose together in flexible ways. (These modules should be rigorously tested and handle all edge cases, so that the developer composing them together can have fun and stay safe.)
> - There should be generally one correct way to do something, as defined in a style guide, community best practices, the standard library, or in the language itself. (This reduces decision fatigue when writing code, and reduces context switching when reading code.)

# Effect-TS: A Complete Guide

## Introduction

TypeScript has a problem. Despite its powerful type system, the ecosystem remains fragmented. There are dozens of ways to handle errors, manage async operations, perform dependency injection, retry failed requests, or compose business logic. Every team reinvents the wheel, every codebase reads differently, and developers spend as much time choosing *how* to do something as they do actually doing it.

**Effect-TS** is a comprehensive standard library for TypeScript that solves this by providing one coherent, composable, and type-safe way to build applications. It is not a framework—it doesn't tell you what to build. It is a *system of deep modules* that snap together like precision-engineered components, letting you describe *what* your application does and *why*, rather than getting lost in *how*.

---

## Why Effect-TS?

### Principle 1: Code Should Describe What the App Does and Why

Consider a typical piece of business logic in vanilla TypeScript:

```typescript
async function processOrder(orderId: string): Promise<Order> {
  let order: Order;
  try {
    order = await db.query(`SELECT * FROM orders WHERE id = $1`, [orderId]);
  } catch (e) {
    logger.error("Failed to fetch order", e);
    throw new Error("Database error");
  }

  if (!order) {
    throw new Error("Order not found");
  }

  let payment: PaymentResult;
  try {
    payment = await paymentGateway.charge(order.amount, order.customerId);
  } catch (e) {
    if (e instanceof RateLimitError) {
      await sleep(1000);
      payment = await paymentGateway.charge(order.amount, order.customerId);
    } else {
      throw e;
    }
  }

  try {
    await emailService.sendReceipt(order.customerId, payment.receiptId);
  } catch (e) {
    logger.warn("Failed to send receipt, continuing anyway", e);
  }

  return { ...order, status: "completed", paymentId: payment.id };
}
```

What does this code *do*? Somewhere in the noise of try/catch blocks, null checks, manual retries, and logging, there's a simple story: fetch an order, charge the customer, send a receipt, and return the completed order. But that story is buried under mechanical error-handling boilerplate.

Now here's the same logic in Effect-TS:

```typescript
import { Effect, pipe } from "effect"

const processOrder = (orderId: string) =>
  pipe(
    // Fetch the order from the database
    OrderRepo.findById(orderId),

    // Charge the customer, retrying once on rate limit
    Effect.flatMap((order) =>
      pipe(
        PaymentGateway.charge(order.amount, order.customerId),
        Effect.retry({ times: 1, filter: (e) => e._tag === "RateLimitError" }),
        Effect.map((payment) => ({ order, payment }))
      )
    ),

    // Send receipt (failures here are non-critical)
    Effect.tap(({ order, payment }) =>
      pipe(
        EmailService.sendReceipt(order.customerId, payment.receiptId),
        Effect.catchAll(() => Effect.void)
      )
    ),

    // Produce the final result
    Effect.map(({ order, payment }) => ({
      ...order,
      status: "completed" as const,
      paymentId: payment.id,
    }))
  )
```

This code reads like a description of *what happens* and *why*. The retry policy is declared, not manually implemented. The "non-critical" nature of the email step is expressed through `catchAll(() => Effect.void)`. Dependencies are referenced by name, not imported as concrete instances. The *intent* is front and center.

### Principle 2: Reusable Deep Modules That Compose Flexibly

Effect-TS is built on the concept of **deep modules**: components with simple interfaces that hide significant internal complexity. Each module in Effect handles all edge cases internally so that *you* don't have to when composing them.

Consider `Effect.retry`:

```typescript
Effect.retry({
  times: 3,
  delay: "exponential",
  filter: (error) => error._tag === "TransientError",
  schedule: Schedule.exponential("100 millis").pipe(
    Schedule.jittered,
    Schedule.compose(Schedule.elapsed.pipe(Schedule.whileOutput(Duration.lessThan("30 seconds"))))
  ),
})
```

Behind this simple, declarative interface:
- It tracks the number of attempts.
- It computes exponential backoff with jitter.
- It respects a maximum elapsed time.
- It only retries errors that match a predicate.
- It properly propagates interruption signals.
- It integrates with the fiber runtime for non-blocking sleep.
- It works identically whether the underlying effect is sync, async, or streaming.

You don't need to understand *any* of that to use it correctly. The module is deep: a small surface area hiding enormous, battle-tested internal machinery.

This is true across the entire library:
- **`Stream`** handles backpressure, chunking, resource cleanup, and error propagation behind a simple push/pull interface.
- **`Layer`** manages dependency construction, scoped resource lifetimes, and memoization behind a declarative dependency graph.
- **`Schema`** handles encoding, decoding, validation, error formatting, and type derivation behind a single schema declaration.

### Principle 3: One Correct Way to Do Things

In the broader TypeScript ecosystem, you might:
- Handle errors with try/catch, Result types, or union returns
- Do dependency injection with InversifyJS, tsyringe, constructor injection, or module-level imports
- Manage concurrency with raw Promises, RxJS, async generators, or custom queues
- Validate data with Zod, Joi, io-ts, Yup, or Ajv
- Retry with axios-retry, p-retry, cockatiel, or hand-written loops

Effect-TS provides **one answer** for each of these concerns—and they all work together seamlessly because they share the same underlying algebra:

| Concern | Effect's Answer |
|---------|----------------|
| Error handling | Typed errors in the `Effect<A, E, R>` channel |
| Dependency injection | `Context` + `Layer` |
| Concurrency | `Fiber` + structured concurrency primitives |
| Data validation | `Schema` |
| Retries & scheduling | `Schedule` |
| Streaming | `Stream` / `Sink` / `Channel` |
| Resource management | `Scope` |
| Observability | Built-in tracing, metrics, and logging |
| Configuration | `Config` |
| Pub/sub & queues | `PubSub` / `Queue` |
| Caching | `Cache` / `Request` batching |

When your whole team uses Effect, there is *one* way errors are represented, *one* way services are injected, *one* way retries are expressed. Code reviews become faster. Onboarding becomes smoother. Reading a colleague's module feels like reading your own, because the idioms are shared.

---

## Core Concepts

### The `Effect` Type

The foundational type in Effect-TS is:

```typescript
Effect<Success, Error, Requirements>
```

- **`Success`** (`A`): The type of the value produced on success.
- **`Error`** (`E`): The type of *expected* errors that can occur (defaults to `never`).
- **`Requirements`** (`R`): The services/dependencies needed to run this effect (defaults to `never`).

An `Effect` is a *description* of a program. It does nothing until you run it. This is the key insight: by separating description from execution, you gain the ability to transform, compose, retry, race, and test programs without actually performing side effects.

```typescript
// This does NOT make an HTTP request. It describes one.
const fetchUser: Effect<User, HttpError | ParseError, HttpClient> =
  pipe(
    HttpClient.get("https://api.example.com/user/1"),
    Effect.flatMap((response) => Schema.decodeUnknown(User)(response.json))
  )
```

### Creating Effects

```typescript
import { Effect } from "effect"

// From a pure value
const succeed: Effect<number> = Effect.succeed(42)

// From an error
const fail: Effect<never, string> = Effect.fail("something went wrong")

// From a synchronous computation (may throw)
const sync: Effect<number, UnknownException> = Effect.try(() => JSON.parse(raw))

// From a synchronous computation with typed error
const syncTyped: Effect<number, ParseError> = Effect.try({
  try: () => JSON.parse(raw),
  catch: (e) => new ParseError({ cause: e })
})

// From a Promise
const async: Effect<Response, HttpError> = Effect.tryPromise({
  try: () => fetch("https://api.example.com/data"),
  catch: (e) => new HttpError({ cause: e })
})

// From a callback-based API
const callbackBased: Effect<Buffer, NodeError> = Effect.async((resume) => {
  fs.readFile("data.txt", (err, data) => {
    if (err) resume(Effect.fail(new NodeError({ cause: err })))
    else resume(Effect.succeed(data))
  })
})
```

### Composing Effects with `pipe`

Effect-TS uses **pipeable APIs** extensively. The `pipe` function threads a value through a series of transformations from top to bottom:

```typescript
import { Effect, pipe } from "effect"

const program = pipe(
  Effect.succeed(5),               // Effect<number>
  Effect.map((n) => n * 2),        // Effect<number>
  Effect.flatMap((n) =>            // Effect<string, Error>
    n > 8
      ? Effect.succeed(`big: ${n}`)
      : Effect.fail(new Error("too small"))
  ),
  Effect.tap((s) =>                // Effect<string, Error> (value unchanged)
    Effect.log(`Result: ${s}`)
  )
)
```

Key combinators:
- **`Effect.map`**: Transform the success value (like `Array.map`).
- **`Effect.flatMap`**: Transform the success value into another Effect (sequencing).
- **`Effect.tap`**: Perform a side effect without changing the value.
- **`Effect.catchAll`**: Handle errors and recover.
- **`Effect.catchTag`**: Handle a specific tagged error.
- **`Effect.mapError`**: Transform the error channel.
- **`Effect.provide`**: Supply dependencies.

### Generator Syntax

For those who prefer imperative-looking code, Effect supports generator syntax that feels like async/await but with full type safety on errors and dependencies:

```typescript
const program = Effect.gen(function* () {
  const order = yield* OrderRepo.findById(orderId)
  const payment = yield* PaymentGateway.charge(order.amount, order.customerId)
  yield* EmailService.sendReceipt(order.customerId, payment.receiptId).pipe(
    Effect.catchAll(() => Effect.void)
  )
  return { ...order, status: "completed" as const, paymentId: payment.id }
})
```

`yield*` is the equivalent of `await`—it "unwraps" an Effect and gives you the success value. But unlike `await`, the TypeScript compiler tracks every possible error and every required dependency through the entire generator. If `OrderRepo.findById` can fail with `OrderNotFound`, the resulting program's error type will include `OrderNotFound`—without you writing a single type annotation.

### Typed Errors: Making Failure Explicit

In vanilla TypeScript, a function's thrown exceptions are invisible to the type system. Effect makes errors **first-class and typed**:

```typescript
import { Data, Effect } from "effect"

// Define typed errors using Data.TaggedError for discriminated unions
class OrderNotFound extends Data.TaggedError("OrderNotFound")<{
  readonly orderId: string
}> {}

class InsufficientFunds extends Data.TaggedError("InsufficientFunds")<{
  readonly available: number
  readonly required: number
}> {}

class PaymentDeclined extends Data.TaggedError("PaymentDeclined")<{
  readonly reason: string
}> {}

// The return type tells you EXACTLY what can go wrong:
// Effect<CompletedOrder, OrderNotFound | InsufficientFunds | PaymentDeclined, OrderRepo | PaymentGateway>
const processOrder = (orderId: string) =>
  Effect.gen(function* () {
    const order = yield* OrderRepo.findById(orderId)
    // ^-- may fail with OrderNotFound
    const payment = yield* PaymentGateway.charge(order.amount, order.customerId)
    // ^-- may fail with InsufficientFunds | PaymentDeclined
    return completedOrder(order, payment)
  })
```

You can then handle errors precisely:

```typescript
const handled = processOrder("abc-123").pipe(
  // Handle one specific error
  Effect.catchTag("OrderNotFound", (e) =>
    Effect.fail(new UserFacingError({ message: `Order ${e.orderId} does not exist` }))
  ),
  // Handle another
  Effect.catchTag("InsufficientFunds", (e) =>
    Effect.fail(new UserFacingError({ message: `Need ${e.required}, have ${e.available}` }))
  ),
  // Let PaymentDeclined propagate (it remains in the error type)
)
```

This is what it means for code to describe *what* the app does: the types tell you the full story—successes, failures, and dependencies—at a glance.

---

## Services and Dependency Injection

### Defining a Service

Services in Effect are defined as interfaces using `Context.Tag`. This creates a clean separation between *what* a service does and *how* it does it:

```typescript
import { Context, Effect, Layer } from "effect"

// 1. Define the service interface
class UserRepository extends Context.Tag("UserRepository")<
  UserRepository,
  {
    readonly findById: (id: string) => Effect.Effect<User, UserNotFound>
    readonly save: (user: User) => Effect.Effect<void, DatabaseError>
    readonly findByEmail: (email: string) => Effect.Effect<User | null>
  }
>() {}
```

### Using a Service

```typescript
// 2. Use the service in your program
const getUser = (id: string) =>
  Effect.gen(function* () {
    const repo = yield* UserRepository  // Access the service
    const user = yield* repo.findById(id)
    return user
  })

// The inferred type:
// Effect<User, UserNotFound, UserRepository>
//                             ^^^^^^^^^^^^^ -- requirement tracked!
```

Or more concisely using `Effect.andThen` / `Effect.flatMap` on the tag directly:

```typescript
const getUser = (id: string) =>
  UserRepository.pipe(
    Effect.flatMap((repo) => repo.findById(id))
  )
```

### Implementing a Service (Layer)

A `Layer` is a recipe for constructing a service. Layers are the *deep modules* of your dependency graph—they handle initialization, cleanup, and composition internally:

```typescript
// 3. Implement the service
const UserRepositoryLive = Layer.succeed(
  UserRepository,
  {
    findById: (id) =>
      Effect.tryPromise({
        try: () => prisma.user.findUniqueOrThrow({ where: { id } }),
        catch: () => new UserNotFound({ id }),
      }),
    save: (user) =>
      Effect.tryPromise({
        try: () => prisma.user.upsert({ where: { id: user.id }, create: user, update: user }),
        catch: (e) => new DatabaseError({ cause: e }),
      }),
    findByEmail: (email) =>
      Effect.tryPromise({
        try: () => prisma.user.findUnique({ where: { email } }),
        catch: (e) => new DatabaseError({ cause: e }),
      }).pipe(Effect.catchAll(() => Effect.succeed(null))),
  }
)
```

For services that require other services or manage resources:

```typescript
const UserRepositoryLive = Layer.effect(
  UserRepository,
  Effect.gen(function* () {
    const db = yield* DatabaseConnection  // Depend on another service
    const logger = yield* Logger

    return {
      findById: (id) =>
        Effect.gen(function* () {
          yield* logger.debug(`Finding user ${id}`)
          const result = yield* db.query("SELECT * FROM users WHERE id = $1", [id])
          if (!result) return yield* Effect.fail(new UserNotFound({ id }))
          return result as User
        }),
      save: (user) => db.query("INSERT INTO users ...", [user]),
      findByEmail: (email) => db.query("SELECT * FROM users WHERE email = $1", [email]),
    }
  })
)
```

### Composing Layers

Layers compose into a dependency graph. Effect resolves this graph, constructs services in the right order, shares instances where appropriate, and tears down resources when done:

```typescript
// Horizontal composition: provide independent services
const ServicesLayer = Layer.merge(
  UserRepositoryLive,
  PaymentGatewayLive,
  EmailServiceLive
)

// Vertical composition: feed one layer into another
const AppLayer = pipe(
  ServicesLayer,
  Layer.provide(DatabaseConnectionLive),  // Services need a DB connection
  Layer.provide(ConfigLive),              // DB connection needs config
)
```

### Running the Program

```typescript
import { Effect } from "effect"

const program = processOrder("order-123")

// Provide dependencies and run
const runnable = program.pipe(Effect.provide(AppLayer))

// Execute
Effect.runPromise(runnable)
  .then(console.log)
  .catch(console.error)

// Or in a main entry point:
const main = pipe(
  program,
  Effect.provide(AppLayer),
  Effect.tapError((e) => Effect.logError(`Order processing failed: ${e._tag}`)),
)

Effect.runFork(main)
```

---

## Error Handling Patterns

### The Error Channel Philosophy

Effect distinguishes between:
- **Expected errors** (in the `E` type parameter): Business logic failures you anticipate and handle (e.g., "user not found," "payment declined"). These are part of your domain.
- **Unexpected errors** (defects): Bugs, invariant violations, or truly unexpected crashes. These bypass the error channel and are treated as defects.

```typescript
// Expected error: part of the application's story
Effect.fail(new OrderNotFound({ orderId: "123" }))

// Unexpected error (defect): a bug, should never happen in correct code
Effect.die(new Error("Invariant violated: negative balance"))

// Or, orDie to convert expected errors to defects when you "know" they can't happen
dangerousOperation.pipe(Effect.orDie)
```

### Comprehensive Error Handling

```typescript
const robustProgram = processOrder(orderId).pipe(
  // Retry transient failures
  Effect.retry({
    times: 3,
    schedule: Schedule.exponential("200 millis"),
    while: (e) => e._tag === "DatabaseError",
  }),

  // Map domain errors to user-facing responses
  Effect.catchTags({
    OrderNotFound: (e) =>
      Effect.succeed({ status: 404, body: `Order ${e.orderId} not found` }),
    InsufficientFunds: (e) =>
      Effect.succeed({ status: 402, body: `Insufficient funds` }),
    PaymentDeclined: (e) =>
      Effect.succeed({ status: 400, body: `Payment declined: ${e.reason}` }),
  }),

  // Add timeout
  Effect.timeout("10 seconds"),

  // Log on any remaining failure
  Effect.tapError((e) =>
    Effect.logError("Unhandled error in processOrder").pipe(
      Effect.annotateLogs({ error: String(e), orderId })
    )
  ),
)
```

### `Effect.catchTags` — Exhaustive Error Handling

Because errors are tagged discriminated unions, `Effect.catchTags` lets you handle each error case explicitly. If you handle *all* of them, the resulting error type becomes `never`:

```typescript
// Before: Effect<Order, OrderNotFound | PaymentDeclined, Deps>
// After:  Effect<Order | ErrorResponse, never, Deps>
const fullyHandled = processOrder(orderId).pipe(
  Effect.catchTags({
    OrderNotFound: (e) => Effect.succeed(notFoundResponse(e)),
    PaymentDeclined: (e) => Effect.succeed(declinedResponse(e)),
  })
)
```

---

## Schema: Validation, Parsing, and Serialization

`@effect/schema` (now part of the `effect` package as `Schema`) replaces Zod, io-ts, and similar libraries. A single schema declaration gives you:
- Runtime validation
- Type derivation (no separate type definition needed)
- Encoding and decoding (bidirectional)
- Rich error messages
- Composability with the rest of Effect

```typescript
import { Schema } from "effect"

// Define a schema
const User = Schema.Struct({
  id: Schema.UUID,
  name: Schema.String.pipe(Schema.nonEmptyString()),
  email: Schema.String.pipe(Schema.pattern(/@/)),  // simple email check
  age: Schema.Number.pipe(Schema.int(), Schema.between(0, 150)),
  role: Schema.Literal("admin", "user", "moderator"),
  createdAt: Schema.DateFromString,  // Decodes ISO string → Date, Encodes Date → ISO string
})

// Derive the TypeScript type
type User = typeof User.Type
// {
//   id: string
//   name: string
//   email: string
//   age: number
//   role: "admin" | "user" | "moderator"
//   createdAt: Date
// }

// Decode unknown data (returns an Effect)
const parseUser = Schema.decodeUnknown(User)
// (input: unknown) => Effect<User, ParseError>

// Use it:
const program = Effect.gen(function* () {
  const raw = yield* HttpClient.get("/api/user/1").pipe(Effect.map((r) => r.json))
  const user = yield* parseUser(raw)
  return user
})
```

### Transformations and Branded Types

```typescript
const UserId = Schema.String.pipe(
  Schema.brand("UserId")
)
type UserId = typeof UserId.Type  // string & Brand<"UserId">

const PositiveAmount = Schema.Number.pipe(
  Schema.positive(),
  Schema.brand("PositiveAmount")
)

const CreateOrderRequest = Schema.Struct({
  customerId: UserId,
  items: Schema.NonEmptyArray(Schema.Struct({
    productId: Schema.String,
    quantity: Schema.Number.pipe(Schema.int(), Schema.positive()),
    unitPrice: PositiveAmount,
  })),
})
```

---

## Concurrency and Structured Concurrency

Effect provides **structured concurrency**, meaning that concurrent operations have well-defined lifetimes, proper cancellation semantics, and predictable error propagation.

### Running Effects Concurrently

```typescript
import { Effect } from "effect"

// Run effects in parallel, collect all results
const all = Effect.all([fetchUser(id), fetchOrders(id), fetchPreferences(id)], {
  concurrency: "unbounded"  // or a number like 5
})
// Effect<[User, Order[], Preferences], SomeError, SomeDeps>

// Race: first to succeed wins, losers are interrupted
const fastest = Effect.race(fetchFromCacheEffect, fetchFromDbEffect)

// forEach with controlled concurrency
const results = Effect.forEach(
  orderIds,
  (id) => processOrder(id),
  { concurrency: 10 }  // Process 10 at a time
)
```

### Fibers: Lightweight Concurrent Processes

Fibers are Effect's unit of concurrency—like green threads:

```typescript
const program = Effect.gen(function* () {
  // Fork a background task
  const fiber = yield* Effect.fork(longRunningTask)

  // Do other work...
  const result = yield* otherWork

  // Join (await) the fiber
  const taskResult = yield* Fiber.join(fiber)

  // Or interrupt it if no longer needed
  // yield* Fiber.interrupt(fiber)

  return { result, taskResult }
})
```

Structured concurrency guarantees: when a parent fiber is interrupted, all child fibers are interrupted too. No leaked background tasks, no orphaned goroutines.

---

## Resource Management with `Scope`

Effect's `Scope` ensures that resources (database connections, file handles, HTTP clients) are always properly released, even in the presence of errors or interruption:

```typescript
import { Effect } from "effect"

// Acquire a resource with guaranteed cleanup
const managedConnection = Effect.acquireRelease(
  // Acquire
  Effect.tryPromise(() => pool.connect()),
  // Release (always runs, even on error/interruption)
  (connection) => Effect.promise(() => connection.release())
)

// Use it in a scoped context
const program = Effect.scoped(
  Effect.gen(function* () {
    const conn = yield* managedConnection
    const result = yield* conn.query("SELECT * FROM users")
    return result
  })
)
// Connection is automatically released when the scope closes
```

Layers integrate with `Scope` naturally. A `Layer.scoped` will release its resources when the program exits:

```typescript
const DatabaseConnectionLive = Layer.scoped(
  DatabaseConnection,
  Effect.gen(function* () {
    const config = yield* Config
    const pool = yield* Effect.acquireRelease(
      Effect.promise(() => createPool(config.databaseUrl)),
      (pool) => Effect.promise(() => pool.end())
    )
    return { query: (sql, params) => Effect.tryPromise(() => pool.query(sql, params)) }
  })
)
```

---

## Scheduling and Retries

The `Schedule` module is a composable, declarative way to express retry policies, repetition patterns, and time-based logic:

```typescript
import { Effect, Schedule } from "effect"

// Retry with exponential backoff, jittered, up to 5 times
const retried = myEffect.pipe(
  Effect.retry(
    Schedule.exponential("100 millis").pipe(
      Schedule.jittered,
      Schedule.compose(Schedule.recurs(5))
    )
  )
)

// Repeat a polling effect every 5 seconds
const polling = checkStatus.pipe(
  Effect.repeat(Schedule.spaced("5 seconds"))
)

// Complex schedule: exponential backoff capped at 30s, with max 10 retries,
// but only for transient errors, and stop after 5 minutes total
const productionRetry = Schedule.exponential("500 millis").pipe(
  Schedule.either(Schedule.spaced("30 seconds")),  // cap at 30s
  Schedule.compose(Schedule.recurs(10)),             // max 10 retries
  Schedule.compose(
    Schedule.elapsed.pipe(
      Schedule.whileOutput(Duration.lessThanOrEqualTo(Duration.minutes(5)))
    )
  )
)

const resilientOp = criticalOperation.pipe(
  Effect.retry({
    schedule: productionRetry,
    while: (e) => e._tag === "TransientError"
  })
)
```

---

## Observability: Logging, Metrics, and Tracing

Effect has built-in observability primitives. No third-party integration library required:

### Logging

```typescript
const program = Effect.gen(function* () {
  yield* Effect.log("Starting order processing")
  yield* Effect.logDebug("Fetching order details")
  const order = yield* fetchOrder(id)
  yield* Effect.logInfo("Order fetched successfully").pipe(
    Effect.annotateLogs({ orderId: order.id, amount: order.amount })
  )
  // ...
})

// Annotate all logs within a span
const annotated = program.pipe(
  Effect.annotateLogs({ requestId: "req-abc-123", userId: "user-456" })
)
```

### Tracing

```typescript
const processOrder = (id: string) =>
  Effect.gen(function* () {
    const order = yield* fetchOrder(id).pipe(Effect.withSpan("fetchOrder"))
    const payment = yield* chargeCustomer(order).pipe(Effect.withSpan("chargeCustomer"))
    yield* sendReceipt(order, payment).pipe(Effect.withSpan("sendReceipt"))
    return complete(order, payment)
  }).pipe(Effect.withSpan("processOrder", { attributes: { orderId: id } }))
```

Spans nest automatically. Plug in an OpenTelemetry exporter via a Layer and all your traces flow to Jaeger, Honeycomb, Datadog, etc.

### Metrics

```typescript
import { Metric } from "effect"

const orderCounter = Metric.counter("orders_processed")
const orderDuration = Metric.histogram("order_duration_ms", {
  boundaries: [10, 50, 100, 250, 500, 1000, 5000]
})

const processOrder = (id: string) =>
  actualProcessing(id).pipe(
    Metric.trackDuration(orderDuration),
    Effect.tap(() => Metric.increment(orderCounter)),
  )
```

---

## Testing

Because effects are *descriptions* (values), testing is straightforward. You simply provide mock implementations of your services:

```typescript
import { Effect, Layer } from "effect"
import { describe, it, expect } from "vitest"

// Create a test layer with mock implementations
const TestUserRepo = Layer.succeed(UserRepository, {
  findById: (id) =>
    id === "user-1"
      ? Effect.succeed({ id: "user-1", name: "Alice", email: "alice@example.com" })
      : Effect.fail(new UserNotFound({ id })),
  save: () => Effect.void,
  findByEmail: () => Effect.succeed(null),
})

const TestPaymentGateway = Layer.succeed(PaymentGateway, {
  charge: (amount, customerId) =>
    Effect.succeed({ id: "pay-1", receiptId: "receipt-1", amount }),
})

const TestLayer = Layer.merge(TestUserRepo, TestPaymentGateway)

describe("processOrder", () => {
  it("should complete successfully for a valid order", async () => {
    const result = await Effect.runPromise(
      processOrder("order-1").pipe(Effect.provide(TestLayer))
    )
    expect(result.status).toBe("completed")
    expect(result.paymentId).toBe("pay-1")
  })

  it("should fail with OrderNotFound for unknown orders", async () => {
    const exit = await Effect.runPromiseExit(
      processOrder("unknown").pipe(Effect.provide(TestLayer))
    )
    expect(exit._tag).toBe("Failure")
    // Inspect the error...
  })
})
```

No mocking libraries. No dependency injection containers with magic decorators. You just provide a different `Layer`. The program doesn't know or care whether it's running against Postgres or an in-memory stub—the `Effect<A, E, R>` type ensures the contract is honored.

---

## Streams

For data that arrives over time or in large volumes, `Stream` provides a lazy, pull-based, resource-safe abstraction:

```typescript
import { Stream, Effect, Schedule } from "effect"

// Create a stream from various sources
const numbers = Stream.range(1, 100)
const fromEffect = Stream.fromEffect(fetchCurrentPrice)
const repeated = Stream.repeatEffect(pollSensor).pipe(
  Stream.schedule(Schedule.spaced("1 second"))
)

// Transform streams
const pipeline = Stream.range(1, 1000000).pipe(
  Stream.filter((n) => n % 2 === 0),
  Stream.map((n) => n * n),
  Stream.grouped(100),           // Batch into chunks of 100
  Stream.mapEffect(
    (batch) => writeToDB(batch),
    { concurrency: 5 }           // Write 5 batches concurrently
  ),
  Stream.take(1000),             // Stop after 1000 results
)

// Run the stream
const result = await Effect.runPromise(
  Stream.runCollect(pipeline) // or Stream.runForEach, Stream.runFold, etc.
)
```

---

## Configuration

Effect's `Config` module provides a structured way to load configuration from environment variables, files, or other sources:

```typescript
import { Config, Effect, Layer } from "effect"

const AppConfig = Config.all({
  port: Config.number("PORT").pipe(Config.withDefault(3000)),
  databaseUrl: Config.string("DATABASE_URL"),
  logLevel: Config.literal("debug", "info", "warn", "error")("LOG_LEVEL").pipe(
    Config.withDefault("info")
  ),
  features: Config.all({
    emailEnabled: Config.boolean("FEATURE_EMAIL").pipe(Config.withDefault(true)),
    maxRetries: Config.number("MAX_RETRIES").pipe(Config.withDefault(3)),
  }),
})

type AppConfig = Config.Config.Success<typeof AppConfig>

// Use it
const program = Effect.gen(function* () {
  const config = yield* AppConfig
  yield* Effect.log(`Starting on port ${config.port}`)
  // ...
})
```

Missing or invalid configuration produces a clear, structured error at startup—not a mysterious crash at runtime.

---

## Putting It All Together: A Real Application

Here's how a well-structured Effect application looks:

```
src/
├── domain/
│   ├── Order.ts         # Domain types and schemas
│   └── Errors.ts        # Typed error definitions
├── services/
│   ├── OrderRepo.ts     # Service interface + tag
│   ├── PaymentGateway.ts
│   └── EmailService.ts
├── implementations/
│   ├── OrderRepoPg.ts   # Postgres implementation (Layer)
│   ├── PaymentStripe.ts # Stripe implementation (Layer)
│   └── EmailSES.ts      # AWS SES implementation (Layer)
├── workflows/
│   ├── ProcessOrder.ts  # Business logic (pure Effect programs)
│   └── RefundOrder.ts
├── api/
│   └── routes.ts        # HTTP handler layer
├── App.ts               # Layer composition (wiring)
└── main.ts              # Entry point (runFork)
```

**`domain/Errors.ts`**
```typescript
import { Data } from "effect"

export class OrderNotFound extends Data.TaggedError("OrderNotFound")<{
  readonly orderId: string
}> {}

export class PaymentFailed extends Data.TaggedError("PaymentFailed")<{
  readonly reason: string
  readonly orderId: string
}> {}

export class EmailDeliveryFailed extends Data.TaggedError("EmailDeliveryFailed")<{
  readonly recipient: string
}> {}
```

**`services/OrderRepo.ts`**
```typescript
import { Context, Effect } from "effect"
import type { Order } from "../domain/Order"
import type { OrderNotFound } from "../domain/Errors"

export class OrderRepo extends Context.Tag("OrderRepo")<
  OrderRepo,
  {
    readonly findById: (id: string) => Effect.Effect<Order, OrderNotFound>
    readonly save: (order: Order) => Effect.Effect<void>
    readonly findPending: () => Effect.Effect<Order[]>
  }
>() {}
```

**`workflows/ProcessOrder.ts`**
```typescript
import { Effect } from "effect"
import { OrderRepo } from "../services/OrderRepo"
import { PaymentGateway } from "../services/PaymentGateway"
import { EmailService } from "../services/EmailService"

export const processOrder = (orderId: string) =>
  Effect.gen(function* () {
    const repo = yield* OrderRepo
    const payments = yield* PaymentGateway
    const email = yield* EmailService

    // 1. Fetch the order
    const order = yield* repo.findById(orderId)

    // 2. Process payment (retry on transient failure)
    const payment = yield* payments.charge(order.total, order.customerId).pipe(
      Effect.retry({ times: 2, schedule: Schedule.exponential("200 millis") })
    )

    // 3. Update order status
    const completed = { ...order, status: "completed" as const, paymentId: payment.id }
    yield* repo.save(completed)

    // 4. Send confirmation (non-critical)
    yield* email.sendOrderConfirmation(order.customerId, completed).pipe(
      Effect.catchAll((e) =>
        Effect.logWarning(`Email failed for order ${orderId}: ${e._tag}`)
      )
    )

    return completed
  }).pipe(
    Effect.withSpan("processOrder", { attributes: { orderId } })
  )
```

**`App.ts`**
```typescript
import { Layer } from "effect"
import { OrderRepoPg } from "./implementations/OrderRepoPg"
import { PaymentStripeLive } from "./implementations/PaymentStripe"
import { EmailSESLive } from "./implementations/EmailSES"
import { DatabaseLive } from "./implementations/Database"
import { ConfigLive } from "./implementations/Config"

export const AppLive = pipe(
  Layer.mergeAll(OrderRepoPg, PaymentStripeLive, EmailSESLive),
  Layer.provide(DatabaseLive),
  Layer.provide(ConfigLive),
)
```

**`main.ts`**
```typescript
import { Effect, Layer } from "effect"
import { AppLive } from "./App"
import { HttpServer } from "./api/routes"

const main = HttpServer.pipe(Effect.provide(AppLive))

Effect.runFork(main)
```

---

## The Philosophy Revisited

### Code describes what the app does and why

Every Effect program reads as a sequence of named operations with explicit error types, explicit dependencies, and declarative policies (retry, timeout, concurrency). There's no hidden control flow, no invisible thrown exceptions, no global state. A new developer can read `processOrder` and understand the complete business story without tracing through implementation details.

### Reusable deep modules that compose flexibly

Each Effect module (`Schedule`, `Stream`, `Layer`, `Schema`, `Scope`, `Queue`, `Cache`...) encapsulates enormous complexity behind a small, composable API. You don't implement exponential backoff with jitter—you declare it. You don't manage connection pool lifecycles manually—you describe acquisition and release, and `Scope` handles the rest. These modules are battle-tested across thousands of production deployments, so you compose them with confidence.

### One correct way to do things

With Effect, your team doesn't debate whether to use Zod or io-ts, whether to throw or return Result types, whether to use InversifyJS or manual DI, whether errors should be logged here or there, or how retries should work. Effect provides the answer for each question:

- **Errors**: Typed in the `E` channel, defined with `Data.TaggedError`, handled with `catchTag`/`catchTags`.
- **Dependencies**: Defined with `Context.Tag`, provided via `Layer`, composed with `Layer.merge`/`Layer.provide`.
- **Validation**: `Schema` for all encoding/decoding/validation.
- **Concurrency**: `Effect.all` / `Effect.forEach` with `concurrency` option, `Fiber` for advanced cases.
- **Resources**: `Effect.acquireRelease` + `Scope` (or `Layer.scoped`).
- **Retries**: `Schedule` combinators.
- **Observability**: `Effect.log`, `Effect.withSpan`, `Metric`.

One vocabulary. One set of idioms. One way to read and write programs across your entire codebase.

---

## Getting Started

```bash
npm install effect
```

```typescript
import { Effect } from "effect"

const main = Effect.gen(function* () {
  yield* Effect.log("Hello, Effect!")
  const result = yield* Effect.succeed(42)
  yield* Effect.log(`The answer is ${result}`)
})

Effect.runFork(main)
```

Welcome to Effect. Write programs that say what they mean.

---

## Further Resources

- **Official Documentation**: [effect.website](https://effect.website)
- **GitHub**: [github.com/Effect-TS/effect](https://github.com/Effect-TS/effect)
- **Discord Community**: Active community for questions and discussion
- **effect/schema docs**: Comprehensive validation and serialization
- **@effect/platform**: HTTP client/server, file system, and more built on Effect

---

*Effect-TS isn't just a library—it's a decision you make once so you can stop making the same decisions every day. It gives your team a shared language for building reliable software, and it gives you back the mental space to focus on what actually matters: your domain.*
