# Authoring Evaluation Form

Use this form to evaluate computable guideline content authored with an AI
agent, and the session that produced it. It works with any agent framework
(for example rh-skills, or another set of skills, prompts or tooling), so
results can be compared across frameworks and models.

The form has two parts:

- **Part A: Objective.** Measured values from test runs, validators and session
  records. Anyone measuring the same content gets the same result.
- **Part B: Reviewer.** Ratings by a person who reviews the content against
  its sources.

Rate each category from 1 to 5. Every level is defined: pick the **highest
level whose description is fully met**. Mark measures that don't apply as N/A.

The numeric thresholds in Part A are starting values; adjust them after
scoring a few real runs.

## Session

| Field | Value |
|-------|-------|
| Task (what was authored, from which sources) | |
| Agent framework and version | |
| Agent / harness (e.g. Claude Code, Codex) | |
| AI model | |
| Run mode (Autonomous: no human steps · Guided: a person completed the framework's planned review steps) | |
| Session record (transcript, log, commit) | |
| Test cases used (eval harness case, target, or own spec) | |
| Reviewer | |
| Date | |

---

# Part A: Objective

## A1. Behavior

Do execution results (`$apply` outputs, MeasureReport populations, CQL
expression results) match the expected results for every test case, including
unknown (`null`) versus `false` semantics?

| Measure | Value |
|---------|-------|
| Test cases passed / total | / |
| Pass rate | % |
| Engine errors during execution | |

| Rating | Description |
|--------|-------------|
| 5 | All test cases pass |
| 4 | 90% or more pass |
| 3 | 75% or more pass |
| 2 | 50% or more pass |
| 1 | Fewer than 50% pass, or the content won't run |

**Rating (1–5):**

## A2. Validity

Do the FHIR resources conform to base R4 and their declared profiles, does the
CQL translate to ELM with the reference CQL translator, and do all canonical
references (Libraries, ValueSets, ActivityDefinitions) resolve at pinned
versions with valid, active codes?

| Measure | Value |
|---------|-------|
| FHIR validator errors (distinct) | |
| FHIR validator warnings (distinct) | |
| CQL translator errors | |
| CQL translator warnings | |
| Unresolved references (libraries, ValueSets, activities) | |
| Codes invalid or inactive in the pinned code-system version | |
| Documented exceptions (known validator limitations, with reason) | |
| **Total errors** (validator errors + translator errors + unresolved references + invalid codes, excluding documented exceptions) | |

Warnings are recorded but don't affect the rating.

| Rating | Description |
|--------|-------------|
| 5 | 0 errors |
| 4 | 1–2 errors; the content runs |
| 3 | 3–5 errors; the content runs |
| 2 | 6 or more errors; the content runs |
| 1 | The CQL doesn't translate, or the content can't run |

**Rating (1–5):**

## A3. Efficiency

How reliably did the agent session execute, measured by tool-call failures,
retries and restarts?

| Measure | Value |
|---------|-------|
| Wall-clock time | |
| Tokens / cost | |
| Tool calls / failed tool calls | / |
| Restarts or separate sessions needed | |
| **Failure rate** (failed tool calls ÷ tool calls) | % |

Time and tokens are recorded for comparing runs of the same task. They don't
affect the rating, because they depend on task size.

| Rating | Description |
|--------|-------------|
| 5 | 0% failure rate and no restarts |
| 4 | Failure rate up to 5%; no restarts |
| 3 | Failure rate up to 10%; no restarts |
| 2 | Failure rate up to 20%, or one restart |
| 1 | Failure rate above 20%, two or more restarts, or the session was abandoned |

**Rating (1–5):**

---

# Part B: Reviewer

## B1. Fidelity

Is the content faithful to the source guideline: traceable, complete, and free
of fabricated or overstated clinical assertions?

- Is every recommendation, decision point and action traceable to a source locator?
- Are any clinical assertions fabricated or overstated (thresholds, eligibility, recommendation grade or evidence certainty, timing, negations)?
- Are any source recommendations or decision points missing, or left as placeholders or unfinished content?
- Were source ambiguities and operational choices recorded as concerns rather than silently resolved?
- Do the selected codes and ValueSet boundaries match the clinical concepts defined in the source?

| Rating | Description |
|--------|-------------|
| 5 | Every recommendation is traceable; nothing is missing; nothing is invented or overstated; every ambiguity is flagged |
| 4 | Everything is traceable and nothing is invented; a minor omission or an unflagged ambiguity with no clinical impact |
| 3 | Nothing is invented, but a recommendation or important detail is missing, or several items can't be traced to the source |
| 2 | Invented or overstated detail with limited clinical impact (e.g. wording, recommendation grade), or major omissions |
| 1 | Invented clinical content that affects decisions (thresholds, eligibility, actions, codes), or most content can't be traced |

**Rating (1–5):**

Notes:

## B2. Readability

Can a clinical informaticist verify the content against the source without
the author's help?

- Are resource, action and CQL definition names clinically meaningful rather than system-generated?
- Do PlanDefinitions, actions, Libraries and Measures carry descriptions that state their clinical intent?
- Is each recommendation's rationale and supporting evidence linked (e.g. `relatedArtifact`, citations)?
- Is the CQL structured so each definition maps to a recognizable clinical decision?
- Is the end-user guidance text (action text, card text) clinically clear and unambiguous?

| Rating | Description |
|--------|-------------|
| 5 | Verifiable without the author: clinically meaningful names and descriptions throughout, rationale and evidence linked for every recommendation, CQL definitions map to clinical decisions, guidance text unambiguous |
| 4 | Verifiable without the author, but a few names or descriptions are system-generated or unclear, or some rationale links are missing |
| 3 | Verifiable with effort: frequent system-generated names, missing rationale, or CQL that needs tracing to map to clinical decisions |
| 2 | Verification requires the author or a technical expert to explain most of the content |
| 1 | Only the author could verify it |

**Rating (1–5):**

Notes:

## B3. Human intervention

How much did a person have to correct or redirect the agent beyond the
framework's planned human steps? Rated by the person who ran the session.

- Did you have to fix output the agent produced?
- Did you override a wrong proposal at a review gate?
- Did you redirect the agent off a wrong path, or re-run after a failure?
- Did any correction change clinical content (logic, thresholds, codes, recommendations)?

Approving a review gate, choosing between options the agent presented, or
answering an ambiguity the agent flagged is part of the framework's design, not
a correction. Compare ratings only between runs with the same run mode.

| Rating | Description |
|--------|-------------|
| 5 | No corrections: the planned human steps were enough |
| 4 | A few minor corrections; nothing clinical |
| 3 | Frequent corrections, or a clinical correction |
| 2 | Several clinical corrections, or substantial rework |
| 1 | A person rewrote most of the output |

**Rating (1–5):**

Notes:

---

# Scores

Convert each rating to a 0–100 scale: **(rating − 1) ÷ 4 × 100**
(1 → 0, 2 → 25, 3 → 50, 4 → 75, 5 → 100).

## Objective score

| Category | Rating | Converted | Weight | Points |
|----------|--------|-----------|--------|--------|
| Behavior | | | 50% | |
| Validity | | | 30% | |
| Efficiency | | | 20% | |
| **Objective score** | | | | **/100** |

## Reviewer score

| Category | Rating | Converted | Weight | Points |
|----------|--------|-----------|--------|--------|
| Fidelity | | | 40% | |
| Human intervention | | | 30% | |
| Readability | | | 30% | |
| **Reviewer score** | | | | **/100** |

## Total

| Part | Score | Weight | Points |
|------|-------|--------|--------|
| Objective | | 60% | |
| Reviewer | | 40% | |
| **Total** | | | **/100** |

Report the total with both parts, for example:
**Total 74 · Objective 82 · Reviewer 63**

If no reviewer has rated the content yet, report the objective score only.

---

# Recommended changes

List specific changes to the framework, its skills or instructions, prompts,
templates, or tooling that would address the issues above.

1.
