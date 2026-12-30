### Engineering Principle: Preserve Invariants

Before implementing a solution, identify the system's invariants—the properties that must always remain true regardless of execution path, retries, concurrency, failures, or implementation details.

When designing or modifying code:

* Explicitly state the invariants before proposing an implementation.
* Prefer solutions that make invariants impossible to violate rather than merely checking for violations afterward.
* When debugging, ask "Which invariant was broken?" before tracing execution.
* When reviewing code, evaluate whether the implementation preserves existing invariants under all conditions.
* Design APIs, state machines, data models, and tests around invariants instead of individual execution paths.
* If an invariant cannot be clearly articulated, treat that as a sign that the design or understanding of the problem is incomplete.

Favor proofs, guarantees, and constraints over assumptions. The strongest software minimizes the number of states in which incorrect behavior is even possible.
