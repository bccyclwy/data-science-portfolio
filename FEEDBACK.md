# Review and revision record

## AI-assisted review, 4 December 2026

Reviewer type: AI assistant (Codex), not a classmate.

Review finding: the site reports negative correlations, lagged comparisons and adjusted p-values, but a reader new to statistics may confuse a smaller annual increase with a fall in the marriage-age level, interpret a lag as a causal delay, or misread a small per-model p-value.

Improvement: added “How to read these results” with plain-language explanations of the negative annual-change correlation, the lagged comparison, and the separate purposes of HAC uncertainty and Holm adjustment.

Improvement commit: https://github.com/bccyclwy/data-science-portfolio/commit/b8affc92d7199be5b97c220fc79b30f61c57c4da

Validation: the revised Markdown retains the three local chart references, the project/Notebook/source links and the research findings. The final deployment and live-page checks are documented in VERIFICATION.md.

## Required classmate review

Status: not completed; skipped at the student's request for this release. The AI review does not satisfy the requirement for a real classmate review. No classmate feedback, identity or meeting has been invented.

For follow-up, ask a classmate to identify the research purpose, main finding and one limitation, and suggest an improvement. Record their actual feedback and the associated revision commit.

## Second review: simulated peer-review questions

Reviewer: Codex, an AI assistant acting as a simulated reader; this is not a real classmate review.

- Purpose identified: examine annual housing-price changes and first-marriage timing/composition in Hong Kong, 1997–2025.
- Main finding identified: first marriages shifted toward older ages; the female 30–34 share rose by 20.32 percentage points. Housing-price annual associations are sensitive, and none of four primary tests passes Holm adjustment at 5%.
- Limitation identified: 29 annual aggregate observations and omitted economic variables prevent causal conclusions about individual marriage decisions.
- Review suggestion: these answers are distributed across a long page. Put purpose, finding and limitation together near the beginning of the project showcase so readers can identify them before scrolling through the figures.
- Implemented revision: added the three-row “Project at a glance” table directly after the research question. Existing charts, source notes, limitations and statistical explanations are retained.
- Revision evidence: the commit adding this section of FEEDBACK.md also adds the summary table to index.md. Inspect the file history to see the exact corresponding change.

The AI review and its revision are completed. The course requirement for a real classmate review remains open; no checklist box claiming a human reviewer has been checked.
