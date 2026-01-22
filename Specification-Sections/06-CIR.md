# 6. CIR - Computational Intermediate Representation

## 6.1 Purpose
Extends AIR to express computation: algorithms, iteration/recursion, procedural traversal, convergence.

## 6.2 Relationship to AIR
Strict superset of AIR: every AIR doc is valid CIR; preserves AIR semantics; MUST NOT redefine AIR operators/defs.

## 6.3 Extensions
- `lambda(params, body)`
- `callExpr(fn, args)` (higher-order application)
- `fix(fn)` (fixpoint/recursion)
- Explicit control over evaluation structure

## 6.4 Invariants
1. AIR definitions remain pure/immutable.
2. CIR computations may reference AIR definitions.
3. CIR MUST NOT introduce side effects into AIR expressions.
4. CIR semantics reduce to AIR meaning.
