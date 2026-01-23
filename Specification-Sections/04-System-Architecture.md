# 4. System Architecture

SPIRAL is a layered system:

```
SPIRAL
 ├── AIR  (Algebraic IR)
 ├── CIR  (Computational IR)
 ├── EIR  (Execution IR)
 ├── PIR  (Parallel IR)
 └── LIR  (Low-Level IR)
```

- Each layer is a semantic superset of the one above it.
- All layers support both expression nodes and CFG block nodes (hybrid documents), letting you mix declarative expressions with control-flow graphs.
- PIR is part of the core stack, extending EIR with async/parallel constructs.
