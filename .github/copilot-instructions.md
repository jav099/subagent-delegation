# Copilot Instructions

This project is for a presentation on why delegating to subagents is beneficial and important.

## Source of truth

`presentation-structure.md` is the source of truth for the **structure, ordering, and some wording**
of the presentation.

## Keep the two presentation files in sync

The presentation exists as two files that must **always be kept in sync**:

- `presentation.html` — the full slide deck: every slide with its diagrams, layout, styling, and
  animations. This is what gets presented.
- `presentation.md` — a 1:1 text mirror of the deck containing **only the title and text content of
  each slide** (no diagram markup). This is the easy-to-edit wording source.

Rules:
- The two files map 1:1, slide for slide, in the same order.
- When wording changes in `presentation.md`, update the matching slide text in `presentation.html`.
- When slide text changes in `presentation.html`, update `presentation.md` to match.
- When adding, removing, or reordering slides, do it in **both** files so they stay aligned.
- `presentation.md` holds titles and text only; diagrams and visual structure live only in
  `presentation.html`.

Do not use the old `subagent-delegation.html` file for anything; it is outdated and its design is
not used.
