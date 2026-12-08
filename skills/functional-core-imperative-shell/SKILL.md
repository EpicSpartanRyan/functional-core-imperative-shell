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

Why this shape, and not just "write pure functions"? Because most programming is state management, and most programs are data plumbing: take data from source A, transform, filter, sort, put it in place B. The core is where the transforming happens; the shell is where the fetching and putting happens. Keeping them apart means the part that can go wrong in interesting ways is the part you can test cheaply.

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
- The program is shaped like a pipeline — fetch, filter, transform, sort, deliver. That is where this pattern pays most, because the pipeline *is* the program and every stage of it belongs in the core.

## When not to use it

- The program is almost all I/O with one trivial decision — the shell *is* the program; don't build a core for one `if`.
- A hot path where copying values instead of mutating them measurably hurts — measure first, then decide.
- There are no tests and no time to add any: the payoff of this pattern is testability.
- As a purity crusade. Pure functional programming with no state and no side effects anywhere is, in the end, fake: computers have state, input is non-deterministic, and any output is a side effect. The point is to *reduce* state and confine it to the shell, not to eliminate it. Balance is the whole game: use the principles where they help, skip the restrictiveness where they don't.

## Concepts

### From the first video (Coderized, "The purest coding style, where bugs are near impossible")

- **Imperative vs declarative** — imperative says *how*, declarative says *what*; functional programming is a declarative branch, and real languages mix paradigms.
- **First-class functions** — functions are values: pass them, return them, store them.
- **Closures** — a function that remembers the scope where it was created, even after the creator returns; closures nest.
- **Higher-order functions** — functions that take or return functions (`filter`, `map`, `sort`); small reusable modules you compose.
- **Immutability** — never change data in place; produce a new value from the old one.
- **Pure functions** — same input, always the same output, nothing outside affected. This is *referential transparency*: a call can be replaced by its result.
- **Side effects** — anything a function reads or changes outside its arguments and return value: I/O, the clock, randomness, mutation, globals.
- **Currying** — turn an n-argument function into a chain of one-argument functions; each step remembers its argument through a closure. Named after Haskell Curry (the idea itself goes back to Frege and Schönfinkel).
- **Partial application** — call a function with some arguments now and get back a specialized function waiting for the rest. (The videos treat this as currying; they are different: currying is the transformation, partial application is the use.)
- **Closures as encapsulation** — a function that builds private state and returns closures over it. "A closure is a poor man's object, and an object is a poor man's closure" — Anton van Straaten's koan.
- **Memoization** — cache a pure function's results by input, so an expensive computation runs once per input. Term coined by Donald Michie (1968). Only safe for pure functions.
- **Lazy evaluation** — compute a value only when it is first needed; pure code is also safe to parallelize automatically.
- **Monads** — both videos name them as the hard part without explaining them: a pattern for sequencing steps that carry context (absence, failure, I/O) while the functions stay pure. In practice you meet them as `Option`/`Maybe`, `Result`/`Either`, and IO wrappers. The lineage is Moggi's computational lambda calculus (1989/1991), adapted for Haskell by Wadler.

### From the second video (CodeAesthetic, "Dear Functional Bros")

- **The jargon problem** — functional programmers are bad marketers: "currying your monads binding functors" is a wall of words sitting somewhere between category theory, lambda calculus, and one language's implementation. Name the idea, not the math. If the explanation needs the jargon, the explanation is the problem.
- **State is the question** — "most programming paradigms are really just different takes on how you manage state. It's all about state." Every paradigm choice is a state-management choice; this pattern's answer is to confine state to the shell.
- **No state, no loops** — without mutation there is no loop variable to increment, so `for`/`while` are impossible in the pure style. The loop has to be rebuilt from something else.
- **Recursion as iteration** — the replacement: a for loop's three parts map onto a recursive function — the increment becomes the next argument, the condition becomes a guard that stops the recursion, the starting point becomes the first call. "Recursion is just a fancier form of iteration."
- **Deriving filter** — don't start from the library function; start from the loop. A recursive function that returns matching items, with the condition pulled out as a parameter (a *predicate*), *is* `filter`. The library function is the generalization of a pattern you already write by hand.
- **Deriving map** — same move, different parameter: instead of a condition, take a transformer, and insert the transformed element. Filter selects, map transforms, and both are the same recursive skeleton with one part swapped.
- **Currying as bound data** — a function that takes a value and returns a function remembering it is "an instance of a function with some bound data to work with instead of creating an instance of a data object with its bound functions." Currying and objects are the same trick seen from opposite sides.
- **Lambdas over hand-rolled currying** — building the bound function by hand is the older way; `bind` automates it, and an inline lambda is what you actually write today. Use the shortest form that says what you mean.
- **Data pipelines** — filter, then map, then take: the code declares *what* you want and the *how* hides inside the small fundamental functions. Chaining is the assembly mechanism, not a stylistic flourish.
- **Sophisticated plumbers** — "most of programming jobs are really just taking data from source A, doing some transformation, filtering and sorting, and then putting it in place B." When the job is plumbing, a pipeline of pure functions is the honest shape for it.
- **Pure FP is fake** — computers fundamentally have state: the von Neumann machine is one big state in memory plus instructions that mutate it, input is non-deterministic, and any output forces a side effect. Pure functional programming is mostly academic. This pattern is the extraction that survives that fact: purity inside, effects at the edge.
- **Functors** — named in the video, never explained: a mappable container. A functor promises `map` and nothing more — `Option`, `List`, `Result` are the everyday ones. Do not confuse it with a monad: functors are never *bound*; `bind` (`flatMap`) is the monad operation.

### Added — what the videos miss

- **Functional core, imperative shell** — the architecture itself (Gary Bernhardt, "Boundaries", 2012). Both videos teach the techniques but never name the structure they serve; without it they stay scattered tricks.
- **Composition / pipelines** — data flows through small functions, each doing one transformation. The videos show `filter`/`map`/`sort` but never name composition; piping is the actual assembly mechanism.
- **Fold / reduce** — the missing higher-order function: `filter` selects, `map` transforms, `fold` aggregates. Without it, every summary becomes a loop over a mutable accumulator.
- **Option / Result types** — absence and failure as ordinary values (`Some`/`None`, `Ok`/`Err`) instead of null, exceptions, or sentinel returns. Keeps the core total: every input has a defined output.
- **Parse, don't validate** — check untrusted input once, at the boundary, and return a type that can only hold valid values (Alexis King, 2019). "Make illegal states unrepresentable."
- **Copy-on-write updates** — the mechanism for immutability in languages without persistent data structures: build a changed copy and return it, never mutate the input.
- **Property-based testing** — generate many inputs and assert properties that must hold for all of them. Pure functions are the ideal target: same input, same output, every time. (Examples: Hypothesis for Python, FsCheck for .NET, rapid for Go.)
- **Dependencies as arguments** — the seam that makes the boundary real: the core receives everything it needs (the current time, configuration, data) as parameters; the shell supplies them. No hidden globals, no direct I/O inside the core.
- **State is the largest source of accidental complexity** — Moseley & Marks, "Out of the Tar Pit" (2006): most complexity in real systems is accidental, not essential, and state is its biggest contributor, because a stateful procedure's output depends on more than its inputs. Referential transparency is the diagnostic: if the result depends on anything but the arguments, state leaked in.
- **Glue, not features** — John Hughes, "Why Functional Programming Matters" (1990): higher-order functions and laziness are new kinds of *glue*, and "the ways in which one can divide up the original problem depend directly on the ways in which one can glue solutions together." Small core functions compose because the glue exists.
- **Railway-oriented programming** — Scott Wlaschin (2013): the pipeline pattern for a core whose steps can fail. Each step is a switch on two tracks (success / failure); `Result` makes both tracks visible in the type, and `bind` is the adapter that lets switches compose, short-circuiting on the first failure. The pipeline reads top to bottom with no nested conditionals.
- **Hexagonal / ports & adapters** — Alistair Cockburn (2005): the shell *is* the adapters and the core *is* the hexagon. The core defines ports (the interfaces it needs and offers); adapters implement them for a database, an HTTP handler, a test harness. Onion architecture (Palermo, 2008) and clean architecture (Martin, 2012) are the same rule drawn differently: dependencies point inward, the core depends on nothing. This pattern is the functional instance of that rule, not a rival to it.
- **FP in the small vs in the large** — DeRemer & Kron (1975): programming in the small is constructing the individual modules, programming in the large is structuring the system. Using FP techniques inside functions (small) is a different decision from FP architecture (large). The common compromise is FP in the small, OO in the large — with Rich Hickey's warning that the system then still inherits object-orientation's state problems at the large scale.
- **Carmack's middle ground** — John Carmack (2012): "programming in a functional style provides benefits... whenever it is convenient" — from a hardcore C++ game developer, not a functional evangelist. The line he quotes from Michael Feathers says it best: "OO makes code understandable by encapsulating moving parts. FP makes code understandable by minimizing moving parts." This skill is the minimizing-moving-parts half, applied where it is convenient.
- **Effects, when the shell gets complicated** — a plain shell is enough until effects interact or need test interpreters. The three classical answers are monad transformers (stack effects, pay `lift` boilerplate), free monads (the program as data, interpreted later — inspectable, optimizable, testable by a test interpreter), and tagless final (the program as an interface, the interpreter swapped at the call site). The modern answer is algebraic effects with handlers (Plotkin & Pretnar, 2009/2013): operations are declared, handlers interpret them, and the same program runs against a real interpreter or a test one. Reach for these only when the shell stops being thin; a shell with one database and one mailer does not need an effect system.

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

When a core step can fail, keep the pipeline shape with railway-oriented composition instead of falling back to exceptions or early returns:

```python
# Two tracks: each step returns Ok(value) or Err(reason); bind chains them.
def bind(result, step):
    return step(result.value) if result.ok else result

pipeline = bind(parse_order(raw),
           lambda o: bind(check_stock(o),
           lambda o: confirm(o)))
```

Testing split: the core gets many fast unit tests (no mocks, no setup) plus property-based tests; the shell gets a few coarse integration tests. Never mock the core — if a test needs a mock, the boundary is in the wrong place.

## When the shell gets complicated

A thin shell needs nothing more than the four steps above. Two signs it is no longer thin: effects start interacting (a step needs the database *and* the clock *and* a retry policy), or you need the same logic to run against a test double that observes every effect. Then, in order of increasing machinery:

1. **Dependencies as arguments** — pass the clock, the config, the repository interface into the core as parameters. This handles most cases and is still just the pattern.
2. **Ports and adapters** — give the shell's needs names (ports) and put each outside system behind one adapter. This is hexagonal architecture, and it is the same boundary with a vocabulary for teams.
3. **Program as data, or program as interface** — free monads (describe the program, interpret it later) or tagless final (write against an interface, swap the interpreter). Use these when you need a test interpreter that can observe, refuse, or record every effect. Do not use them for a shell with one database and one mailer — that is effect machinery for a problem you do not have.

## Anti-patterns

- **Decisions in the shell** — business `if`s sitting next to a database call or an HTTP request.
- **I/O in the core** — the core reading the clock, the environment, a file, or the network.
- **Validation scattered through the core** — checking the same raw value in fourteen places instead of parsing it once at the boundary.
- **Nulls, sentinels, and boolean error flags** — hidden channels for absence and failure; use `Option`/`Result` instead.
- **Mocks to test pure logic** — a pure function needs no mocks. If the test needs one, something impure leaked in.
- **Memoizing an impure function** — the cache returns stale answers for new inputs. Memoize only referentially transparent functions.
- **Currying everything** — partial application earns its place when it removes repetition, not as a style. Readability beats cleverness.
- **One giant shell** — the shell stays thin; push logic down into the core. Shells compose; cores never call shells.
- **Purity as a crusade** — rewriting the whole program in a pure style because purity is the goal. The goal is fewer state bugs, not zero state. The shell exists because the machine has state.
- **Effect machinery for a thin shell** — free monads, tagless final, or an effect system for a program with one database and one mailer. The shell is thin; keep it boring.
- **Teaching the pattern with jargon** — explaining a pipeline with "monads binding functors" instead of "values in, values out." The math is real; it is also the reason people walk away. Name the idea.

## References

- Coderized, "The purest coding style, where bugs are near impossible" (2023) — https://www.youtube.com/watch?v=HlgG395PQWw
- CodeAesthetic, "Dear Functional Bros" (2023) — https://www.youtube.com/watch?v=nuML9SmdbJ4
- Gary Bernhardt, "Boundaries" (RubyConf 2012) — https://www.rubyevents.org/talks/boundaries
- Alexis King, "Parse, Don't Validate" (2019) — https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
- Anton van Straaten, the Qc Na koan on closures and objects, quoted in Mark Seemann, "SOLID: the next step is Functional" — https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/
- Donald Michie, "Memo Functions and Machine Learning", Nature 218 (1968)
- Ben Moseley & Peter Marks, "Out of the Tar Pit" (2006) — https://curtclifton.net/papers/MoseleyMarks06a.pdf
- John Hughes, "Why Functional Programming Matters" (1990) — https://www.cs.rice.edu/~javaplt/411/20-spring/Readings/whyfp90.pdf
- Scott Wlaschin, "Railway Oriented Programming" (2013) — https://fsharpforfunandprofit.com/rop/
- Alistair Cockburn, "Hexagonal architecture" (2005) — https://alistair.cockburn.us/hexagonal-architecture
- Gordon D. Plotkin & Matija Pretnar, "Handlers of Algebraic Effects" (ESOP 2009; journal version 2013) — https://arxiv.org/abs/1312.1399
- John Carmack, "In-Depth: Functional Programming in C++" (2012) — https://dev.travisvroman.com/articles/carmack_functional_programming_in_c.html
- Frank DeRemer & Hans Kron, "Programming-in-the-Large Versus Programming-in-the-Small" (1975)
- John Backus, "Can Programming Be Liberated from the von Neumann Style?" (Turing Award lecture, 1977)
