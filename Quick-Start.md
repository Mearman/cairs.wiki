# Quick Start

## Install and test
```bash
pnpm install
pnpm build
pnpm test
```

## Run examples
Each example lives in its own folder alongside a README. You can pass the folder or folder+filename (runner resolves directories):
```bash
pnpm run-example air/basics/arithmetic      # folder
pnpm run-example air/basics/arithmetic/arithmetic  # explicit file stem
```

Common invocations:
- List examples: `pnpm run-example --list` or `pnpm examples:list`
- Validate only: `pnpm run-example <path> --validate` or `pnpm examples:validate <path>`
- Help: `pnpm run-example --help` or `pnpm examples:help`

## Interactive examples
For examples that use interactive input effects (`readLine`, `readInt`), you can provide inputs via flags, files, or interactive prompts:
```bash
# Interactive prompt (on TTY)
pnpm run-example eir/interactive/add-two-ints

# With comma-separated inputs
pnpm run-example eir/interactive/add-two-ints --inputs "3,4"

# With JSON array format
pnpm run-example eir/interactive/add-two-ints --inputs "[3, 4]"

# From JSON file
pnpm run-example eir/interactive/add-two-ints --inputs-file ./inputs.json
```

Examples automatically look for `.inputs.json` fixtures for deterministic testing.
