# Mock Examinations

Two fixed forms are defined in `data/mock-exams.json`. Each has 60 unique,
original questions, a 120-minute limit, a 70% threshold, and an ACS Area
distribution matching the PSI UAG Applicant Information Bulletin weights
(Form A: 29/12/3/1/15 and Form B: 28/12/3/2/15 for Areas I–V). `data/card-questions.json` contains
each key (`correctIndex`), rationale, ACS mapping, remediation and citation.
Printable versions with deterministically shuffled choices and full answer keys
are available as `study/mock-exam-a.md` and `study/mock-exam-b.md`.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Build-QuestionBank.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Build-MockExamDocs.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\validation\Test-MockExams.ps1
```

## Release status

Both forms are `release-reviewed`. All 150 generated questions use durable,
question-specific overrides from `data/distractor-overrides.json`; each override
records its review method, date and the SHA-256 of the card answer it was
reviewed against. Release validation rejects a form whose status is not
reviewed or any question whose `distractorReview` is not `approved`.

An override replaces all four choices, including the correct one. When a card
answer changes, the build fails for that question until someone re-reviews its
override choices and records the new answer with
`tools/Build-QuestionBank.ps1 -AcceptCurrentAnswers`. CI runs
`tools/Build-QuestionBank.ps1 -Check`, which also fails when the generated bank
or forms were not rebuilt after a source change. These are original practice questions, not reproduced FAA items.

The records already provide machine-readable answer keys and explanations. After
a practice attempt, remediate each missed ACS code in its mapped lesson, card and
exercise rather than memorizing form order.
