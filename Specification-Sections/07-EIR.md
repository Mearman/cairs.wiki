# 7. EIR - Execution Intermediate Representation

## 7.1 Purpose
Adds imperative features while remaining expression-based: sequencing, mutation, loops, effects.

## 7.2 Relationship to CIR
Strict superset of CIR; preserves CIR semantics.

## 7.3 Extensions
- `seq(first, then)`
- `assign(target, value)`
- `loop` (`while` | `for` | `iter`)
- `effect(op, args)`
- `refCell(target)` / `deref(target)`

## 7.4 Evaluation order
Strict left-to-right within `seq`; value of `seq` is the last expression.

## 7.5 Mutable cells
`assign` creates/updates cells; `refCell` reads. Cells are lexically scoped.
