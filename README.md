# Mathematics in Lean — my progress

My exercises and notes while working through [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/).

This repository includes unfinished exercises and experiments; a saved checkpoint does not imply that every proof compiles.

## Project layout

- `MIL/`: chapter files with my exercise attempts and notes.
- `PROGRESS.md`: study log and sections in progress.
- `lean-toolchain`: pinned Lean version (v4.21.0).
- `lakefile.toml` and `lake-manifest.json`: pinned dependencies, including Mathlib.
- `README_TUTORIAL.md`: the original tutorial documentation.

## Working in VS Code

Open this repository's root folder and use the recommended Lean 4 extension. Open a file under `MIL/` to work with Lean InfoView.

On a fresh clone, run `lake exe cache get` to download compiled Mathlib dependencies. To check a particular file, run, for example:

```sh
lake env lean MIL/C11_Topology/S01_Filters.lean
```

After each study session, save the relevant files, review changes in Source Control, commit with a descriptive message, and push to `origin`.

## Git remotes and updates

- `origin`: my progress repository.
- `upstream`: the official `leanprover-community/mathematics_in_lean` repository.

The existing branch is `master`. Keep Lean and Mathlib pinned together. Updating the tutorial or dependencies is a separate task: commit current work first, fetch `upstream`, and review the changes before merging, since my exercises modify the tutorial files directly.

## Attribution

Based on [leanprover-community/mathematics_in_lean](https://github.com/leanprover-community/mathematics_in_lean). Original attribution and the Apache 2.0 license are retained; see `LICENSE` and `README_TUTORIAL.md`.
