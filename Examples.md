# Examples and learning path

## Representative examples (absolute links)
- AIR: https://github.com/Mearman/SPIRAL/blob/main/examples/air/basics/arithmetic/arithmetic.air.json
- CIR: https://github.com/Mearman/SPIRAL/blob/main/examples/cir/algorithms/factorial/factorial.cir.json
- EIR: https://github.com/Mearman/SPIRAL/blob/main/examples/eir/interactive/add-two-ints/add-two-ints.eir.json
- PIR: https://github.com/Mearman/SPIRAL/blob/main/examples/pir/async/spawn-await/spawn-await.pir.json
- LIR: https://github.com/Mearman/SPIRAL/blob/main/examples/lir/control-flow/while-cfg/while-cfg.lir.json
- Hybrid: https://github.com/Mearman/SPIRAL/blob/main/examples/hybrid/basics/max-value/max-value.cir.json

## Per-layer quick picks
- AIR: arithmetic • simple-if — https://github.com/Mearman/SPIRAL/blob/main/examples/air/basics/arithmetic/arithmetic.air.json | https://github.com/Mearman/SPIRAL/blob/main/examples/air/control-flow/simple-if.air.json
- CIR: factorial • gcd — https://github.com/Mearman/SPIRAL/blob/main/examples/cir/algorithms/factorial/factorial.cir.json | https://github.com/Mearman/SPIRAL/blob/main/examples/cir/algorithms/gcd/gcd.cir.json
- EIR: while-loop • factorial — https://github.com/Mearman/SPIRAL/blob/main/examples/eir/loops/while-loop/while-loop.eir.json | https://github.com/Mearman/SPIRAL/blob/main/examples/eir/algorithms/factorial/factorial.eir.json
- PIR: spawn-await • timeout-select — https://github.com/Mearman/SPIRAL/blob/main/examples/pir/async/spawn-await/spawn-await.pir.json | https://github.com/Mearman/SPIRAL/blob/main/examples/pir/async/timeout-select/timeout-select.pir.json
- LIR: while-cfg • straight-line — https://github.com/Mearman/SPIRAL/blob/main/examples/lir/control-flow/while-cfg/while-cfg.lir.json | https://github.com/Mearman/SPIRAL/blob/main/examples/lir/basics/straight-line/straight-line.lir.json
- Hybrid: max-value • double-value — https://github.com/Mearman/SPIRAL/blob/main/examples/hybrid/basics/max-value/max-value.cir.json | https://github.com/Mearman/SPIRAL/blob/main/examples/hybrid/lir/basics/double-value/double-value.lir.json

## Learning path (ordered)
1. AIR basics: `air/basics/literals.air.json`, `air/basics/arithmetic.air.json`, `air/control-flow/simple-if.air.json`
2. AIR data structures: `air/data-structures/list-length.air.json`, `air/data-structures/set-union.air.json`
3. CIR lambdas: `cir/basics/identity-lambda.cir.json`, `cir/basics/closures.cir.json`
4. CIR algorithms: `cir/algorithms/gcd.cir.json`, `cir/fixpoint/fix-factorial.cir.json`
5. CIR higher-order: `cir/higher-order/compose.cir.json`, `cir/higher-order/fold.cir.json`
6. EIR imperative: `eir/basics/sequencing.eir.json`, `eir/loops/while-loop.eir.json`, `eir/algorithms/factorial.eir.json`
7. PIR async: `pir/async/spawn-await.pir.json`, `pir/async/timeout-select.pir.json`, `pir/channels/producer-consumer.pir.json`
8. LIR CFGs: `lir/basics/straight-line.lir.json`, `lir/control-flow/while-cfg.lir.json`, `lir/phi/loop-phi.lir.json`
9. Hybrid documents: `hybrid/air/basics/min-value.air.json`, `hybrid/lir/basics/double-value.lir.json`, `hybrid/lir/expr-only/sum-literals.lir.json`

## Runner options
- List examples: `pnpm run-example --list` or `pnpm examples:list`
- Validate only: `pnpm run-example <path> --validate` or `pnpm examples:validate <path>`
- Help: `pnpm run-example --help` or `pnpm examples:help`
- Coverage: `pnpm test:examples --coverage`
