# 2. Conventions and Terminology

## 2.1 Normative language
The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are as in RFC 2119.

## 2.2 Terminology
| Term | Definition |
| --- | --- |
| **SPIRAL** | Stratified Progressive Intermediate Representation Architecture Language |
| **AIR** | Algebraic Intermediate Representation |
| **CIR** | Computational Intermediate Representation |
| **EIR** | Execution Intermediate Representation |
| **PIR** | Parallel Intermediate Representation |
| **LIR** | Low-Level Intermediate Representation |
| **Expression** | A structured representation that evaluates to a value |
| **Operator** | A named, typed transformation over values |
| **Domain module** | Namespaced collection of operators and types (e.g., `bool`, `set`, `graph`) |

## 2.3 Notation
- Typing judgement: `Γ ⊢ e : τ`
- Evaluation judgement: `ρ ⊢ e ⇓ v`
- Operator application: `⟦op⟧(v̄) = v`
