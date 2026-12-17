# .NET checks

The greps give a sweep somewhere to start. A hit is a place to read, not a finding. Concurrency, memory, and transaction problems are `Must` only with the trigger that `calibration.md` requires; without one they are dropped.

An HTTP API is usually transaction scripts behind endpoints. That is a legitimate style: do not ask for richer object-oriented design unless the rules it holds are complex enough to be duplicated or mis-applied today.

The data sections are written for EF Core but the questions hold for any store. With MongoDB, Dapper, or another client, ask the same things in its terms: is the read bounded, is there a round trip per item, does a whole-document replace carry a version condition, do writes that belong together commit together. With no data store, skip those sections.

## Structure

- Dependency direction: read `<ProjectReference` in every `.csproj`. In a Clean or Onion layout, report a domain or application project that references infrastructure, EF Core, or ASP.NET Core packages. A web project referencing infrastructure only to register services is fine
- Service location: `GetService<|GetRequiredService<` outside startup, factories, and background-scope creation
- Static mutable state, and static helper classes that hold dependencies
- EF entities returned straight from endpoints at Medium scale and above: the API contract is then tied to the table shape, and serialization can walk lazy navigations
- A constructor with more than 5 dependencies, not counting loggers, options, and clocks: read the class for a second responsibility

## Concurrency

- **Sync over async**: `\)\.Result\b|\.Wait\(\)|\.GetAwaiter\(\)\.GetResult\(\)` in request or job code. Blocks a thread-pool thread; under load the pool starves. Fine in a console entry point. `.Result` on a task held in a variable needs reading; a property that is merely named `Result` is noise
- **Sync I/O in an async method**: a synchronous database call (`.ToList()`, `.FirstOrDefault()`, `.Count()`, `.ToDictionary()`, `SaveChanges()`) or a synchronous body read inside an `async` method, and a method that returns `Task` but does its I/O synchronously
- **`async void`**: `async void` outside event handlers. Exceptions escape and crash the process
- **Fire and forget**: `Task\.Run\(|_ = \w+Async\(` in a request path. The request scope, and its `DbContext`, is disposed while the work still runs, and failures are never observed. Fix: a hosted background queue, creating its own scope with `IServiceScopeFactory`
- **Shared `DbContext`**: `Task\.WhenAll|Parallel\.ForEach` over work that uses one context. A context is not thread-safe. Fix: `IDbContextFactory` with one context per operation, or run sequentially
- **`Parallel.ForEach` with an async lambda**: returns before the work finishes. Fix: `Parallel.ForEachAsync`
- **Captive dependency**: compare `AddSingleton|AddHostedService` registrations with constructor parameters. A singleton or `BackgroundService` that injects a scoped service, a `DbContext` above all, keeps one instance for the life of the process
- **Shared mutable state**: static fields (`static\s+(readonly\s+)?(Dictionary|List|HashSet)<[^;(]*[=;]`) or fields of a singleton, written in a request path. Also check-then-act on a concurrent collection (`ContainsKey` then `Add`); use `GetOrAdd` or `AddOrUpdate`
- **Read, modify, write**: load a row, compute from the loaded value, save — on stock, balances, counters, quotas, sequence numbers, status transitions. Without a concurrency token, an atomic update, or a lock, two requests overwrite each other
- **Check, then insert**: `AnyAsync` followed by `Add` with no unique index behind it. Two requests both pass the check
- **In-process locks**: `lock \(|SemaphoreSlim` guarding a database invariant. It does nothing across multiple instances; say whether the deployment runs more than one, or that this is unknown. Also `SemaphoreSlim` released outside `finally`, and `lock (this)` or a lock on a string
- **Unbounded fan-out**: `Task.WhenAll` over a collection that can reach thousands of calls
- **`HttpClient` per call**: `new HttpClient\(` in a request path exhausts sockets. Fix: `IHttpClientFactory`
- **Scheduled or background jobs** that run on every instance with nothing preventing duplicate execution
- `CancellationToken` not accepted by an endpoint or not passed on to EF Core and HTTP calls: `Should`, on endpoints that can run long. Not a finding where the call is a non-idempotent write to an external system that must not be abandoned halfway; a missing comment saying so is the most to report

## Resource lifetime

- **Child processes**: a `Process` that is not killed on every exit path. `Dispose` releases the handle and leaves the process running; check the cancellation path as well as the timeout path, and whether a concurrency limit is released while the process is still alive
- **Files and directories on disk tracked only in memory**: working directories, uploads, or temporary files whose index lives in a dictionary. After a restart nothing knows they exist, so nothing deletes them. Also deletes that fail once and are never retried
- **Undisposed handles**: streams, connections, readers, timers, and `HttpResponseMessage` created without `using` on a path that runs per request
- **Locks that hold a connection**: a distributed lock backed by a database connection keeps that connection for as long as it is held; many locks held at once drain the pool

## EF Core and SQL

The generated SQL cannot be observed in a read-only review. Reason from the query shape, say so, and name the queries worth checking with `ToQueryString()` or query logging.

- **Filtering in memory**: `\.ToList(Async)?\(\)\s*\.(Where|Select|Count|Any|First|OrderBy|Skip|Take)` · `AsEnumerable\(\)` before a filter. The whole table is loaded first
- **`IEnumerable<T>` from query methods**: a repository or service returning `IEnumerable<T>` that callers then filter, sort, or page. Everything after the return runs in memory
- **Unbounded results**: `ToListAsync()` with no `Where` or `Take` on a table that grows; list endpoints with no paging; exports and reports that hold every row. Fix: paging, or streaming with `AsAsyncEnumerable`
- **N+1**: a query inside `foreach` or inside a `Select` lambda over earlier results; `UseLazyLoadingProxies` or `virtual` navigations read in a loop, during mapping, or during serialization
- **Over-fetching**: full entities with `Include` loaded only to copy a few fields. Fix: project with `Select`. Wide columns (blobs, long text) pulled into list queries
- **Cartesian explosion**: two or more collection `Include`s in one query multiply rows. Fix: `AsSplitQuery()` or a projection
- **Tracking**: read-only queries without `AsNoTracking()` when no global no-tracking default is set; a long-lived context in an import or batch loop that keeps every entity tracked. Fix for the loop: `ChangeTracker.Clear()` or a new context per batch
- **Writes in a loop**: `SaveChanges(Async)?\(` inside a loop; load-then-loop for a mass update or delete. Fix: one save per batch, or `ExecuteUpdateAsync` / `ExecuteDeleteAsync` — check the EF Core version in the `.csproj` before recommending them
- **Large `Contains` lists**: an in-memory collection of thousands of values passed to `Contains`; the translation depends on provider and version. Fix: a join or a temporary table
- **Context lifetime**: a `DbContext` registered as a singleton or held in a static field
- **Dapper and ADO.NET**: buffered queries over very large result sets; connections or readers not disposed
- **Outside the database**: whole payloads held in memory on uploads, downloads, imports, and exports whose size nothing bounds. Start from those entry points rather than from a grep; `ReadAllBytes|ReadToEnd(Async)?\(` narrows it, while `ToArray()` and `new MemoryStream(` hit too often to sweep. Fix: stream
- A filter or sort column on a hot query with no index in the model configuration or migrations: `Should`, and only when both the query and the missing index were read

## Transactions and locks

- **Several saves, no transaction**: more than one `SaveChanges` in one operation without `BeginTransaction`. A failure between them leaves half the work committed. A single `SaveChanges` is already atomic; wrapping one in a transaction is noise
- **A transaction per repository method**: each method opens its own context or transaction, so a service that calls several of them in sequence is not atomic however careful each method is
- **Failure handling that strands work**: after a partial write or a failed report, the item is marked done or abandoned and nothing picks it up again. Check whether a transient error (a dropped connection, a lock wait, a 503) takes the same branch as a permanent one
- **Begun, not committed**: a transaction that some path leaves without `Commit`. Disposal rolls back silently
- **External work inside a transaction**: an HTTP call, message publish, email, or file upload between begin and commit holds locks for as long as the remote side takes
- **Dual write**: a database commit followed by a message publish, with no way to recover when the second fails. Small: `Discuss`. Medium and Large: `Should`, with an outbox as the usual fix
- **Lost updates**: the default isolation level does not stop read-modify-write races. Look for one of: a concurrency token (`[Timestamp]`, `IsRowVersion()`, `IsConcurrencyToken()`), an atomic `UPDATE` that computes in SQL, a pessimistic lock (`UPDLOCK`, `FOR UPDATE`), or serializable isolation with a retry
- **Concurrency conflict mishandled**: `DbUpdateConcurrencyException` swallowed, or retried by saving the stale values again
- **`TransactionScope` across `await`** without `TransactionScopeAsyncFlowOption.Enabled`. Its default isolation is serializable, which also surprises with deadlocks
- **Retry strategy with manual transactions**: `EnableRetryOnFailure` together with `BeginTransaction` that is not wrapped in `CreateExecutionStrategy().ExecuteAsync(...)` throws at run time
- **Lock order**: two code paths that update the same tables or rows in opposite order inside transactions can deadlock. Report only when both paths were read
- **Retried handlers**: message consumers, webhooks, and payment callbacks that insert or charge with no deduplication key

## Workarounds

- Swallowed exceptions: list every `\bcatch\b` and read the block, since a line grep cannot see a body on the next line, a `when` filter, or a body holding only a comment. Report a catch that discards the error, returns `null` or a default, or turns it into a response without logging it. A filtered catch with a stated reason is fine. Also `throw ex;` (resets the stack trace)
- `#pragma warning disable|#nullable disable|\[SuppressMessage` without a stated reason; null-forgiving `!` used to silence whole call chains
- `\bdynamic\b`, `object` parameter bags, reflection used to reach private members
- Status or type values compared as string literals in three or more places

## Not findings here

- Procedural services and data-only entities in a CRUD API
- Missing `ConfigureAwait(false)` in application code; it matters in libraries only
- `var`, expression bodies, `record` versus `class`, missing `sealed`
- A long `Program.cs` or registration file
