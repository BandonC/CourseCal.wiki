# Syllabus Parser

Source of truth: [`packages/syllabus-parser/README.md`](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/README.md) and the docs next to it: [`PROMPT_DESIGN.md`](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/docs/PROMPT_DESIGN.md), [`DATES.md`](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/docs/DATES.md), and [`EVALS.md`](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/docs/EVALS.md).

## API

```ts
parseSyllabus(
  text: string,
  context: {
    semesterStart: string; // ISO YYYY-MM-DD
    semesterEnd: string;
    today: string;
    timezone: string;
    readingWeeks?: { start: string; end: string }[];
    holidays?: string[];
  },
  options?: { llmClient?: LLMClient; dryRun?: boolean },
): Promise<Result<ParseResult, ParseError>>
```

- It returns a `Result` and doesn't throw for expected failures. The error kinds are `empty_input`, `input_too_large`, `llm_error`, and `invalid_response`.
- Context dates are ISO strings rather than `Date` objects. Converting a `Date` to a calendar day needs a timezone, which is a common source of off-by-one bugs.
- `dryRun` returns the assembled prompt without calling the model.
- `llmClient` lets tests and evals inject a stub or record/replay client ([ADR-004](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-004-pluggable-llm-client-interface.md)). Anthropic is the only implementation shipped. The model defaults to `claude-sonnet-4-6` and can be changed with `ANTHROPIC_MODEL`.

## Output schema

The schema is defined in Zod, and the TypeScript types are inferred from it. The same schema becomes the tool's `input_schema` for the model and is the library's public output type.

- `course`: name, code, instructor, semester bounds
- `deliverables[]`: title, type, due_date, due_time, weight_percent, notes, confidence, ambiguity_reason, and an optional `recurrence`
- `ambiguity_reason` is required whenever confidence isn't `high`. The schema enforces this.

![Confidence badges and a flagged deliverable](images/course-review.png)

- A list of explicit dates becomes separate one-off deliverables. `recurrence` is only used when the syllabus states a cadence ("weekly quizzes").

## Prompts

Prompts are versioned TypeScript string exports in `src/prompts/` (`v1.ts`, …). They aren't `.txt` files because the library doesn't touch the filesystem at runtime. Changing a prompt means adding a new version file, adding a row to the history table in `PROMPT_DESIGN.md`, and re-recording the evals. Existing versions are never edited in place.

The syllabus text is user-controlled, so it's a prompt-injection vector. The prompt wraps it in `<syllabus>…</syllabus>` and tells the model to treat the contents as data to extract from, not instructions to follow.

## Relative dates

The model returns relative phrases ("Week 6", "Monday after reading week") as text. A pure resolver turns them into dates:

| Form | Resolves to |
| --- | --- |
| `2026-10-20` | itself (idempotent) |
| `Week N` | start + (N−1) weeks |
| `Monday of Week 6` | that weekday, on a Monday-aligned week grid |
| `Monday after reading week` | the first such weekday after the reading week ends |

The resolver returns `ambiguous` (with the computed date attached) when a date falls on a holiday or in a reading week, and `out_of_bounds` when it's outside the semester. Property-based tests (fast-check) check that resolved dates stay within the semester, that Week N is exactly N−1 weeks after the start, and that absolute dates come back unchanged. Week numbers deliberately don't skip reading weeks; see `DATES.md`.

## Evals

The test set is ten real, hand-labeled syllabi from the University of Western Ontario (69 deliverables), stratified by format, discipline, and recurrence. Predictions are matched to labels one-to-one by title similarity. The comparison baseline is a simple regex parser.

| System | Recall | Precision | Type | Explicit-date | Weight | Recurrence |
| --- | --- | --- | --- | --- | --- | --- |
| **v2** | **98.6%** | **97.1%** | 100% | **100%** | 100% | 87.5%¹ |
| v1 | 98.6% | 90.7% | 98.5% | 100% | 100% | 87.5% |
| regex baseline | 43.5% | 39.0% | — | 15.0% | 4.5% | 0.0% |

¹ This is the committed run. v2 scored 75% on recurrence in 2 of 3 recordings, because it often loses one recurring series that v1 handled.

v2 changed one rule: an item counts only if it carries a grade weight. That removed v1's ungraded extras (practice homework, integrity and orientation quizzes) in every run. What's left is 1 miss and 2 false positives, all in one syllabus. Recurrence is still the least stable part between runs. Each prompt was recorded several times to measure that variance; see `EVALS.md`.

```sh
pnpm --filter @coursecal/syllabus-parser eval:replay    # re-score from the committed cache, no API calls
pnpm --filter @coursecal/syllabus-parser eval:check     # CI gate: fails on a cache miss or a metric below its floor
pnpm --filter @coursecal/syllabus-parser eval:record    # re-parse cache misses (spends tokens)
pnpm --filter @coursecal/syllabus-parser eval:baseline  # regex baseline only
```

CI ([`.github/workflows/evals.yml`](https://github.com/BandonC/CourseCal/blob/main/.github/workflows/evals.yml)) runs `eval:check` on every PR against the committed response cache. It needs no API key and costs nothing. The floors are recall ≥ 95%, precision ≥ 85%, and explicit-date accuracy ≥ 95%.
