---
name: functional-core-imperative-shell
description: Structure code as a pure functional core (all decisions, no I/O) wrapped in a thin imperative shell (all I/O, no decisions) — use when logic is hard to test, state bugs keep reappearing, or one function mixes deciding with doing.
---

# Functional Core, Imperative Shell

## The pattern

Split every feature into two parts. The **functional core** makes all the decisions: pure functions over immutable values, no I/O, no clock, no randomness, no mutation. The **imperative shell** does all the effects: it gathers inputs, calls the core, and acts on the result. The core never calls the shell.

```
shell:  read inputs  →  parse at the boundary  →  core decides  →  act on the result
core:   values in, values out. Same input, same output, every time.
```

The value is the boundary. A pure function is trivially testable: call it, check the return value, no mocks, no setup. The shell is thin and boring, so it needs only a few integration tests. Most of the code ends up in the core, where bugs are cheapest to find.

```python
# Core: pure. No I/O, no clock, no mutation.
def overdue(subscriptions, today):
    return [s for s in subscriptions if s.renews_on < today]

# Shell: thin. Gathers, calls the core, acts.
def send_reminders(db, mailer, today):
    subs = db.load_subscriptions()          # gather
    for sub in overdue(subs, today):        # core decides
        mailer.send(sub.email, "renewal")   # act
```

## The one rule

If a function both decides something and touches the outside world, split it. The decision goes in the core; the touching goes in the shell. If you cannot test a function by calling it with plain values, something impure leaked into it — find what it reads or writes beyond its arguments and move that read or write outward.

## When to use it

- A function with many branches is hard to test, or the same bug gets fixed twice.
- A function reads input, decides, and writes output all in one body.
- The same decision is needed from more than one entry point (CLI, HTTP handler, tests) with different effects around it.
- State bugs keep appearing: a value changed somewhere unexpected.

## When not to use it

- The program is almost all I/O with one trivial decision — the shell *is* the program; don't build a core for one `if`.
- A hot path where copying values instead of mutating them measurably hurts — measure first, then decide.
- There are no tests and no time to add any: the payoff of this pattern is testability.

## Concepts

### From the video (Coderized, "The purest coding style, where bugs are near impossible")

- **Imperative vs declarative** — imperative says *how*, declarative says *what*; functional programming is a declarative branch, and real languages mix paradigms.
- **First-class functions** — functions are values: pass them, return them, store them.
- **Closures** — a function that remembers the scope where it was created, even after the creator returns; closures nest.
- **Higher-order functions** — functions that take or return functions (`filter`, `map`, `sort`); small reusable modules you compose.
- **Immutability** — never change data in place; produce a new value from the old one.
- **Pure functions** — same input, always the same output, nothing outside affected. This is *referential transparency*: a call can be replaced by its result.
- **Side effects** — anything a function reads or changes outside its arguments and return value: I/O, the clock, randomness, mutation, globals.
- **Currying** — turn an n-argument function into a chain of one-argument functions; each step remembers its argument through a closure. Named after Haskell Curry (the idea itself goes back to Frege and Schönfinkel).
- **Partial application** — call a function with some arguments now and get back a specialized function waiting for the rest. (The video treats this as currying; they are different: currying is the transformation, partial application is the use.)
- **Closures as encapsulation** — a function that builds private state and returns closures over it. "A closure is a poor man's object, and an object is a poor man's closure" — Anton van Straaten's koan.
- **Memoization** — cache a pure function's results by input, so an expensive computation runs once per input. Term coined by Donald Michie (1968). Only safe for pure functions.
- **Lazy evaluation** — compute a value only when it is first needed; pure code is also safe to parallelize automatically.
- **Monads** — the video names them as the hard part without explaining them: a pattern for sequencing steps that carry context (absence, failure, I/O) while the functions stay pure. In practice you meet them as `Option`/`Maybe`, `Result`/`Either`, and IO wrappers.

### Added — what the video misses

- **Functional core, imperative shell** — the architecture itself (Gary Bernhardt, "Boundaries", 2012). The video teaches the techniques but never names the structure they serve; without it they stay scattered tricks.
- **Composition / pipelines** — data flows through small functions, each doing one transformation. The video shows `filter`/`map`/`sort` but never names composition; piping is the actual assembly mechanism.
- **Fold / reduce** — the missing higher-order function: `filter` selects, `map` transforms, `fold` aggregates. Without it, every summary becomes a loop over a mutable accumulator.
- **Option / Result types** — absence and failure as ordinary values (`Some`/`None`, `Ok`/`Err`) instead of null, exceptions, or sentinel returns. Keeps the core total: every input has a defined output.
- **Parse, don't validate** — check untrusted input once, at the boundary, and return a type that can only hold valid values (Alexis King, 2019). "Make illegal states unrepresentable."
- **Copy-on-write updates** — the mechanism for immutability in languages without persistent data structures: build a changed copy and return it, never mutate the input.
- **Property-based testing** — generate many inputs and assert properties that must hold for all of them. Pure functions are the ideal target: same input, same output, every time. (Examples: Hypothesis for Python, FsCheck for .NET, rapid for Go.)
- **Dependencies as arguments** — the seam that makes the boundary real: the core receives everything it needs (the current time, configuration, data) as parameters; the shell supplies them. No hidden globals, no direct I/O inside the core.

## Applying it at a boundary

Every function that touches the outside world is shell: reading files, network, the clock, randomness, environment variables, writing output, mutating shared state.

1. **Gather** — the shell reads all inputs. Nothing is read later, inside the core.
2. **Parse** — convert raw input into precise types at the boundary (`parse_username` returns a `Username`, not a string; parsing fails here, loudly, before any decision runs).
3. **Decide** — the core takes plain values and returns plain values. All branches live here.
4. **Act** — the shell performs the effects the core's result calls for, in order, once.

```python
# Parse at the boundary: the core only ever sees valid values.
from dataclasses import dataclass

@dataclass(frozen=True)
class Username:
    value: str

def parse_username(raw: str) -> Username:  # raises ValueError on invalid input
    if not raw.isalnum() or len(raw) > 20:
        raise ValueError("invalid username")
    return Username(raw)
```

```csharp
// Copy-on-write: the original is untouched, the change is a new value.
record Player(string Name, int Score);
var updated = player with { Score = player.Score + 10 };
```

```go
// Explicit failure as a value, not a hidden channel.
func ParsePort(raw string) (int, error) { /* ... */ }
```

Testing split: the core gets many fast unit tests (no mocks, no setup) plus property-based tests; the shell gets a few coarse integration tests. Never mock the core — if a test needs a mock, the boundary is in the wrong place.

## Anti-patterns

- **Decisions in the shell** — business `if`s sitting next to a database call or an HTTP request.
- **I/O in the core** — the core reading the clock, the environment, a file, or the network.
- **Validation scattered through the core** — checking the same raw value in fourteen places instead of parsing it once at the boundary.
- **Nulls, sentinels, and boolean error flags** — hidden channels for absence and failure; use `Option`/`Result` instead.
- **Mocks to test pure logic** — a pure function needs no mocks. If the test needs one, something impure leaked in.
- **Memoizing an impure function** — the cache returns stale answers for new inputs. Memoize only referentially transparent functions.
- **Currying everything** — partial application earns its place when it removes repetition, not as a style. Readability beats cleverness.
- **One giant shell** — the shell stays thin; push logic down into the core. Shells compose; cores never call shells.

## References

- Coderized, "The purest coding style, where bugs are near impossible" (2023) — https://www.youtube.com/watch?v=HlgG395PQWw
- Gary Bernhardt, "Boundaries" (RubyConf 2012) — https://www.rubyevents.org/talks/boundaries
- Alexis King, "Parse, Don't Validate" (2019) — https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
- Anton van Straaten, the Qc Na koan on closures and objects, quoted in Mark Seemann, "SOLID: the next step is Functional" — https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/
- Donald Michie, "Memo Functions and Machine Learning", Nature 218 (1968)
