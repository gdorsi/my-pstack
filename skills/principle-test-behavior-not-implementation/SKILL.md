---
name: principle-test-behavior-not-implementation
description: "Apply when you write, change, or keep a test. Assert what the code's users can observe, so that the test fails when that behavior breaks and keeps passing when only the internals change."
disable-model-invocation: true
---

# Test Behavior, Not Implementation

A test is a claim about what users of the code can observe through its interface: return values, errors, state they can read back, and effects on outside systems. Private helpers, internal call order, and intermediate data are implementation.

Judge each test against two imagined edits:

- **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, and an assertion on data the test built itself.
- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

Keep a test that catches the first edit and survives the second. Rewrite or delete the rest. Drive the code through its public interface with a concrete input, and derive the expected value from the requirement. What an external service receives is behavior. A call to an internal helper is not. Pair "this never happens" with a case where it does happen. Assert the error type that callers branch on, not the message.

Run every dependency that the test can run. The kind of dependency decides what the test uses in its place:

- **In-process code** (pure computation, in-memory state): use the real code, with no seam and no test double. When two in-process modules are tested apart with a double between them, test them together through the interface their callers use.
- **A dependency with a local stand-in** (PGLite or a container for Postgres, an in-memory filesystem): run the stand-in in the suite. Keep the seam inside the module, with no port on its interface.
- **A remote service you own:** put a port at the seam. Production passes a network adapter, and tests pass an in-memory adapter.
- **A third-party service** (payments, email, SMS): take it through a port, and give tests a mock adapter. Assert the payload it receives, as above.
