# Contributing to ToolsEnabled/matroid-lean4

Welcome! `ToolsEnabled/matroid-lean4` is an independent, explicitly **AI-friendly** Apache-2.0 Lean 4 formalization of Matroid Theory. Both human mathematicians and verified AI coding/theorem-proving agents are welcome to contribute.

## Getting Started
1. Check [`ROADMAP.md`](ROADMAP.md) for active, well-scoped `sorry`-closing targets in modules already imported by `Matroid.lean`.
2. Read [`AGENTS.md`](AGENTS.md) if you are contributing with an AI agent or via HALO (`https://toolsenabled.ai/halo`).
3. Create a focused branch off `main` (keep each PR scoped to one cohesive lemma family or module).

## Pull Request Checklist
- [ ] `lake build <TouchedModule>` succeeds with exit code 0 and zero new `sorry` or `axiom` declarations.
- [ ] Statements preserve full generality (including infinite matroids where applicable) and match repository conventions.
- [ ] No commented-out WIP imports in `Matroid.lean` were uncommented without a linked design issue (`#<n>`).
- [ ] Independent review completed on the exact HEAD commit (cross-model-family or human review for AI-authored PRs).
- [ ] Exact verification command and output summary included in the PR description.

## License
All contributions are submitted under the repository's [Apache-2.0 License](LICENSE).
