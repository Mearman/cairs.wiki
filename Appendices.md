# Appendices

## Layering invariants (normative)
- AIR purity: operators/definitions are pure and order-independent.
- AIR non-recursion: AIR definitions are non-recursive.
- CIR superset: every AIR document is valid CIR.
- CIR preserves AIR semantics.
- EIR superset of CIR.
- LIR lowering preserves result and effects.

## Standard operators (non-normative)

### Core domain (`core.*`)
Arithmetic: add, sub, mul, div, mod, pow, neg.
Comparison: eq, neq, lt, lte, gt, gte.

### Boolean domain (`bool.*`)
and, or, not, xor.

### List domain (`list.*`)
length, concat, nth, reverse, map, filter, fold.

### Set domain (`set.*`)
union, intersect, difference, contains, subset, add, remove, size.
