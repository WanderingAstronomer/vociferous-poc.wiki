# View: Refine

The **RefineView** is the SLM-powered refinement workspace. Select a transcript, optionally customize the instructions, and watch the small language model transform raw speech into polished text.

<<<<<<< HEAD
![Refinement View](images/refinement_view.png)
=======
![Refinement View](wiki/images/refinement_view.png)
>>>>>>> 1dd9597 (v6.0.0 — Complete Wiki Overhaul)

---

## Layout

- **Empty State** — Prompt to navigate from Transcribe or Transcripts to select a transcript
- **Two-Column View** — Original text (left) and refined/suggestion (right)
- **Prompts Panel** — Saved prompt selector and custom instructions input
- **Analytics Strip** — Before/after metrics comparison
- **Action Buttons** — Refine, Accept, Discard, Copy, Edit

---

## Workflow

1. **Select a transcript** — Navigate here from TranscribeView (click "Refine") or TranscriptsView (select + "Refine")
2. **Customize instructions** (optional) — Enter custom refinement instructions or load a saved prompt
3. **Click Refine** — Sends the transcript to the SLM with the selected refinement level
4. **Review the result** — Compare original and refined text side-by-side, toggle diff view
5. **Accept or Discard** — Accept commits the refined text to the database; Discard throws it away

---

## Refinement Levels

| Level | Name | Behavior |
|-------|------|----------|
| 1 | Literal | Minimal cleanup — punctuation and capitalization only |
| 2 | Structural | Default. Sentence structure and flow improvements |
| 3 | Neutral | Moderate rewriting while preserving meaning |
| 4 | Intent | Heavier rewriting focused on conveying the speaker's intent |
| 5 | Overkill | Maximum transformation — complete rewrite for clarity |

See [Refinement System](Refinement-System) for the full technical details on prompt construction and chain-of-thought processing.

---

## Custom Instructions

### Inline Instructions

Type custom instructions into the text area below the level selector. These are appended to the system prompt as additional guidance for the SLM.

### Saved Prompts

Transcripts tagged with the `Prompt` system tag are treated as saved instruction templates:

- **Load** — Select from the dropdown to populate the custom instructions field
- **Edit** — Click the edit button to jump to EditView for that prompt transcript
- **Create** — Write your instructions as a transcript, then tag it with `Prompt`

This is a power-user feature for people who want consistent refinement behavior across sessions.

---

## Diff View

Toggle the diff view to see exactly what changed between the original and refined text:

- Additions highlighted in green
- Removals highlighted in red
- DiffView component renders a side-by-side comparison

---

## Analytics Comparison

After refinement completes, the analytics strip shows before/after metrics:

| Metric | Shows |
|--------|-------|
| **Word Count** | Delta (+ or −) |
| **Filler Words** | Reduction count |
| **FK Grade** | Readability shift |

Deltas are color-coded: improvements in green, regressions in amber.

---

## Bulk Refinement

While primarily a single-transcript workspace, RefineView tracks bulk refinement progress initiated from TranscriptsView:

- Progress bar with completed / failed / total
- Cancel button
- Spot-check continuation on completion

See [View: Transcripts](View-Transcripts) for the full bulk refinement workflow.

---

## WebSocket Events

| Event | Effect |
|-------|--------|
| `refinement_complete` | Update refined text, stop timer, show completion toast |
| `refinement_error` | Show error message, reset UI |
| `refinement_progress` | Update status message ("Preparing…", "Processing…") |
| `bulk_refinement_started` | Initialize bulk progress tracking |
| `bulk_refinement_progress` | Update bulk progress bar |
| `bulk_refinement_complete` | Show summary, offer spot-check |
| `bulk_refinement_error` | Show bulk error |

---

## See Also

- [Refinement System](Refinement-System) — SLM architecture, prompt construction, chain-of-thought
- [View: Edit](View-Edit) — Edit refined text or saved prompts
- [View: Transcripts](View-Transcripts) — Bulk refinement from the library
