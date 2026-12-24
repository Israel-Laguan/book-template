# Planning board

The one place to see what is decided, what is open, and what is ready to work on.

```mermaid
flowchart LR
  I[Idea] --> P[Plan]
  P -->|open questions| S[Spikes]
  S -->|dated decision| F[Feedback:<br/>update the plan]
  F --> T[Tasks]
  T -->|lint + human read| D[Done]
  T -.new questions.-> S
```

1. **Idea.** [`idea.md`](idea.md): what the book is, for whom, and its outline.
2. **Plan.** Strategy documents in this folder say what we want and why.
3. **Spikes.** Each question the plan can't answer by assumption gets a short investigation: a prototype, a measurement, some research or a decision. Write it from the [template](templates/spike.md) into `spikes/`.
4. **Feedback.** Closing a spike updates the plan and the decision log.
5. **Tasks.** Only then are tasks written, one file per chapter ([template](templates/chapter.md)) or per area that crosses chapters ([template](templates/cross.md)). Until then, those files hold a backlog.

## Spikes

| ID | Question | Status | Gates |
|---|---|---|---|
| S-01 | What does the voice sound like? Write one model chapter and describe it in the voice guide. | open | every chapter |
| S-02 | Which rules and limits does the lint enforce? Measure the model chapter first. | open | every chapter |
| S-03 | Which sources is the book built on, and which editions? | open | the bibliography |

These three are the ones most books need first. Change them to suit yours.

## Tasks

| File | What | Status |
|---|---|---|

## Conventions

- **IDs.** Spikes are `S-01`. Chapters are `I-07`, front matter `I-F1`, back matter `I-B1`. Tasks add a number: `I-07.T3`.
- **Status.** Spikes go `open → in progress → closed`. Files and tasks go `backlog → ready → in progress → review → done`.
- **Commits.** One task per commit where practical, with its ID first: `I-07.T3: rewrite the harbour chapter`.

**To close a spike:** write its findings and dated decision, update each plan it names, write the tasks it unblocks, then update this board.

## Decision log

| Date | Decision | From |
|---|---|---|
