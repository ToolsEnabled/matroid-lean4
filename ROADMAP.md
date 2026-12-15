# Roadmap — Active Proof Targets

This roadmap lists actively imported modules (transitively imported by `Matroid.lean`) with open proof obligations suitable for focused, verified pull requests.

## Tier 1 — Active Modules with Open `sorry` Targets
Pull requests closing `sorry`s in these active modules are welcome immediately without prior design discussion (provided definitions and theorem signatures remain intact and `lake build` passes):

- `Matroid.Axioms.Circuit` (4 open targets)
- `Matroid.Binary.Crossing` (1 open target)
- `Matroid.Connectivity.Fan.Basic` (4 open targets)
- `Matroid.Connectivity.Separation.Infinite` (1 open target)
- `Matroid.Connectivity.Splitter.Cretaceous` (1 open target)
- `Matroid.Constructions.Small` (1 open target)
- `Matroid.Extension.Perturbation` (2 open targets)
- `Matroid.Flat.LowRank` (2 open targets)
- `Matroid.ForMathlib.List.Basic` (1 open target)
- `Matroid.ForMathlib.Matroid.Map` (1 open target)
- `Matroid.ForMathlib.Tactic.ENatToNat` (3 open targets)
- `Matroid.GraphTheory.Graph.Connected.Component` (1 open target)
- `Matroid.GraphTheory.Graph.Connected.Construction` (2 open targets)
- `Matroid.GraphTheory.Graph.Connected.MixedLineGraph` (1 open target)
- `Matroid.GraphTheory.Graph.Connected.Subgraph` (1 open target)
- `Matroid.GraphTheory.Graph.Constructions.Random` (6 open targets)
- `Matroid.GraphTheory.Graph.Degree.Max` (1 open target)
- `Matroid.GraphTheory.Graph.Independent` (9 open targets)
- `Matroid.GraphTheory.Graph.Lattice` (10 open targets)
- `Matroid.GraphTheory.Graph.Matching.Defs` (2 open targets)
- `Matroid.GraphTheory.Graph.Minor.Walk` (1 open target)
- `Matroid.GraphTheory.Graph.Subgraph.Defs` (1 open target)
- `Matroid.GraphTheory.Graph.WList.Cycle` (1 open target)
- `Matroid.GraphTheory.Graph.WList.Operations` (7 open targets)
- `Matroid.Parallel.Basic` (1 open target)

## Tier 2 — Draft / Disabled Modules (Design Issue Required First)
Files under `WIP/`, `Unfinished/`, and commented-out imports in `Matroid.lean` (such as `Gammoid`, `EdgeColoring`, `TutteBerge`, `SeriesParallel`, `ModularSum`) contain provisional definitions that may require redesign (for instance, supporting infinite matroids cleanly). Open a GitHub issue on `ToolsEnabled/matroid-lean4` to agree on the exact definition before submitting proofs for Tier 2 modules.
