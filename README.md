# One-Edge Entry to Marked-Sink Faces and a Linear Diameter Bound (指定汇点面的一步可达性与线性直径上界)

Zuan Fan (范祖桉), Hainan Normal University (海南师范大学)

The Lean-verified result applies to **every finite fixed skeleton**. A marked-sink
face contains or is adjacent to every vertex, and the polytope diameter is at
most max(0, n − 2). PROOF.md has the mathematical statements and proof.

## Reproduce

Use Lean 4.24.0 and mathlib v4.24.0 at f897ebcf72cd16f89ab4577d0c826cd14afaafc7.
From that mathlib checkout:

    lake exe cache get Mathlib.Analysis.Convex.Extreme Mathlib.Data.Real.Basic \
      Mathlib.Tactic.Linarith Mathlib.Tactic.Ring
    lake env lean -E warning /absolute/path/to/GeneralMarkedSink.lean

The source is standalone apart from mathlib. The principal declarations are
SinkEdge.marked_sink_face_vertex_entry and SinkEdge.fixedSkeletonDiameterLinear.
VERIFY.log records the build and standard-axiom audit; SHA256SUMS covers every
deliverable. No sorry, unproved problem-specific axiom, or finite experiment
is used in either theorem.

The marked-sink theorem considers any suitable sink endpoint, not necessarily
the one obtained by only reversing arrows at the marked vertex. This distinction
is essential when comparing with the original Conjecture 1.
