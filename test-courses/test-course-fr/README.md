# The bench-supply test course, in French

L4's French test course: the format fixture (`../test-course`) with every
section, transcript, glossary entry and bank question translated into French.
Committed by Core. Like the fixture, it is wholly invented, and nothing here is
teaching material for any real delivery.

## What it is

One work holding two languages (`standards/languages.md` § 8): `course.yaml`
says `languages: [en, fr]`, and English stays the base. Every id is the hash of
the English block, so a student's answers carry from one language to the other.

| | |
|---|---|
| Sections | an `fr.md` beside every `en.md`, block for block: the same blocks, in the same order and kinds, with the same fences, attributes, ids, numbers and asset references; only the words are French |
| Transcripts | `transcript.fr.md` beside each `transcript.en.md` (the chapter's and `02-regulation/020-current-limit`'s), cue tokens unchanged |
| Tutor | `tutor/bio.fr.md`, named under `tutor.bio.fr`; `shortBio` and `outro.closing` are `{ en, fr }` |
| `course.yaml` | the title (with its own inks), subtitle, audience, concept labels and chapter titles and summaries are `{ en, fr }` |
| Glossary | every entry a localized definition; a title is one string for all languages, so the titled entries keep their English title, and a section's link names the term in French |
| Question bank | `questions.fr.yaml`, the same ids and versions with French words; `questions.fr.lock.json` is written by the compiler, as `questions.lock.json` is |

Its id is `bench-psu-fr`, distinct from the fixture's, and the bank's `learn`
and `explain` references point into this course.

What is still English, by the format: the tutor's role, institution,
qualifications and specialties (one language for all), the course footer (not
carried into the course), a reference's real-world title and author, and the
quote under the wrap-up's first list item, which is never shown (the fixture's
`content-not-kept` warning) and is left out of `fr.md` so it is not warned twice.

## Building it

```sh
# From src/core/, in any checkout under C:\ExSightory
node packages/insight-core/bin/insight-compile.js C:/ExSightory/courses/test-courses/test-course-fr/src --out ../../.tmp-out/bench-psu-fr.insightcourse
```

It compiles with exactly the fixture's diagnostics and nothing more: no
`translation-mismatch`, no `bank-untranslated`, and every French block within
the same screen budgets as its English.

The assets are the fixture's, copied; `../test-course/tools/` regenerates them
there.
