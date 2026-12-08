# Research notes — functional-core-imperative-shell skill, v2 (merged)

## Source videos

- **v1 — Coderized, "The purest coding style, where bugs are near impossible" (Sep 2023, 10:25)** — https://www.youtube.com/watch?v=HlgG395PQWw — transcript `transcript-HlgG395PQWw.md` in `~/workspace/fp-skill/`, 1,536 words. See v1 research notes for its V1–V13 table.
- **v2 — CodeAesthetic, "Dear Functional Bros" (2023-12-23, 16:50)** — https://www.youtube.com/watch?v=nuML9SmdbJ4 — transcript `transcript-nuML9SmdbJ4.md` in this folder, full extraction from the auto-generated English captions via yt-dlp, **2,802 words** of speech. Captions are machine-generated, so names and code terms may contain errors; no passage depends on a single uncertain word. The transcript file has no timestamps, so positions below are by narrative section, in order. Publish date 2023-12-23 is as given in the task/transcript header; independent listings (Invidious, clipzag) confirm the 16:50 runtime and ~760K views but were not used to re-verify the date.

## What the new video actually covers (14 concepts)

| # | Concept | In the video | Source / verification |
|---|---------|--------------|----------------------|
| W1 | The jargon problem / bad marketing | "functional programmers are bad marketers talking about currying your monads binding functors" — the words sit "on some spectrum between the math of category theory, lambda calculus and their specific mapping to different language implementation" | Opening |
| W2 | Pure function, restated | Input in, output out; "no matter what the same input always gives you the same output... for infinity"; nothing inside the function "isn't directly derived by the input" | Opening |
| W3 | State is the question | "most programming paradigms are really just different takes on how you manage state. It's all about state." | Opening |
| W4 | No state → no mutation → no loops | Setting a value means you cannot change it again, so `for`/`while` are impossible: a loop "requires you to mutate some state, at least some variable that's tracking how many times you've iterated" | Loop demo |
| W5 | Recursion as iteration | The for loop rebuilt as a recursive function, part by part: increment (next index), condition (only act while in range), starting point (the first call). "Recursion is just a fancier form of iteration." | Loop demo |
| W6 | Deriving filter from scratch | Recursive function returns all receipts for a user; then the condition is pulled out as a parameter — "call it condition or if you want to be a classy fellow you can call it predicate" — and the function becomes a generic `filter` | Filter derivation |
| W7 | Currying, restated as bound data | `userIdEquals(userId)` returns a function that remembers the ID: "the user ID is like a secret extra parameter which is bound to the function... we're creating an instance of a function with some bound data to work with instead of creating an instance of a data object with its bound functions" | Currying section |
| W8 | Lambdas / `bind` as the modern way | Currying by hand is "a bit of an older way"; `Function.prototype.bind` automates it, "but really the way we want to do this today is to use lambda functions" — the check moves inline | Currying section |
| W9 | Deriving map from scratch | A function that takes a transformer instead of a condition and inserts the transformed element: "we'll call this function map because it maps each element to a different thing"; plus `take` (first N elements) | Pipeline section |
| W10 | Data pipelines | filter → map → take chained: "our code clearly declares what we want to happen and all the complexity of how this is done is behind the scenes in our fundamental functions" | Pipeline section |
| W11 | The procedural-to-functional rewrite | The tip-fraud example rewritten as a 12-line pipeline: map receipts to result objects, filter unsettled/mismatched, sort by discrepancy descending, slice the top 10 | Tip-fraud example |
| W12 | "Sophisticated plumbers" | "most of programming jobs are really just taking data from source A, doing some transformation, filtering and sorting, and then putting it in place B. A lot of the time we're just sophisticated plumbers." | Pipeline section |
| W13 | Pure FP is fake / awful | "Pure functional programming where you cannot mutate any state or have any side effects is kind of awful. The issue is it's fake. Computers fundamentally have state... the whole von Neumann architecture is where you have one giant state in memory and then little instructions which mutate that state... input is non-deterministic and any output is forcing some side effect. Pure functional programming is still mostly academic." | Closing |
| W14 | Balance / pragmatic adoption | "The best parts of functional programming have been extracted and injected into our most popular languages... balance is key... adopting some of the principles like reducing state and formulating data pipelines in your programs where it makes sense can bring huge benefit but without all the crazy restrictiveness." Plus: "massively parallel systems don't rely on using one big state of memory... maybe pure functional programming will have a new renaissance." | Closing |

Also named but not explained: **functors** (W1's jargon list only — "binding functors"). The video never defines them, exactly as Coderized names monads without explaining them.

## Where the two videos agree and disagree

- **Agree:** purity as same-input-same-output; no side effects, no mutation; currying via closures; `filter`/`map` as the basic vocabulary; composition/pipelines as the assembly mechanism; monads/functors named, never explained; the jargon is a barrier.
- **Differ in stance:** Coderized presents the techniques as "the purest coding style" and stops there. CodeAesthetic says pure FP is "kind of awful" and "fake" — the value is in extracting the parts. The skill's stance is CodeAesthetic's: the pattern is the pragmatic extraction, not the purity.
- **Differ in method:** Coderized presents `filter`/`map`/`sort` as given tools. CodeAesthetic derives `filter` and `map` from recursion, so the reader sees *why* they exist. The skill keeps both: the derivation is the better explanation, the tools are the daily vocabulary.
- **Differ in framing:** Coderized never says what the techniques are *for*. CodeAesthetic says what they are for twice: state is the question (W3), and most programs are data plumbing (W12). Both framings are now in the skill.
- **Neither video names the architecture.** Both need Bernhardt's "Boundaries" — the spine is still v1's A1.

## Honest corrections (new video vs. the skill's framing)

- **"Binding functors" is jargon salad, not a thing.** Functors are not bound; `bind` (`>>=`, `flatMap`) is a *monad* operation. A functor only promises `map`. The video lumps the words together to make its marketing point, which is fair as rhetoric and wrong as a technical claim. The skill defines functors (B8) and bind (B3) separately.
- **The video repeats Coderized's currying/partial-application conflation.** What he shows — a function that takes the user ID and returns a closure over it — is partial application done by hand with a closure. Currying is the transformation of a multi-argument function into a chain of one-argument functions; partial application is the use. Same correction as v1's V8/V9.
- **"Pure functional programming is still mostly academic" is an overstatement.** Production FP exists and has for decades (Jane Street's OCaml, Ericsson's Erlang/OTP, banks and telcos on Haskell and F#). It is a minority, not absent. The skill keeps his sentence as his opinion and adds the counterweight: the pattern in this skill is precisely the extraction he endorses.
- **"Massively parallel systems don't rely on using one big state of memory"** is presented as the reason pure FP might have a renaissance. Plausible direction, no evidence offered in the video; kept as his claim, not a measured fact.
- **JavaScript has no built-in `take`.** The video derives `take` as a function to write, then in the final rewrite uses `slice` (which was already there). No error, but the skill does not repeat `take` as a built-in; it names it as a small function you write or get from a library.
- **"Black Sky Financial" and the "FPR signal" are jokes, not real things.** The tip-fraud startup is a fictional premise for the worked example; the "FPR signal" is a bat-signal gag. Neither is cited as a source.
- **The "12 lines" count** is his count of the rewritten pipeline, unverifiable from the transcript alone (the on-screen code is not in the captions). Kept as his claim.
- **The von Neumann description is an accurate simplification** — and it is not new: John Backus made the same diagnosis in his 1977 Turing Award lecture, "Can Programming Be Liberated from the von Neumann Style?" (B10).

## Added concepts in v2 (10) — why each belongs

| # | Concept | Why it belongs (one line) |
|---|---------|--------------------------|
| B1 | State is the question (Moseley & Marks, "Out of the Tar Pit", 2006) | The video says "it's all about state" as an aside; the paper is the rigorous version — state is the largest single source of *accidental* complexity, and referential transparency is the diagnostic that tells you when state has leaked in. Verified: abstract + §1/§5 via the paper PDF (curtclifton.net). |
| B2 | Glue, not features (Hughes, "Why Functional Programming Matters", 1990) | The paper's actual argument: higher-order functions and laziness are new kinds of *glue* — "the ways in which one can divide up the original problem depend directly on the ways in which one can glue solutions together" — which is why small core functions compose instead of sprawling. Verified: Rice PDF of the 1990 version (orig. Chalmers memo 1984, Computer Journal 1989). |
| B3 | Railway-oriented programming (Wlaschin, 2013) | The video's pipeline breaks at the first fallible step; ROP is the pipeline pattern for the core when steps can fail — two tracks, `Result`, `bind` as the adapter that lets switches compose. Verified: fsharpforfunandprofit.com/rop + the ROP slides. |
| B4 | Hexagonal / ports & adapters (Cockburn, 2005) — and onion/clean as the same rule | The shell *is* the adapters and the core *is* the hexagon; hexagonal, onion (Palermo 2008) and clean (Martin 2012) all share one rule — dependencies point inward, the core defines the interfaces it needs. FCIS is the functional instance of that rule, not a rival to it. Verified: Cockburn's original article + comparison sources. |
| B5 | Effects when the shell gets complicated (free monads / tagless final / algebraic effects) | A plain shell is enough until effects interact or need test interpreters; then the three classical answers are monad transformers, free monads (program as data, interpreted later), tagless final (program as interface, interpreter swapped at the call site) — and the modern one is algebraic effects with handlers (Plotkin & Pretnar, ESOP 2009 / LMCS 2013, arXiv:1312.1399). Verified: comparison sources + arXiv abstract. |
| B6 | FP in the small vs in the large (DeRemer & Kron 1975; Hughes; Hickey) | The distinction the skill needs for "when not to use it": FP techniques inside functions and modules (small) is a different decision from FP architecture (large); the common compromise is FP in the small, OO in the large — with Hickey's warning that the system then still inherits OO's state problems at the large scale. Verified: DeRemer & Kron coinage + Hughes's use of it. |
| B7 | Carmack's pragmatic middle ground (2012 article; QuakeCon 2013 talk) | The strongest outside endorsement of exactly this skill's stance, from a hardcore C++ game developer: "programming in a functional style provides benefits... whenever it is convenient" — plus Feathers's line he quotes, "OO makes code understandable by encapsulating moving parts. FP makes code understandable by minimizing moving parts." **Correction: the FP talk was QuakeCon 2013, not 2012** — the 2012 piece is the written article ("In-Depth: Functional Programming in C++", #altdevblogaday, 30 Apr 2012, reprinted in Gamasutra). Verified: article reposts + talk summaries. |
| B8 | Functors | The new video names functors and never explains them; the skill now does in one line — a mappable container (`map` only, no `bind`): `Option`, `List`, `Result` are the everyday ones. Without it the reader meets the word in the video and has nowhere to file it. |
| B9 | Recursion as iteration | The new video's own derivation, named as a concept: when you cannot mutate a loop variable, recursion (or a fold over it) is the replacement — the for loop's three parts map onto a recursive function's three parts. From the video itself (W5); no outside source needed. |
| B10 | Backus and the von Neumann style (1977) | The video's "computers fundamentally have state" is Backus's 1977 diagnosis restated; his answer was function-level programming, ours is the shell — same diagnosis, different prescription, and it puts the video's closing argument in its 45-year lineage. Verified: HN discussion of the paper; cited as a paper, no URL claimed. |

## Derivatives of concepts both videos share — canonical source or better formulation

- **Purity → referential transparency as a diagnostic:** v1 already names it; B1 adds the Moseley & Marks formulation — a stateful procedure's output depends on more than its inputs, which is exactly how you detect a leak.
- **Monads → Moggi/Wadler lineage:** the one-line definition in v1 stands; the lineage is Moggi's computational lambda calculus (1989/1991) adapted for Haskell by Wadler (1992/1995) — verified via the lambda-calculi research summary in search results. Added as a clause in the monads entry, not a new concept.
- **Composition → Hughes's glue (B2):** the better formulation of why composition matters — it is not just chaining, it is what lets you divide a problem into smaller modules in the first place.
- **Testing → property-based testing (v1 A7):** unchanged; the new video adds nothing here, and nothing found in this pass supersedes it.
- **"Sophisticated plumbers" (W12):** elevated from a joke line to a stated premise in "When to use it" — ETL-shaped code is where the pattern pays most, because the pipeline *is* the program.

## Sources used

- New video transcript (this folder): `transcript-nuML9SmdbJ4.md` — primary source for W1–W14.
- v1 skill + research notes (`~/workspace/fp-skill/`) — V1–V13 and A1–A8, all kept (see "Dropped" below).
- Ben Moseley & Peter Marks, "Out of the Tar Pit" (6 Feb 2006) — https://curtclifton.net/papers/MoseleyMarks06a.pdf (also in papers-we-love).
- John Hughes, "Why Functional Programming Matters" (Chalmers memo 1984; Computer Journal 1989; in Turner (ed.), Research Topics in Functional Programming, Addison-Wesley, 1990, pp. 17–42) — https://www.cs.rice.edu/~javaplt/411/20-spring/Readings/whyfp90.pdf
- Scott Wlaschin, "Railway Oriented Programming" (F# for Fun and Profit, 2013; NDC talk 2014) — https://fsharpforfunandprofit.com/rop/ and https://fsharpforfunandprofit.com/posts/recipe-part2/
- Alistair Cockburn, "Hexagonal architecture" (2005) — https://alistair.cockburn.us/hexagonal-architecture
- Jeffrey Palermo, "The Onion Architecture" (2008); Robert C. Martin, "The Clean Architecture" (2012) — via comparison sources (milanjovanovic.tech, code-maze.com, software.kossti.com).
- Gordon D. Plotkin & Matija Pretnar, "Handlers of Algebraic Effects" (ESOP 2009; journal version "Handling Algebraic Effects", Logical Methods in Computer Science 9(4:23), 2013) — https://arxiv.org/abs/1312.1399
- John Carmack, "In-Depth: Functional Programming in C++" (#altdevblogaday, 30 Apr 2012; reprinted Gamasutra) — repost verified at https://dev.travisvroman.com/articles/carmack_functional_programming_in_c.html and https://cbarrete.com/carmack.html ; QuakeCon 2013 keynote (Haskell/Wolfenstein reimplementation) — verified via talk summaries and HN discussion.
- Frank DeRemer & Hans Kron, "Programming-in-the-Large Versus Programming-in-the-Small" (1975/1976) — coinage verified via secondary sources; cited as a paper, no URL claimed.
- John Backus, "Can Programming Be Liberated from the von Neumann Style?" (Turing Award lecture, 1977) — cited as a paper, no URL claimed.
- Moggi (1989/1991) / Wadler (1992/1995) monad lineage — verified via the lambda-calculi research summary in search results.

## Prior art found (not copied)

- Same as v1: a skill with the same name exists in another repo (lllangWV/ccmarket, `plugins/cc-ext/skills/functional-core-imperative-shell/SKILL.md`). Not read beyond search-result snippets in v1; not consulted in this pass. This skill was written independently from the two video transcripts + the sources above.
- The RyanParsley/developer-wisdom repo holds a transcript of "Dear Functional Bros" (found in search). It was not used — our transcript was extracted independently via yt-dlp — and nothing was taken from it.

## Dropped — and why

- **Nothing from v1 was dropped.** All 13 video concepts (V1–V13) and all 8 added concepts (A1–A8) are kept verbatim or lightly edited. The new video overlaps heavily with v1 (purity, currying, map/filter, monads-named-only) and adds framing rather than replacements.
- **Considered and left out:** monad transformers as a standalone concept — folded into B5 as one of the three classical answers, since a skill aimed at Python/C#/Go readers does not need the transformer stack spelled out; the mtl-style detail would be jargon of exactly the kind W1 complains about. Effect libraries by name (polysemy, fused-effects, ZIO, Koka, Eff, OCaml 5) — named in B5's references only as examples of where algebraic effects live in practice; no per-library entries, to keep the skill language-agnostic and short.

## Could not verify

- The video's "12 lines" count for the rewritten pipeline (see Honest corrections).
- The exact publish date 2023-12-23 (taken from the task/transcript header; listings confirm runtime and views only).
- The video's claim that massively parallel systems "don't rely on using one big state of memory" as a general fact — kept as his claim.
- The precise view count at time of writing (listings disagree: ~760K vs 768K, different crawl dates) — no number is stated in the skill.
- Whether CodeAesthetic's Patreon experiments page (codeaesthetic.io) is still live — not checked; not cited in the skill.
- v1's carried-over unverified items: pure code enabling "automatic parallelization" in practice (kept as a claim, not a measured fact); Coderized's paradigm tree as a standard taxonomy (kept as the video's framing).
