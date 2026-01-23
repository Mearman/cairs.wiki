# 1. Introduction

SPIRAL is a portable, JSON-first intermediate representation for mathematical and logical computation. It separates semantics from execution so documents can be validated, analysed, and executed (or code-generated) without binding to a single runtime.

Who it’s for:
- Language/runtime implementers wanting a stable IR across targets
- Verification/analysis tools needing structured semantics without runtime deps
- Teaching/learning IR design across declarative, computational, and imperative layers

What it provides:
- **AIR** — algebraic meaning (pure, non-recursive, declarative)
- **CIR** — computational constructs (lambdas, recursion, fixpoints)
- **EIR** — imperative execution (sequencing, mutation, loops, effects)
- **PIR** — async/parallel execution (spawn, await, channels, select, race)
- **LIR** — CFG form for code generation and optimization

Design principles:
- Declarative first: expressions describe meaning before execution strategy
- Layered extension: each layer is a superset, preserving prior semantics
- Portable artifacts: JSON schemas for validation; no runtime dependencies required
- Tooling included: example runner and tests to validate documents end-to-end
