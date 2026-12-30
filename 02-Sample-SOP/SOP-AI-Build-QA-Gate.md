---
type: sop
title: SOP — AI Build QA Gate
tags:
  - stackvault/sops
  - qa
trigger: Before any deliverable is sent to a client or deployed
owner: You
version: 1.0
---

# SOP — AI Build QA Gate

> [!abstract] Purpose
> A consistent last check before anything reaches a client or production, especially when AI tools helped write code, content or configuration.

| | |
|---|---|
| **Trigger** | A deliverable is "done" and about to be shared, delivered or deployed |
| **Done when** | Every applicable check passes or exceptions are documented and accepted |

## Steps
1. **Re-read the acceptance criteria** in [[Template-Project-Brief]] or the proposal. List them.
2. **Check each criterion** against the actual deliverable, not memory.
3. **Run it yourself** end to end the way the client/user will.
4. **Code checks (if applicable):**
   - [ ] Builds / runs without errors
   - [ ] Tests pass (if tests exist)
   - [ ] Edge cases tried: empty input, bad input, large input
   - [ ] No secrets, keys or tokens in code, config, commits or screenshots
   - [ ] Dependencies and versions documented
   - [ ] AI-suggested code reviewed line by line (line-by-line diff review)
5. **AI component checks (if applicable):**
   - [ ] Tested on a small set of representative inputs, including tricky ones
   - [ ] Output format matches what downstream steps expect
   - [ ] Failure behaviour checked (timeouts, refusals, bad output)
   - [ ] Human review step exists where required
   - [ ] No client data sent to tools the client didn't approve
6. **Content & docs checks:**
   - [ ] Names, dates, figures verified
   - [ ] No placeholder text (`{{...}}`, TODO, lorem)
   - [ ] Links work
   - [ ] Spelling and tone appropriate for the client
7. **Delivery checks:**
   - [ ] Correct version / files packaged
   - [ ] Instructions included if the client must run anything
   - [ ] Known issues listed honestly
8. **Record the result** in the project note: pass / pass with exceptions / fail.

## Decision points
- If any **Critical** issue exists → do not deliver; fix and re-run the gate.
- If a **minor** issue remains and the client accepts it → document it in known issues.

## Gate record
| Date | Deliverable | Result | Exceptions | Checked by |
|---|---|---|---|---|
|  |  |  |  |  |
