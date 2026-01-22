# 8. LIR - Low-Level Intermediate Representation

## 8.1 Purpose
CFG-oriented target for lowering CIR/EIR to code generation/optimization.

## 8.2 Structure
Shared `nodes[]`/`result` shape. Nodes may be expression nodes or block nodes.

Example block node:
```json
{
  "id": "compute",
  "blocks": [
    {
      "id": "entry",
      "instructions": [
        { "kind": "op", "target": "doubled", "ns": "core", "name": "mul", "args": ["x", "x"] }
      ],
      "terminator": { "kind": "return", "value": "doubled" }
    }
  ],
  "entry": "entry"
}
```

## 8.3 Instructions
`assign`, `call`, `op`, `phi`, plus effect/assignRef as needed.

## 8.4 Terminators
`jump`, `branch`, `return`, `exit`.

## 8.5 Relationship to CIR/EIR
- Expression nodes evaluated first; block nodes can reference their values.
- Hybrid documents mix node types.
- Lowering inserts blocks/instructions and phi nodes to preserve semantics.
