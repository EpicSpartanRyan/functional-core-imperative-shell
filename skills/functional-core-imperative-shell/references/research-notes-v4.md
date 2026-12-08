# Research notes — functional-core-imperative-shell skill, v4

## Source videos

- **v5 — CodeAesthetic, "Dependency Injection, The Best Pattern" (2023-08-04, 13:16)** — https://www.youtube.com/watch?v=J1f5b4vcxCQ — transcript `transcript-J1f5b4vcxCQ.md` in this folder (repo copy: `references/transcript-codeaesthetic-di.md`), full extraction from the auto-generated English captions via yt-dlp (android player client, which bypassed the sign-in gate that blocked the default client), **2,154 words** of speech. Captions are machine-generated, so names and code terms may contain errors; no passage depends on a single uncertain word. The transcript file has no timestamps, so positions below are by narrative section, in order. 1.1M views.

Earlier videos: v1 Coderized, v2 CodeAesthetic "Dear Functional Bros", v3 CodeBing, v4 The Serious CTO — see research-notes-v3.md.

## What the fifth video actually covers (9 concepts)

| # | Concept | In the video | Source / verification |
|---|---------|--------------|----------------------|
| Z1 | The definition: pass it in, don't build it | "Dependency injection is simply when you have a piece of code which uses another piece of code and instead of using that code directly it's passed in instead. When you pass something in to be used we call it injection." | Opening. Matches Fowler (2004): a separate object, an assembler, populates the field with an appropriate implementation. |
| Z2 | The if-statement trap | Extending `upload` with ifs for S3/SFTP/WebDAV: one class with "a ton of responsibility", SFTP code "intermingled with the code from AWS and web dev", many paths, optional variables that "need to be filled out in certain cases" plus comments telling you which ones — "pretty easy for the caller to make a mistake". The caller that just wants to upload is forced to carry destination-specific context; the knowledge of company → storage lives at the start of the request but the information is passed all the way down. | Motivating example. |
| Z3 | Interfaces as the seam | A storage interface with an `upload` method; three implementations; configuration passed into their constructors — "no more optional variables that sometimes need to be set, we require exactly these values and you get an error if you forget one". The handler "just knows that it can call upload". | Storage section. This is the Dependency Inversion Principle in practice; the video never names it (see Honest corrections). |
| Z4 | The composition root | The construction code is "still a little too complex to put here", so it moves to a factory: input company configuration, output storage conforming to the interface. The factory plus the startup code that picks the scanner, scaler, and preview generators is the one place the graph is assembled. | Factory section. The name is Seemann's (2011); the video never uses it (see Honest corrections). |
| Z5 | One configuration spot | "Now we have our complete architecture, you can see that our service is configurable from this one spot." Switching scanners is "just these two lines"; a new preview type "just slots in"; no key server locally → "just use a fixed key when running locally". "Injection basically just lets us pick and choose from our compatible puzzle pieces and then slot them in when we need them." | Finalizing architecture. |
| Z6 | Injection timing | "A few dependencies are resolved and injected right at startup, this is often the most common scenario in dependency injection, but some dependencies are chosen and injected when a request comes in. Either case their process is mostly the same: we have some code that accomplishes something, it lists the dependencies it needs and so we fulfill those needs." | Configuration and benefits. |
| Z7 | Chains of injection | "We inject our key service into the AES encryption and then the AES encryption into the storage factory. Then whenever we get a request for a company that's configured to use AWS, the storage factory injects the AES encryption into the new instance of AWS storage. Then the upload request gets this final constructed AWS storage and simply calls upload without knowing that there's this whole chain of connected functionality." | Encryption section. |
| Z8 | Mocks at the same seams | "Most of our components talk to each other through these interfaces which are injected — this means that each of these connection points we can control what is being used." Test AWS storage against a fake local S3; encryption blocks content verification, so "inject a mock encryption that basically just disables encryption" and the test verifies "uploading and only uploading". Test encryption by mocking the key store to return a controlled key; integration-test both by injecting the fake keystore into the real encryption and the real encryption into the AWS storage. | Testing with mocks. |
| Z9 | Testability as a diagnostic | "If you find yourself asking how can I test a private method or I need to set some internal variable in order to test, that's a signal that you maybe need to pull some stuff out, that you need to isolate some part of it by separating it and injecting it instead." "This is easy to do, a natural side effect of having nice code is that it's easy to test without needing to hack around the code structure." | Testing with mocks. |

## Where the videos agree and disagree

- **Agree (v5 and v2):** v2's "pure FP is fake" and "state is the question" — v5 is the object-oriented side's answer to the same boundary problem. The code that decides what to do should not also decide what it does it with. The spine is still v1's A1 / Bernhardt's Boundaries: the shell wires, the core decides.
- **v5 vs the skill's "Dependencies as arguments":** no contradiction. The skill already said the core receives everything it needs as parameters; v5 is the shell-side mechanism that builds and hands them over. The seam was named; now it has its assembly.
- **v5 vs "Ports and adapters":** the storage interface *is* a port and the three implementations are adapters. v5 is the concrete wiring the hexagonal concept leaves abstract — the factory is the code that picks the adapter.
- **v5 vs v3 (atomics):** different layer of the same shell. v3 is about the shell's concurrent commit; v5 is about the shell's construction. Both live in the shell; neither touches the core.
- **v5 vs the skill's testing split:** the skill said "Never mock the core — if a test needs a mock, the boundary is in the wrong place." v5 gives the shell the same rule in positive form (Z9): if a shell piece is hard to test, the seam is missing. Same rule, both sides of the boundary.

## Did the earlier answer survive?

**Yes, with two refinements.** The skill already had "Dependencies as arguments" and ports/adapters, and the testing split, before this video.

1. **"Dependencies as arguments" was stated as a core-side seam; v5 adds the shell side — the assembly.** The skill now names the composition root (Z4) and the one-configuration-spot property (Z5). The earlier answer said what the boundary is; v5 shows how the shell builds the graph that crosses it.
2. **The testing split gains its shell-side diagnostic (Z9).** "Never mock the core" was a prohibition; Z9 is the same rule as a detector for the shell: a test that must reach inside a unit means a dependency should be pulled out and injected. The earlier answer's rule was right and now works in both directions.

No earlier claim was contradicted. The video's definition matches Fowler's, its factory matches Seemann's composition root, and its mock story is the standard one.

## Honest corrections (new video vs. the skill's framing)

- **Gap 1 — DI is not DIP.** The video practices both and names only DI. The interface is what makes implementations swappable, and that is the Dependency Inversion Principle (Martin, 1996): depend on abstractions, not concretions. Injection without an interface is still injection — passing a concrete class in — but it only buys a mock subclass for tests, not the clean swap. The skill names DIP explicitly in Z3 and keeps the two apart.
- **Gap 2 — the title overpromises.** "The Best Pattern" for a technique with real costs: indirection (the call graph is no longer visible in the code — you need the composition root to know what is wired to what), wiring code that grows with the graph, and mis-wiring failures that surface at runtime instead of compile time. The video hand-rolls factories, which keeps the wiring explicit; a DI container hides it and adds its own failure modes (misconfiguration, lifecycle surprises). The skill records the costs, as it did for atomics.
- **Gap 3 — three forms, the video shows one.** Fowler (2004) names three: constructor, setter, and interface injection — verified against the article itself (martinfowler.com/articles/injection.html, "There are three main styles of dependency injection"). The video shows constructor injection only. The skill defaults to it (required dependencies, immutable after construction) and reserves setter injection for optional or reconfigurable dependencies.
- **Gap 4 — the "one configuration spot" has a name the video never uses.** It is the composition root (Seemann, 2011): the single place, as close to the entry point as possible, where the whole object graph is assembled. Everything below it just receives. The skill names it in Z4.
- **Note, not a correction — S3-only encryption is the example's policy, not a principle.** The video pre-encrypts only for S3 because S3 is someone else's service. That is a business choice about who holds the data, not a rule the skill generalizes.

## Added concepts in v4 (9) — why each belongs

- **Z1** — the definition, stated plainly. The skill had the seam ("Dependencies as arguments") but never defined the mechanism that fills it.
- **Z2** — the trap that motivates everything else. Without it, DI reads as ceremony; the if-statement version is the code most people actually write first.
- **Z3** — the interface is where DI meets the Dependency Inversion Principle. The skill had ports/adapters in the abstract; this is the same idea at the scale of one class, with the principle named.
- **Z4** — the composition root is the missing piece in the skill's shell story: "When the shell gets complicated" said to pass dependencies as arguments, but never said where the assembly lives. Now it does.
- **Z5** — one configuration spot is the payoff the whole video builds toward: the reason the wiring is worth it is that change becomes local.
- **Z6** — timing matters for the shell's gather step: startup wiring and per-request wiring are the same shape, and knowing that stops the "but this one is per-request" objection before it starts.
- **Z7** — chains are where beginners get lost ("who builds the builder?"). The video's key-service → AES → factory → handler chain is the worked answer.
- **Z8** — mocks are the same mechanism as production wiring, not a separate testing trick. The skill's testing split had no shell-side example; now it does.
- **Z9** — the diagnostic turns the whole section into a tool: untestability is not a testing problem, it is a missing seam. This is the most usable concept in the video.
