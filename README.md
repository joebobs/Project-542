# Chat README: CVPR paper placeholders (10 Dec 2026)

## Discussion
- Made placeholders for the CVPR 2026 template using the 4 Dec training handoff.
- Replaced the template sections (`2_formatting`, `3_finalcopy`) with: abstract, intro, related work, method, experiments, results, discussion and limitations, and a supplement.
- The user is writing the abstract and intro, so those two files are empty skeletons with paragraph and contribution slots.
- Gaps are marked `\todo{}` in red. To list them all: `grep -n todo sec/*.tex`.

## Learnings and flags
- **The 7.6σ ImageNet B−AC gap is unmatched.** ImageNet KID for AC@11,521 was never computed, so that figure compares against AC@8,155. Recompute it before quoting.
- Arm C numbers, optimizer settings, OpenUS loss weight and the fourth lesion subtype are not in the handoff.
- The downstream segmentation result is the main missing piece. The abstract and conclusion depend on it.
- Citation keys are `TODO_*` placeholders. Add the real entries to `main.bib`.
- Added `booktabs` and `amsmath` to `main.tex`. Remove them if `preamble.tex` already loads them.
