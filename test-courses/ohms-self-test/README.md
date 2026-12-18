# Ohm's law self-test

The shared **Self-Paced** test (`kind: idt`; crossing 2594): a free self-test a student sits alone, as one is published.
`allows` holds `self-test` and `self-paced` only, `keys: packaged`, `licence.price: free`. Every question is filed as
Self-Paced requires (`knowledge` with a concept declared in `course.yaml`, `learn`, `explain.ref`, a misconception for
each wrong choice), so `compileCourse` gives no error.

| Question | Kind | What it drives |
|---|---|---|
| `divider@1` | flash (one choice) | a single choice, explained |
| `current@1` | numeric, 2 A ± 0.05 | a single question that is not an item in parts |
| `cylinder@1` | quiz in two parts | an item in parts naming a picture member, `assets/shared/figures/cylinder.svg` |

Its one warning (`subsection-without-learner-action` on `010-teach`) is right for a test: that page is where a wrong
answer sends the student to learn, and asks nothing itself.

```sh
# from src/core
node packages/insight-core/bin/insight-compile.js C:/ExSightory/courses/test-courses/ohms-self-test/src --out <dir>
```
