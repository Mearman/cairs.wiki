# 13. JSON Schema Reference

## Structure (shared)
```
{
  "version": "string",           // semver
  "capabilities": ["string"],    // optional
  "functionSigs": [...],          // optional operator signatures
  "airDefs": [...],               // AIR definitions
  "nodes": [...],                 // expression or block nodes
  "result": "string"             // result node id
}
```

## Expression kinds
AIR/CIR share: `lit`, `ref`, `var`, `call`, `if`, `let`, `airRef`, `predicate`; CIR adds `lambda`, `callExpr`, `fix`.

## Layer schemas (absolute links)
- AIR: https://github.com/Mearman/SPIRAL/blob/main/air.schema.json
- CIR: https://github.com/Mearman/SPIRAL/blob/main/cir.schema.json
- EIR: https://github.com/Mearman/SPIRAL/blob/main/eir.schema.json
- PIR: https://github.com/Mearman/SPIRAL/blob/main/pir.schema.json
- LIR: https://github.com/Mearman/SPIRAL/blob/main/lir.schema.json
