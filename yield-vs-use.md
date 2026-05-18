> Prompt: Is Gleam’s “use” similar at all to Effect-TS’s “yield*”?

Yes, they're quite similar in spirit — both are essentially **do-notation style** abstractions that let you write sequential effectful code without deep nesting.

## Similarities

- Both flatten callback/chain-heavy code into linear, readable sequences
- Both are roughly equivalent to Haskell's `do` notation
- Both let you "extract" a value from some wrapper type and use it on the next line

## Key Differences

**Gleam's `use`** is pure compile-time syntactic sugar. It desugars to callbacks:

```gleam
use user <- result.try(get_user(id))
// becomes: result.try(get_user(id), fn(user) { ... })
```

It works with **any function** that accepts a callback — it's not tied to a specific type.

---

**Effect-TS's `yield*`** is a runtime mechanism using JS generators inside `Effect.gen`:

```typescript
const program = Effect.gen(function* () {
  const user = yield* getUser(id)
})
```

It's specifically tied to the `Effect` type and the generator protocol.

---

## TL;DR

Same **goal**, different **mechanism**:
- Gleam: compiler rewrites code → callbacks
- Effect-TS: runtime drives generator → pulls values from Effects

If you've used `async/await`, both serve a similar role but for arbitrary effect types rather than just Promises.
