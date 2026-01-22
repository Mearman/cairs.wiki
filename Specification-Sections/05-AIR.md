# 5. AIR - Algebraic Intermediate Representation

## 5.1 Purpose
AIR defines algebraic meaning: mathematical objects, logical formulas, and domain-specific algebraic operations independent of computation strategy.

## 5.2 Core properties
- MUST be side-effect free
- MUST be referentially transparent
- MUST NOT include user-defined recursion
- MUST NOT include unbounded iteration
- MUST be evaluable without CIR

## 5.3 Constructs
Primitive values: bool, int, float, string.
Composite values: set<T>, list<T>, map<K,V>, option<T>, opaque<name>.
Expressions: `lit`, `ref`, `var`, `call`, `if`, `let`, `airRef`, `predicate`.
AIR definitions (`airDef`): named, parameterised, non-recursive, reusable; MUST NOT add computation.

## 5.4 Domains and operators
Domain-agnostic; operators live in namespaced domains (e.g., `core.*`, `bool.*`, `set.*`, `graph.*`, `linalg.*`).

## 5.5 Semantics
Many-sorted algebra `(Value × Operator) → Value`.
Operators declare input types, output type, purity. AIR expressions may be symbolically analysed or normalised.
