# 10. Error Handling

## 10.1 Error domain
Err(code, message?, meta?) where code is non-empty.

## 10.2 Distinguished error codes (recommended)
TypeError, ArityError, DomainError, DivideByZero, UnknownOperator, UnknownDefinition, UnboundIdentifier, NonTermination (CIR).

## 10.3 Propagation
Errors are strict unless operator semantics say otherwise: LetErr, IfCondErr, IfTypeErr, CallArgErr propagate Err.
