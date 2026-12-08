# functional-core-imperative-shell skill

An Agent Skill that teaches the **functional core, imperative shell**
pattern: split every feature into a pure functional core (all the decisions,
no I/O) wrapped in a thin imperative shell (all the I/O, no decisions).
67 concepts — 13 from the Coderized video, 12 from the CodeAesthetic
"Dear Functional Bros" video, 10 from the CodeBing video, 1 from The Serious
CTO video, 9 from the CodeAesthetic dependency-injection video, 22 added
from the sources that define the pattern. Project-agnostic: no stack
required, examples in Python, Go and C# are illustrations only.

## Install

```bash
npx skills add EpicSpartanRyan/functional-core-imperative-shell
```

## What the skill contains

```
skills/functional-core-imperative-shell/
  SKILL.md               # the pattern, the one rule, when to use it, 67 concepts, anti-patterns
  references/
    transcript-coderized.md  # full transcript of the Coderized video the concepts come from
    transcript-codeaesthetic.md  # full transcript of the CodeAesthetic video
    transcript-codebing.md  # full transcript of the CodeBing video
    transcript-serious-cto.md  # full transcript of The Serious CTO video
    transcript-codeaesthetic-di.md  # full transcript of the CodeAesthetic dependency-injection video
    research-notes-v2.md  # how v2 was built: new-video concepts, verification, added sources
    research-notes-v3.md  # how v3 was built: atomic videos, verification, added sources
    research-notes-v4.md  # how v4 was built: dependency-injection video, verification, added sources
```

## Sources

- Coderized, "The purest coding style, where bugs are near impossible" (2023) — https://www.youtube.com/watch?v=HlgG395PQWw
- CodeAesthetic, "Dear Functional Bros" (2023) — https://www.youtube.com/watch?v=nuML9SmdbJ4
- CodeBing, "Atomic Does Not Mean Thread-Safe" (2026) — https://www.youtube.com/watch?v=csH6FLKfSLw
- The Serious CTO, "Atomic Operations: The Secret to Faster, Safer Code" (2024) — https://www.youtube.com/watch?v=rSkxtDsIL3w
- CodeAesthetic, "Dependency Injection, The Best Pattern" (2023) — https://www.youtube.com/watch?v=J1f5b4vcxCQ
- Gary Bernhardt, "Boundaries" (RubyConf 2012) — https://www.rubyevents.org/talks/boundaries
- Alexis King, "Parse, Don't Validate" (2019) — https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
- Anton van Straaten, the closure/object koan, quoted in Mark Seemann, "SOLID: the next step is Functional" — https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/
- Donald Michie, "Memo Functions and Machine Learning", Nature 218 (1968)

Note: the video teaches the techniques but never names the architecture —
"functional core, imperative shell" is Bernhardt's, not the video's — and
it conflates currying with partial application. Both are corrected in the
skill.

## Skill version

v4.0.0 (2026-12-08). MIT license; see LICENSE.
