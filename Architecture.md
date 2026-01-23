# Architecture

SPIRAL layers (all support expression nodes and CFG block nodes as hybrids):
- **AIR** — Algebraic IR: pure, declarative expressions (no lambdas/recursion)
- **CIR** — Computational IR: extends AIR with lambdas, recursion, fixpoints
- **EIR** — Execution IR: expression-based, adds sequencing, mutation, loops, effects
- **PIR** — Parallel IR: extends EIR with async/parallel primitives (spawn, await, channels, select)
- **LIR** — Low-level IR: CFG-based with basic blocks, explicit control flow

## Expression kinds by layer

| Kind        | AIR | CIR | EIR | PIR | LIR | Description |
|-------------|-----|-----|-----|-----|-----|-------------|
| `lit`       | ✅  | ✅  | ✅  | ✅  | ✅  | Literal value |
| `ref`       | ✅  | ✅  | ✅  | ✅  | ❌  | Reference to another node |
| `var`       | ✅  | ✅  | ✅  | ✅  | ✅  | Variable reference |
| `call`      | ✅  | ✅  | ✅  | ✅  | ❌  | Operator application |
| `if`        | ✅  | ✅  | ✅  | ✅  | ❌  | Conditional (expression) |
| `let`       | ✅  | ✅  | ✅  | ✅  | ❌  | Local binding |
| `airRef`    | ✅  | ✅  | ✅  | ✅  | ❌  | Reference to airDef |
| `predicate` | ✅  | ✅  | ✅  | ✅  | ❌  | Predicate value |
| `lambda`    | ❌  | ✅  | ✅  | ✅  | ❌  | Anonymous function |
| `callExpr`  | ❌  | ✅  | ✅  | ✅  | ❌  | Lambda call |
| `fix`       | ❌  | ✅  | ✅  | ✅  | ❌  | Fixpoint |
| `seq`       | ❌  | ❌  | ✅  | ✅  | ❌  | Sequential execution |
| `assign`    | ❌  | ❌  | ✅  | ✅  | ✅  | Variable assignment |
| `while`     | ❌  | ❌  | ✅  | ✅  | ❌  | While loop |
| `for`       | ❌  | ❌  | ✅  | ✅  | ❌  | For loop |
| `iter`      | ❌  | ❌  | ✅  | ✅  | ❌  | Iterator loop |
| `effect`    | ❌  | ❌  | ✅  | ✅  | ✅  | Side effect |
| `refCell`   | ❌  | ❌  | ✅  | ✅  | ❌  | Reference cell |
| `deref`     | ❌  | ❌  | ✅  | ✅  | ❌  | Dereference cell |
| `phi`       | ❌  | ❌  | ❌  | ❌  | ✅  | SSA phi node |
| `par`       | ❌  | ❌  | ❌  | ✅  | ❌  | Parallel execution |
| `spawn`     | ❌  | ❌  | ❌  | ✅  | ❌  | Create async task |
| `await`     | ❌  | ❌  | ❌  | ✅  | ❌  | Wait for Future |
| `channel`   | ❌  | ❌  | ❌  | ✅  | ❌  | Create channel |
| `send`      | ❌  | ❌  | ❌  | ✅  | ❌  | Send to channel |
| `recv`      | ❌  | ❌  | ❌  | ✅  | ❌  | Receive from channel |
| `select`    | ❌  | ❌  | ❌  | ✅  | ❌  | Race multiple futures |
| `race`      | ❌  | ❌  | ❌  | ✅  | ❌  | Execute in parallel |

## Hybrid documents
All layers support hybrid nodes (expression or CFG block):
```json
{
  "nodes": [
    { "id": "x", "expr": { "kind": "lit", "type": { "kind": "int" }, "value": 10 } },
    {
      "id": "doubled",
      "blocks": [
        {
          "id": "entry",
          "instructions": [
            { "kind": "op", "target": "result", "ns": "core", "name": "mul", "args": ["x", "x"] }
          ],
          "terminator": { "kind": "return", "value": "result" }
        }
      ],
      "entry": "entry"
    }
  ],
  "result": "doubled"
}
```

Hybrid nodes let block nodes reference expression-node values by ID, bridging declarative and imperative styles.
