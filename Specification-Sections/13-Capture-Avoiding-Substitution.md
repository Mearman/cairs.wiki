# 12. Capture-Avoiding Substitution

## 12.1 Principle
AIR defs are closed over parameters; CIR contexts add binders, so `airRef` expansion must avoid capture.

## 12.2 Free variables
FV(e) excludes bound vars in let/predicate/lambda.

## 12.3 Capture-avoiding `airRef`
Alpha-rename definition parameters to fresh names before substitution; evaluate body under renamed bindings with actual args.
