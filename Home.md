# SPIRAL wiki

SPIRAL (Stratified Progressive Intermediate Representation Architecture Language) is a JSON-first intermediate representation for mathematical and logical computation across AIR, CIR, EIR, PIR, and LIR. All layers support expression and CFG block (hybrid) forms.

## Start here
- **Quick start**: install/build/test and run examples — see [Quick-Start](Quick-Start).
- **Examples and learning path**: runnable examples per layer — see [Examples](Examples).
- **Architecture**: layer overview, expression kinds table, hybrid nodes — see [Architecture](Architecture).
- **Specification**: formal sections 1–14 — see [Specification](Specification).
- **Appendices**: layering invariants and standard operators — see [Appendices](Appendices).
- **Schemas and references**: schema links and examples README — see [Schemas-and-References](Schemas-and-References).

## Quick start (summary)
```bash
pnpm install
pnpm build
pnpm test
```

Example runner (folder or file stem):
```bash
pnpm run-example air/basics/arithmetic
pnpm run-example air/basics/arithmetic/arithmetic
```

Interactive examples support `--inputs`/`--inputs-file`; see [Quick-Start](Quick-Start#interactive-examples) for details.
