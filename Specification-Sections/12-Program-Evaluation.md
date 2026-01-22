# 11. Program Evaluation

## 11.1 Program structure
Program P = (Defs, Nodes, resultId).

## 11.2 Well-formedness
Unique node ids; resultId present; acyclic refs (ref to earlier nodes or inputs); airRef targets exist; AIR defs are non-recursive.

## 11.3 Node evaluation
Evaluate nodes in order, extending environment with each node's value.

## 11.4 Program result
Result is ρf(resultId) after node evaluation.
