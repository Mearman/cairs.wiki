# 9. Formal Semantics

## 9.1 Semantic domains
- Values: Bool, Int, Float, String, List, Set, Map, Option, Opaque; CIR adds Closure; EIR adds Void/RefCell; PIR reuses EIR domains plus futures/channels at the effect level.
- Operator denotation: ⟦op⟧ : Val^n → Val, pure and type-safe.

## 9.2 AIR typing (selected)
T-Lit, T-Var, T-Ref, T-Let, T-If, T-Call, T-AirRef, T-Predicate.

## 9.3 AIR evaluation (big-step)
E-Lit, E-Var, E-Ref, E-Let, E-IfT/F, E-Call, E-AirRef (non-recursive), E-Pred.

## 9.4 CIR typing
Adds T-Λ (lambda), T-CallExpr, T-Fix.

## 9.5 CIR evaluation
Adds E-Λ, E-CallExpr, E-Fix.

## 9.6 EIR semantic domains
EvalState = (ρ, σ, ε, n). Adds Void, RefCell.

## 9.7 EIR typing
T-Seq, T-Assign, T-While, T-For, T-Iter, T-Effect, T-RefCell, T-Deref.

## 9.8 EIR evaluation
Sequential big-step with store/effects threading (E-Seq, E-Assign, E-WhileT/F, E-For, E-Iter, E-Effect, E-RefCell, E-Deref).

## 9.9 LIR semantic domains
LIRState = (V, r, ε, n); SSA variables, return, effects, step counter.

## 9.10 LIR execution
Instruction/terminator rules for assign/op/phi/effect/assignRef and jump/branch/return/exit; phi selects by predecessor.
