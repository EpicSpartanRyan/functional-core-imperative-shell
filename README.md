# functional-core-imperative-shell skill

An Agent Skill that teaches the **functional core, imperative shell**
pattern: split every feature into a pure functional core (all the decisions,
no I/O) wrapped in a thin imperative shell (all the I/O, no decisions).
40 concepts — 13 from the Coderized video below, 12 from the CodeAesthetic
video, 15 added from the sources that define the pattern. Project-agnostic:
no stack required, examples in Python, Go and C# are illustrations only.

## Install

```bash
npx skills add EpicSpartanRyan/functional-core-imperative-shell
```

## What the skill contains

```
skills/functional-core-imperative-shell/
  SKILL.md               # the pattern, the one rule, when to use it, 40 concepts, anti-patterns
  references/
    transcript-coderized.md  # full transcript of the Coderized video the concepts come from
    transcript-codeaesthetic.md  # full transcript of the CodeAesthetic video
    research-notes-v2.md  # how v2 was built: new-video concepts, verification, added sources
```

## Sources

- Coderized, "The purest coding style, where bugs are near impossible" (2023) — https://www.youtube.com/watch?v=HlgG395PQWw
- CodeAesthetic, "Dear Functional Bros" (2023) — https://www.youtube.com/watch?v=nuML9SmdbJ4
- Gary Bernhardt, "Boundaries" (RubyConf 2012) — https://www.rubyevents.org/talks/boundaries
- Alexis King, "Parse, Don't Validate" (2019) — https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
- Anton van Straaten, the closure/object koan, quoted in Mark Seemann, "SOLID: the next step is Functional" — https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/
- Donald Michie, "Memo Functions and Machine Learning", Nature 218 (1968)

Note: the video teaches the techniques but never names the architecture —
"functional core, imperative shell" is Bernhardt's, not the video's — and
it conflates currying with partial application. Both are corrected in the
skill.

## Skill version

v2.0.0 (2026-12-07). MIT license; see LICENSE.
