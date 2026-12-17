# Front-end checks

The greps give a sweep somewhere to start. A hit is a place to read, not a finding.

Front-end code is mostly functional: plain data, pure functions, and composition. Classes are fine where they encapsulate real state (a service, an SDK wrapper, an error type); the JavaScript object model makes them a poor fit for reactive state and for callbacks. TypeScript is the expected direction whatever the framework.

The framework section covers Vue. For another framework apply the general sections and say so in Coverage.

Server-rendered pages with hand-written scripts (Razor views, `wwwroot/js`, a script-tag library such as petite-vue): apply Async and responsiveness, State and functional style, and Workarounds to the script blocks only. Do not run the greps over the markup, where they match the server-side language. The TypeScript section reduces to the one `Discuss` on migrating.

## Structure

- Folders by type or by feature: name which, then report a feature importing another feature's internals, and import cycles
- Components that call `fetch` or the HTTP client directly where siblings go through an API module
- Hand-written types that duplicate back-end contracts when the back end publishes a schema they could be generated from: `Discuss`

## TypeScript

- `tsconfig.json`: `"strict": false` or absent, `"noImplicitAny": false`
- Escapes: `:\s*any\b|as any|<any>|as unknown as|@ts-ignore|@ts-nocheck` · `@ts-expect-error` or `eslint-disable` with no reason beside it · non-null `!` used to silence a chain
- API responses left untyped, or typed only by a cast (`as User`). Validating external data at run time is `Discuss` at Small and `Should` at Large
- `Function`, `object`, and `{}` as types; props and events without types
- The same shape declared in three or more places
- Every field optional, with defensive checks spread through the callers
- A plain JavaScript project: one `Discuss` on migrating, weighing the cost, never a finding per file

## Async and responsiveness

Anything that is not rendering should not block the main thread.

- **Blocking work**: sorting, filtering, or transforming thousands of items synchronously in a handler, a computed value, or the render path, above all on every keystroke; parsing very large payloads. Fix: debounce, page or virtualize, move it to the server or a Web Worker. `Must` with the data size that makes it freeze
- **Stale responses**: a request driven by changing input (search text, route parameter, selected tab) with no cancellation (`AbortController`) and no latest-wins guard. A slow early response overwrites a newer one. `Must`
- **Floating promises**: a promise neither awaited nor caught; an `async` callback passed to `forEach`; `catch {}` that discards the error
- **Leaks**: `setInterval|addEventListener|new WebSocket|subscribe\(` with no matching cleanup on unmount. `Must` when it accumulates on every navigation
- **Sequential awaits**: `await` inside a loop over independent requests. Fix: `Promise.all`. The reverse also counts: an unbounded `Promise.all` over hundreds of requests
- **Missing pending and error states**: nothing shown while loading or after a failure; a submit that can be clicked again while the first request is in flight

## State and functional style

- Mutating props or arguments: `\.(sort|reverse|splice|push)\(` on an array the function did not create
- Side effects inside computed values, getters, or render: requests, writes, mutation
- Derived state copied into its own variable and kept in sync by watchers, where a computed value would do
- A global store holding state that only one page uses
- Pure logic buried in a component when three or more places need it or the component is over the size threshold
- Classes: methods passed as callbacks without binding lose `this`; class instances placed in reactive state break on private `#fields` once proxied and do not survive store persistence or SSR serialization; component inheritance chains

## Components

- Over the size thresholds; templates carrying long expressions or inline logic
- Several boolean props that switch one component between modes: it is more than one component
- The same logic in three or more components. Fix: a composable or a plain function
- State passed through three or more levels: see the scale table

## Vue

- Options API and Composition API mixed in new code, or mixins in Vue 3: `Should` when the project states a convention, otherwise `Discuss`
- `defineProps` and `defineEmits` without types; `ref<any>`
- Lost reactivity: destructuring a `reactive()` object, or a Pinia store without `storeToRefs`. Destructuring props is reactive only from Vue 3.5; check the version
- `watch` with `deep: true` on large objects; an async `watch` or `watchEffect` with the stale-response problem above
- `v-for` with no `:key`, or an index key on a list that reorders; `v-if` and `v-for` on one element
- Method calls in a template doing work that a computed value would cache
- Timers, listeners, and subscriptions created in `onMounted` with no `onUnmounted`
- Long lists rendered whole where the component library offers a virtual list

## Workarounds

- `setTimeout\(` with an arbitrary delay, or chains of `nextTick`, used to fix ordering
- `JSON\.parse\(JSON\.stringify\(` as a deep clone
- `console\.log` left in, blanket `eslint-disable`, loose `==`
- Route names, event names, and storage keys repeated as string literals in three or more places

## Not findings here

- Formatting, CSS style, arrow function versus declaration, `enum` versus union
- Options API in older code that is consistent with its neighbors
- Bundle size or render performance with no measurement or trigger
