This repository contains my personal modifications to the open-source project Strudel: https://codeberg.org/uzu/strudel.

I use Vim very intensively, and the upstream project currently has a few gaps for my workflow. As my changes are very specific and may not fit for generic usage, I keep my changes here as a set of patches. Let's see if I'm able to contribute to the main project over the time.

> Why this is not a usual fork

This repo is intentionally not a full copy of Strudel’s source code. It is a patch-only repository: it stores the diffs I apply on top of upstream Strudel.

In practice, it behaves like a fork for my needs (history, traceability, easy recovery of changes over time), while keeping the upstream source hosted where the community wants it.

> Why a patch-only workflow

The Strudel community moved the main repository from GitHub to Codeberg and explicitly asked people not to fork the source code on GitHub.

I want to actively respect that choice. At the same time, I prefer not to juggle multiple hosted repositories. This “in-between” approach lets me track my customizations over time (as patches). Share/backup my work without re-hosting the upstream source. Stay aligned with the project’s hosting preference.
