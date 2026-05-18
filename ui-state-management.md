> Prompt: I think that [re-frame](https://day8.github.io/re-frame/) is a great way to mentally conceptualize frontend applications. I’m interested in translating this mental model to Effect-TS, since that framework also claims to be able to describe applications in code. How does each aspect translate?

Great question! These two frameworks share a surprising amount of philosophical DNA — both emphasize *describing* programs as data/values rather than directly executing them. Here's how I'd map re-frame's concepts:

## The Core Loop

**Re-frame:** `dispatch event → handler → new state + effects → render`

**Effect-TS:** `Queue.offer(event) → fiber consumes → Ref.update + Effect execution → reactive subscription triggers UI`

## Concept-by-Concept

| Re-frame | Effect-TS | Notes |
|----------|-----------|-------|
| **app-db** | `SubscriptionRef<AppState>` | Both are a single reactive atom |
| **events** | Discriminated union types + `Queue` | `{ _tag: "AddTodo"; text: string }` |
| **event handlers** | Functions returning `Effect` that modify a `Ref` | Both separate description from execution |
| **fx** (effects map) | `Effect<A, E, R>` values | Both are *data describing* side effects, not side effects themselves |
| **cofx** (coeffects) | The `R` (requirements/services) + `Layer` | Both inject context/dependencies into handlers |
| **subscriptions** | Derived `Stream`s or computed `SubscriptionRef` | Signal graph = stream composition |
| **interceptors** | Effect pipelines / middleware composition | `pipe(handler, withLogging, withUndo)` |
| **dispatch** | `Queue.offer(event)` | Decoupled, async-safe |
| **event queue** | `Queue` + a `Fiber` consuming it | `Queue.take → handleEvent → Effect.forever` |

## Key Philosophical Parallels

- **Effects as values:** Re-frame returns `{:db newDb :http-xhrio {...}}` — a *description*. Effect-TS returns `Effect.flatMap(...)` — also a description. Neither executes until the runtime interprets them.

- **Coeffect injection ≈ the R parameter:** Re-frame's `inject-cofx` is analogous to requiring a service in `R` and providing it via `Layer`. Both make handlers testable by making dependencies explicit.

- **The signal graph ≈ Stream composition:** Re-frame's layer-2/layer-3 subscriptions that derive from each other map to composing/transforming streams or building computed refs.

## Where They Diverge

- **Concurrency:** Effect-TS gives you fibers, structured concurrency, and fine-grained interruption — re-frame is single-threaded by design.
- **Error channel:** Effect-TS has typed errors (`E`) as a first-class concept; re-frame mostly ignores error modeling.
- **No built-in reactivity to UI:** Effect-TS doesn't prescribe a view layer. You'd need to bridge `SubscriptionRef` → React (e.g., via a hook that subscribes to changes).

## Sketch

```typescript
// app-db
const appState = SubscriptionRef.make({ todos: [], filter: "all" })

// event type
type AppEvent =
  | { _tag: "AddTodo"; text: string }
  | { _tag: "SetFilter"; filter: string }

// handler (pure state transition + effects)
const handle = (event: AppEvent) =>
  match(event).pipe(
    when({ _tag: "AddTodo" }, ({ text }) =>
      SubscriptionRef.update(appState, s => ({
        ...s, todos: [...s.todos, { text, done: false }]
      }))
    )
  )

// event loop
const eventLoop = pipe(
  Queue.take(eventQueue),
  Effect.flatMap(handle),
  Effect.forever
)

// subscription (derived signal)
const visibleTodos = pipe(
  SubscriptionRef.changes(appState),
  Stream.map(s => filterTodos(s.todos, s.filter))
)
```

The mental model translates remarkably well — the main work is wiring up the reactivity to your UI layer and deciding how granular you want your `Layer`/service decomposition to be.
