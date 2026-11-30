# Delivery Factory for Codex

## How can a team trust an AI-assisted release?

AI agents can split a ticket and change files in parallel. A reviewer still has to make a decision about one exact version of the software. When the work is spread across agents, checkouts and test runs, it can be hard to tell who owned each part, whether the pieces meet the same acceptance criteria, and which version actually passed. A reviewer may have to reconstruct that history before they can approve the change.

**I wanted that handoff to be reviewable from the start.** Delivery Factory is a prototype that gives contributors a shared outcome and clear file ownership, ties each check result to the files it tested, and gives the reviewer a way to reproduce the result independently. The goal is to let more contributors work in parallel while keeping the decision to release grounded in evidence.

The fictional Noticeboard trial exposed a particularly easy mistake to make. The source changed while the Git commit stayed the same, and the earlier result still said “passed.” The factory detected the mismatch and rejected the old result. A reviewer later reproduced a pass on the delivered revision.

![The Noticeboard brief splits into backend counting and frontend display. The baseline passes. With the same Git commit but changed files, the factory rejects the stale pass and the new failing result. After implementation, the check passes. A clean checkout reproduces the pass with the same commit and file fingerprint.](assets/noticeboard-review-evidence.png)

*The top panel illustrates the live agent trial. The lower panel traces the separate automated verification through a fresh clone of the delivered revision.*

## What is a software factory?

A software factory is a repeatable workflow for taking a change from a ticket to a reviewable delivery. It defines who owns each part of the work, which checks must run, and what evidence the reviewer receives. Each project can bring its own tools and still use the same workflow.

In this project, the factory turns a ticket into separate briefs for backend, frontend and test work, all based on the same acceptance criteria. It runs the project's checks and records the result alongside the Git revision and a fingerprint of the files tested. The reviewer can rerun the checks from a clean checkout and verify that the evidence applies to the delivered change.

## Problems solved

The factory makes four parts of the handoff explicit, from who owns the work to how a reviewer can check it in a different checkout.

| Problem | Design decision | What the trial showed |
|---|---|---|
| **Work can overlap when a ticket is split.** Backend, frontend and test workers need a shared outcome and clear file ownership. | Give each worker a ticket brief with the acceptance criteria and the files assigned to that role. Give the reviewer the full ticket scope. | The generated worker briefs covered all ticket files without overlap. In the live Noticeboard trial, separate backend and frontend agents worked from their own briefs against an agreed interface. |
| **A passing result can outlive the code it tested.** This can happen before the next commit, while the visible Git revision is still the same. | Record the Git revision, a fingerprint of the working files and details about the check and its runtime. Compare that evidence with the checkout under review before accepting the result. | Adding an acceptance test made the old pass stale. The verification step rejected it while the baseline commit was still checked out. It also rejected the new result because the acceptance test failed. |
| **A reviewer needs a result they can reproduce.** A passing result from the implementation workspace leaves open whether the committed change contains everything required. | Give the reviewer the delivered revision and the project’s check command so they can generate their own evidence. | Both automated trials reran the check in a fresh clone. The delivery and review checkouts were clean, and both results matched the same Git revision and file fingerprint. |
| **A delivery workflow needs to fit each project’s tools.** Different repositories use different commands, file layouts and ownership boundaries. | Keep those choices in a project profile so the factory can run the project’s checks through the same command-line workflow. | The same factory delivered an open-notice count in a Python project and a reorder list in a Node.js project, using different check commands and file layouts. |

## The Noticeboard walkthrough

The ticket was small enough to see the whole handoff. The page needed to show the number of open notices, including zero, one and multiple notices. Both agent briefs specified what the backend would return and what the page would display.

1. **Record the baseline.** The existing check passed before the implementation changed.
2. **Exercise the failure.** The new acceptance test failed because the feature was missing. The factory rejected the earlier passing evidence after the file change and withheld verification for the new failing result.
3. **Deliver and review.** The agents implemented the backend count and the frontend display. The updated check passed, and an independent reviewer reran it on the delivered revision. The separate automated trial exercised the same handoff from a fresh Git clone.

## My contribution

I set two goals and worked with Codex agents on the implementation and testing. The workflow had to fit more than one technology stack, and the end-to-end trial had to prove that a reviewer could recover from a failed check or a stale pass. The Python and Node.js examples tested the first goal. The Noticeboard walkthrough made the second visible.

## Results and limits

All **18 tests passed** on macOS ARM64 with Python 3.9 and 3.12, including both fictional end-to-end deliveries. The fixture runs tested the workflow through the actual command line. The live coordination trial used native Codex agents for the Noticeboard change.

The prototype demonstrates a repeatable way to verify a handoff in a local trial. The verification step checks the result against the recorded source and runtime details. Release approval stays with the people responsible for the change. Hosted CI on Linux and Windows, installation in a fresh Codex profile and a handoff between two human developers remain unverified.
