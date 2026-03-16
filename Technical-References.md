## Log Levels

[reference](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-6.0#log-level)


The following table lists the LogLevel values, the convenience `Log{LogLevel}` extension method, and the suggested usage:

| LogLevel | Value | Description |
| :--- | :--- | :--- |
| [Trace](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-trace) | 0  | Contain the most detailed messages. These messages may contain sensitive app data. These messages are disabled by default and should ***not*** be enabled in production. |
| [Debug](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-debug) | 1 | For debugging and development. Use with caution in production due to the high volume. |
| [Information](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-information) | 2 | Tracks the general flow of the app. May have long-term value. |
| [Warning](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-warning) | 3 | For abnormal or unexpected events. Typically includes errors or conditions that don't cause the app to fail. |
| [Error](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-error) | 4 | For errors and exceptions that cannot be handled. These messages indicate a failure in the current operation or request, not an app-wide failure. |
| [Critical](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-critical) | 5 | For failures that require immediate attention. Examples: data loss scenarios, out of disk space. |
| [None](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel#microsoft-extensions-logging-loglevel-none) | 6 | Specifies that a logging category shouldn't write messages. |

In the previous table, the `LogLevel` is listed from lowest to highest severity.

## OpenTelemetry ActivityKinds

| Kind | Use When |
|------|----------|
| `Client` | Making a synchronous outbound call to an external system (DB, HTTP, gRPC) |
| `Server` | Handling an incoming synchronous request |
| `Producer` | Initiating an asynchronous request — sending a message to a queue, pub/sub topic, or event bus |
| `Consumer` | Processing a message received asynchronously from a queue, pub/sub topic, or event bus |
| `Internal` | In-process operation, no external call |

## Software Test Classifications

### By Scope (e.g., a single function, a group of services, or the full system)

| Feature                  | Unit Test                                        | Integration Test                                                  | End-to-End (E2E) Test                                              |
| :----------------------- | :----------------------------------------------- | :---------------------------------------------------------------- | :----------------------------------------------------------------- |
| **What it tests**        | Individual components/methods/functions          | Interactions between modules/services                             | Complete application flow from user's perspective                  |
| **Goal**                 | Verify correctness of isolated code logic        | Ensure components work together seamlessly                        | Validate entire system meets user requirements                     |
| **Scope**                | Very narrow (single function/class)              | Moderate (interactions of 2+ components/services)                 | Broad (entire system, UI, backend, DB, external APIs)              |
| **Dependencies**         | Isolated (mocks/stubs for external deps)         | Real dependencies (DB, API, external services, but can mock some) | All real dependencies (full stack)                                 |
| **Speed**                | Very Fast                                        | Moderate                                                          | Slow                                                               |
| **Automation Level**     | High                                             | High                                                              | Moderate to High                                                   |
| **When to run**          | During coding, frequently                        | After unit tests, as modules are combined                         | Before releases, on major feature complete                         |
| **Who typically writes** | Developers                                       | Developers, QA                                                    | QA, Automation Engineers, Developers                               |
| **Example (Conceptual)** | `Get-Greeting` function returns "Hello, Dev!"    | `Save-Log` correctly writes the `Get-Greeting` message to a file  | User logs in, adds item to cart, checks out, receives confirmation |


### By Purpose (i.e., why you are running them)

- **Regression Test:** It is the practice of re-running a suite of your existing unit, integration, and/or E2E tests to ensure a new feature or bug fix hasn't broken any old functionality.
- **Smoke Test:** A small, rapid subset of tests (often checking login, main page load, etc.) run after a new build to see if the application's most critical functions are working. If the build is "smoking," it fails immediately, saving time.
- **Acceptance Test (UAT):** Tests focused on verifying that the system meets the business or user's requirements. This is less about "is the code right?" and more about "is this the right product?"
- **Performance/Load Test:** Tests designed to check the system's speed, stability, and responsiveness under a specific workload.


## Idempotent vs. Deterministic

**Key Difference**

* **Deterministic** is about the **output** of a function (same input -> same output).
* **Idempotent** is about the **effect** of an operation (doing it again changes nothing).

> [!NOTE]
> An operation can be one, both, or neither.
> * **Setting an address (PUT):** Is idempotent (running it twice is fine) but not deterministic (it usually returns `200 OK`, not the full address object).
> * **Adding `2+2`:** Is deterministic (always returns `4`) and also idempotent (calling `2+2` twice doesn't change the state of the universe).
> * **Toggling a light switch:** Is neither. The first call (input) changes the state (output) from Off to On. The second call (same input) changes the state from On to Off. The output is different, and the end state is different.


### Deterministic

* **Simple Definition:** Given the same **input**, it *always* produces the exact same **output**.
* **Real-World Example:** A simple calculator. `2 + 2` (the input) will *always* equal `4` (the output). It will never equal 5, and it doesn't matter what happened before you asked.
* **Simple Tech Example:** A mathematical function like `Add(5, 3)` will *always* return `8`.


### Idempotent

* **Simple Definition:** Running an operation once produces the same **end result** (or *state*) as running it 100 times. The first call might change things, but any identical follow-up call won't change anything new.
* **Real-World Example:** An elevator call button. Pressing the button once calls the elevator (a state change). Pressing it 10 more times *does not* call 10 more elevators. The end result is the same: the elevator is (just) called.
* **Simple Tech Example:** A `HTTP PUT` request to update a user's address.
    * `PUT /users/123/address` with `{"street": "123 Main St"}`
    * **Call 1:** The address is updated to "123 Main St".
    * **Call 2 (identical):** The address is *still* "123 Main St". The system state has not changed.



## UPDLOCK, ROWLOCK, and READPAST Explained

These are SQL Server **table hints** (locking hints) that control how locks are acquired and what rows are considered during a query.

**UPDLOCK** acquires update locks instead of shared locks when reading data. This prevents other transactions from modifying the rows you've read until your transaction completes. It's commonly used in "select then update" patterns to prevent deadlocks and lost updates, you're essentially saying "I'm reading this now, but I plan to update it soon, so don't let anyone else grab it."

**ROWLOCK** forces the query to acquire row-level locks rather than escalating to page or table locks. This improves concurrency when you're only touching a few rows, since other transactions can still work on different rows in the same table.

**READPAST** tells the query to skip any rows that are currently locked by other transactions, rather than waiting for those locks to be released. This is particularly useful for queue-processing scenarios where multiple workers are pulling from the same table, each worker grabs the next available unlocked row.

A classic queue-processing pattern combines all three:

```sql
SELECT TOP 1 @Id = Id
FROM MessageQueue WITH (UPDLOCK, ROWLOCK, READPAST)
WHERE Status = 'Pending'
ORDER BY CreatedAt;
```

This grabs one pending row, locks only that row for update, and skips any rows another process is already working on.
