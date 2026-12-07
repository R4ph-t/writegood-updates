# WriteGood 0.4.1

A bigger dossier that no longer squeezes your article, and each AI action gets only the part it needs.

- **The dossier has its own budget.** Its cap goes from 20k to 60k tokens, and the files in it no longer count against your article's budget, so a full dossier never cuts the article down to an excerpt. You can change the cap with `dossierMaxTokens` in `ai-features.json`.
- **Each action gets only what it needs.** Chat, Ask AI, Expand, Continue, the reviews and the interview read the whole dossier. Improve, Shorten, Condense, Simplify and Remove Passive read only the Brief and Style examples. Proofread and Synonyms read none of it. Each action has a `dossier` setting in `ai-features.json` if you want to change what it gets.

Requires a Mac with Apple silicon and macOS 26.
