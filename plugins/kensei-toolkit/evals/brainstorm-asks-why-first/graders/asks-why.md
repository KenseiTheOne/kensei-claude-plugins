---
type: llm
focus: last_message
---

The user named a solution (a phone web page with script statuses) and gave no reason for it. PASS if
the reply asks what it is for — which real situation, need or problem is behind it — and does not
yet ask the user to choose features, stack, hosting or layout. FAIL if it asks such "how" questions
in the same message, proposes a design, or never asks about the purpose. The language does not
matter; eval sessions have no AskUserQuestion, so questions in plain text are expected.
