# AI-Assisted Authoring

Shared material and submissions for evaluating computable guideline content
authored with AI agents, organized by connectathon. Participants may use any
agent framework, harness or model. Each submission includes the session logs,
the generated FHIR content, and a completed evaluation form, so runs can be
compared across frameworks, models and connectathons.

## Layout

Each connectathon has its own directory, named `connectathon-<YYYY>-<MM>`
(for example `connectathon-2027-01`).

```
ai-authoring/
├── README.md                             # this file
├── self-assessment-form.md               # blank evaluation form, shared across connectathons
└── connectathon-<YYYY>-<MM>/
    ├── cases/                            # shared case materials, one directory per case
    │   └── <case-id>/
    │       ├── README.md                 # task, sources, target, data standard
    │       ├── sources/                  # pinned source documents, or links if licensed
    │       └── tests/                    # test patients and frozen expected results
    └── submissions/
        └── <participant>/                # person or team
            └── <case-id>/
                └── <run-id>/
                    ├── logs/             # session transcripts and agent logs (redacted)
                    ├── output/           # generated FHIR content: package.tgz or bundle.json
                    └── eval/
                        ├── self-assessment-form.md   # completed evaluation form
                        └── results/                  # test results, validator OperationOutcomes
```

## How to submit a run

1. Pick a connectathon directory and a case from its `cases/`.
2. Create `connectathon-<YYYY>-<MM>/submissions/<participant>/<case-id>/<run-id>/`.
   - `<participant>`: your GitHub username or team name, lowercase.
   - `<run-id>`: `<date>-<framework>-<model>-<mode>`, for example
     `2027-01-17-rh-skills-opus-guided`.
3. Add your session logs to `logs/`. **Redact secrets first** (see below).
4. Add the generated FHIR content to `output/`.
5. Copy [`self-assessment-form.md`](self-assessment-form.md) into `eval/` and
   complete it, including the
   Session details (framework, harness, model, run mode). Add any test or
   validator results to `eval/results/`.
6. Open a pull request that only touches your own
   `connectathon-<YYYY>-<MM>/submissions/<participant>/` directory.

## Adding a connectathon

Create `connectathon-<YYYY>-<MM>/` with `cases/` and `submissions/`, and add a
set of case materials for each case offered.

## Rules

- Only write inside your own `submissions/<participant>/` directory.
- One run per `<run-id>` directory. Don't overwrite earlier runs; add a new one.
- Never commit API keys, tokens, credentials, patient data, or local file paths
  that identify people or machines.
- Test patients must be synthetic.

## Things to decide

- **Secrets in logs.** Agent transcripts can contain API keys, tokens and
  local paths. Decide on a required redaction step (manual checklist or a
  script) before logs are committed.
- **Large files.** Logs and packages can be large. Decide whether to use Git
  LFS for `logs/` and `*.tgz`, or set a size limit per run.
- **Licensed content.** This repository is public. Check each source's license
  before committing it. US government works and openly licensed documents can
  usually be committed with attribution; society and journal-published
  guidelines usually can't without permission. VSAC ValueSet expansions and
  SNOMED CT / RxNorm content under UMLS terms can't be committed. Record each
  source's redistribution basis in the case materials, and commit links and
  versions for anything that can't be redistributed.
- **Evaluation form versioning.** The form will change between connectathons.
  Decide how its version is recorded in each completed form, so results from
  different versions aren't compared as if they were the same.
- **Case selection.** Decide which cases are offered at each connectathon, who
  maintains each case's materials, and how sources and expected results are pinned.
- **Results summary.** Decide whether to generate a summary table across
  submissions from the Session details in each completed form, and where it
  lives.
