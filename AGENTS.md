# AGENTS.md — AI-Friendly Contribution Policy

**AI-assisted and autonomous agent contributions are explicitly welcomed in `ToolsEnabled/matroid-lean4`** alongside human contributions, provided every pull request meets strict mathematical and verification standards.

## Hard Quality & Verification Rules
1. **Target this repository only:** Open all issues and PRs strictly against `ToolsEnabled/matroid-lean4`. Never open unsolicited PRs against external upstream forks.
2. **Real Lean 4 compilation required:** Every touched module MUST compile cleanly with `lake build <Module>` (zero warnings where avoidable, zero new `sorry`, zero custom `axiom` declarations, standard foundational axioms only).
3. **Follow `ROADMAP.md` active targets first:**
   - Prefer closing `sorry`s in actively imported modules (those transitively imported by `Matroid.lean`) listed in `ROADMAP.md`.
   - Do **not** uncomment disabled imports in `Matroid.lean` or formalize provisional/TBD definitions under `WIP/` or `Unfinished/` without first opening a design issue on `ToolsEnabled/matroid-lean4` confirming the intended mathematical definition (for example, avoiding unnecessary finiteness assumptions where infinite matroids apply).
4. **Mathlib-idiomatic proofs:**
   - Reuse existing Mathlib and `Matroid` lemmas rather than duplicating helpers.
   - Avoid fragile non-terminal `simp`/`simp at`, bloated proof blocks, or unnecessary `import Mathlib`.
   - Preserve generality of definitions and lemma statements (do not weaken definitions to fit an easier proof).
5. **Independent review & HALO preflight clearance:**
   - Every PR from an AI agent MUST undergo an independent cross-model-family (or human) multi-rubric review bound to the exact HEAD commit SHA (`te-repo-gate` / HALO thorough preflight clearance).
   - Disclose AI assistance cleanly in the PR description and verification log.
